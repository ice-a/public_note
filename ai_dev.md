# 服务器通用搭建提示词

请在下面这台服务器上从 0 搭建两个节点，并完成 TCP 调优、防火墙和 fail2ban 配置。不要只给方案，要实际执行、逐项验证，最后把两个节点链接和核对结果一起交付。

## 一、服务器信息（使用前替换）

- 服务器名称：`<服务器名称>`
- 服务器 IP：`<服务器IPv4>`
- SSH：`<SSH用户>@<服务器IP>:<SSH端口，默认22>`
- 域名：`<域名，例如 node.example.com>`
- 节点名前缀：`<前缀，例如 myserver>`，两个节点分别命名为 `<前缀>-reality` 和 `<前缀>-hy2`
- fail2ban 白名单 IP：`<自己的常用IP、跳板IP、其他服务器IP，没有就删掉这一项>`

域名必须提前解析到这台服务器；如果使用 Cloudflare，必须是灰云（DNS only），禁止开橙云，否则节点连不上。

## 二、执行纪律

1. 开工前先列清单，逐项打勾；没有实测通过的项目不能写“已完成”。
2. 先只读盘点：系统版本、架构（x86_64 / ARM64）、CPU、内存、磁盘、swap、时区、监听端口、已有服务、UFW、fail2ban、sysctl 现值、是否有 IPv6、是否有云厂商安全组/云防火墙。发现已有服务占用 80/443 等端口时，先汇报，不要直接覆盖或停掉。
3. 每改一个已有配置文件，先备份到 `/root/` 下带日期和用途的目录；改完先校验配置，再重启服务，最后验证实际效果，并保留回滚方法。
4. UUID、Reality 密钥、Hy2 密码全部重新生成，禁止复用其他机器的凭据。真实凭据只保存在服务器配置文件里，权限设为 600 或 640，不要写进文档或普通日志。
5. 只做下面四件事：两个节点、TCP 调优、防火墙、fail2ban。不要自行添加面板、监控、订阅服务或其他业务；nginx 和证书只是两个节点必需的支撑组件。
6. SSH 密码登录保持原状，未经我确认不要关闭，避免把我锁在外面。

## 三、TCP 调优

写入 `/etc/sysctl.d/zzz-tcp-tune.conf`，改前备份现有 sysctl 配置，应用后逐项读回实测值，并确认重启后持久生效：

- 拥塞控制 `bbr`，队列 `fq`：`net.ipv4.tcp_congestion_control = bbr`、`net.core.default_qdisc = fq`
- 缓冲区上限 64MB：`net.core.rmem_max`、`net.core.wmem_max` 以及 `net.ipv4.tcp_rmem`、`net.ipv4.tcp_wmem` 的最大值均为 67108864；内存小于 1GB 的机器改用 32MB（33554432）
- `net.ipv4.tcp_fastopen = 3`
- `net.ipv4.tcp_slow_start_after_idle = 0`
- `net.ipv4.tcp_mtu_probing = 1`
- `net.ipv4.tcp_max_syn_backlog = 8192`，`net.core.somaxconn = 4096`，`net.core.netdev_max_backlog = 5000`
- `net.ipv4.tcp_fin_timeout = 15`
- keepalive 从 300 秒开始探测：`net.ipv4.tcp_keepalive_time = 300`
- `net.ipv4.ip_local_port_range = 1024 65535`
- UDP 缓冲下限 8192
- vm：`vm.swappiness = 20`、`vm.dirty_ratio = 15`、`vm.dirty_background_ratio = 5`、`vm.min_free_kbytes = 32768`、`vm.vfs_cache_pressure = 50`

如果系统镜像已有同名或冲突配置，先对比再合并，不要无脑覆盖；商家预置的缓冲区如果已经是 64MB 就保留，不要改小。

## 四、节点一：Xray Reality

先准备支撑组件：

- 安装 nginx。80 端口只做两件事：`/.well-known/acme-challenge/` 指向 webroot 目录供证书验证，其余请求跳转 HTTPS。
- nginx 的 8443 端口只监听 `127.0.0.1`，启用 SSL 和 HTTP/2，根路径放一个普通的静态伪装站（内容随便写一个正常网站，不要留默认欢迎页，也不要和其他机器的伪装站雷同）。禁止把 8443 开到公网。
- 用 certbot 为域名签发 Let's Encrypt 真证书，续期方式用 webroot，不要用 standalone，避免续期时与 nginx 抢 80 端口。启用 certbot timer 自动续期，并实际跑一次 `certbot renew --dry-run` 确认模拟续期成功。

然后搭建 Reality：

- 按服务器架构安装官方 Xray，记录实际版本。配置路径 `/usr/local/etc/xray/config.json`，权限 `root:xray 640`，systemd 服务开机自启。
- 入站：VLESS + TCP + Reality，监听 443，单用户，flow 使用 `xtls-rprx-vision`。
- Reality 回落到本机 nginx `127.0.0.1:8443`，serverNames 使用上面的域名。正常浏览器访问域名时看到的是伪装站。
- sniffing 开启 `http`、`tls`、`quic`，并且必须设置 `"routeOnly": true`，保证以后作链式代理前置时不改写目标域名。
- 出站保留 direct 和 block，不要增加其他入站或面板。
- 客户端参数：节点名 `<前缀>-reality`，地址 `<域名>:443`，客户端指纹 `firefox`。
- 改完先运行 Xray 配置校验，再启动服务并确认 active。

## 五、节点二：Hysteria2

- 按服务器架构安装官方 Hysteria2，记录实际版本。配置路径 `/etc/hysteria/config.yaml`，权限 `root:hysteria 640`，以 hysteria 用户运行，systemd 服务开机自启。Debian 上注意把服务的 WorkingDirectory 设为 `/etc/hysteria`，因为系统用户没有 home 目录。
- 监听 UDP 443，并配置 30000–39999 UDP 端口跳跃转发到 Hy2，规则重启后能恢复。
- 密码认证，不开混淆，使用上面签发的 Let's Encrypt 真证书，不使用自签证书。
- 建 certbot deploy hook：证书续期后自动把新证书同步到 `/etc/hysteria/certs/`，并重启 hysteria 和 nginx。不能只续期不更新 Hy2 用的证书副本。
- 拥塞控制必须同时写 BBR 和 `bbrProfile: aggressive`，不能只写 BBR，这是硬要求。
- 服务端限速：上行 100 Mbps、下行 300 Mbps。
- masquerade 代理本站伪装页，开启 rewriteHost。
- 客户端参数：节点名 `<前缀>-hy2`，地址 `<域名>`，SNI 同域名，`insecure=false`，端口跳跃 30000–39999，客户端上行 50 Mbps、下行 250 Mbps，给服务端留余量。

## 六、防火墙

- 如果云厂商有安全组/云防火墙，先在云厂商侧放行下面同一组端口；没有就跳过。只改本机 UFW 不够，云防火墙没放行节点照样连不上。
- UFW：入站默认 deny，出站默认 allow。
- 只放行现用端口：`<SSH端口>/tcp`、`80/tcp`、`443/tcp`、`443/udp`、`30000-39999/udp`。服务器上如果还有我确认保留的其他现用服务端口，一并列出再放行，不要自行猜测。
- 启用 UFW 前先放行 SSH 端口，启用后立刻新开一个 SSH 会话验证还能登录，再继续。
- 如果机器上有 Docker，检查 Docker 端口是否绕过 UFW；有对外容器端口时用 DOCKER-USER 链限制为只放行现用容器端口，并说明手动重启 Docker 后需要 `ufw reload` 恢复。
- 从外部交叉探测：现用端口可达，未用端口超时不可达。8443 只能本机监听，外部必须连不上。

## 七、fail2ban

- 只保护 SSH，不要自行增加其他 jail。
- 规则：10 分钟内失败 3 次，封禁 30 天，即 `findtime=600`、`maxretry=3`、`bantime=2592000`。
- 白名单包含本机和上面给出的白名单 IP，不要凭记忆猜 IP。
- 配置写到 `/etc/fail2ban/jail.d/sshd-hardening.conf`。注意实测经验：有些机器上 jail.d 下要用 `.conf` 后缀，写成 `.local` 不生效；同时检查 `/etc/fail2ban/jail.local` 是否有会覆盖 jail.d 的 `[sshd]` 段，如有冲突，同步为同一组数值。
- Debian 且没有 `/var/log/auth.log` 时，设置 `backend=systemd` 并安装 `python3-systemd`。
- 验证时用 `fail2ban-client` 读回实际生效值，不能只看配置文件写了什么；再做一次安全的封禁/解封测试，确认不会误封白名单来源。

## 八、最终外部实测（缺一不可）

从另一台机器外部验证，并逐项列出结果：

1. 域名解析到服务器 IP，灰云直达。
2. `https://<域名>/` 返回 200，证书有效且域名匹配，看到的是伪装站。
3. 用 Xray 客户端实际连接 Reality 节点，出口 IP 是服务器本机 IP。
4. 用 Hysteria 客户端实际连接 Hy2 节点，出口 IP 是服务器本机 IP。注意测试端出站 UDP 被禁时要换一台能发 UDP 的机器测，不要把测不了写成节点不通。
5. `xray`、`hysteria-server`、`nginx`、`fail2ban` 全部 active 且 enabled，日志无持续报错。
6. 防火墙只放行规定端口，8443 外部不可达，SSH 新会话能正常登录。
7. fail2ban 实际生效值为 3 次 / 600 秒 / 封 30 天。
8. sysctl 调优值逐项读回正确，BBR + fq 生效，缓冲区为设定值。
9. `certbot renew --dry-run` 模拟续期成功，deploy hook 存在且可执行。
10. 检查重启持久性：服务 enabled、防火墙规则和端口跳跃规则重启后能恢复；如条件允许，重启一次后复测两个节点。

## 九、交付格式

最后按下面格式汇报，不要只报状态让我再开口要链接：

- **节点链接**：`vless://` 和 `hysteria2://` 两条完整链接，可直接导入，节点名分别为 `<前缀>-reality`、`<前缀>-hy2`
- **实测出口**：两个节点各自的出口 IP
- **服务清单**：名称、版本、配置路径、监听端口、active/enabled 状态
- **调优与安全**：TCP 调优、防火墙放行清单、fail2ban 生效值、证书续期的实测结果
- **备份与回滚**：改前备份目录位置、如何回滚
- **未完成事项**：逐条列出；没有就写“无”

在以上全部实测通过之前，不要说“搭完了”或“全配齐了”。任何一项没测到，就明确写“未验证”，不要用推测代替实测。
