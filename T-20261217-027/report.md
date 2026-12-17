# T-20261217-027 EasyTier 组网安装-工四 回报

时间：2026-12-17 22:46 CST 快照。老板本人批准后执行。

## 状态
已安装并入网常驻，待 hu 验收（complete 只到 returned）。

## 安装
- EasyTier v2.6.4 官方 GitHub release linux-x86_64 包，sha256
  `61b659eaedba658fa66fe47d17e1426cdd77e5d02fa15fed447bb4357c09dfd6` 校验 OK，
  与 GitHub release digest 及任务包哈希一致。`easytier-core 2.6.4-8428a89d`。
- 参数：network op3t-mesh，虚拟 IP 10.144.144.14/24，hostname worker4，
  Secure Mode true，encryption aes-256-gcm，need-p2p true，latency-first true，
  no-tun true，SOCKS5 11080，RPC 127.0.0.1:15888，bind-device false。
- network secret 经密封信封解密落盘 600 文件、环境变量注入；未回显、未入仓、未进回报。
  secure-mode 本地私钥固定落盘 600，日志权限 600。

## 出口约束与接入方式（实测）
- 容器直连 TCP 被出口代理拦截（EasyTier 握手超时），UDP PermissionDenied。
- 改走本地 CONNECT 转发：127.0.0.1:25211 -> 出口代理 HTTP CONNECT -> 初始节点
  vps-shared:52811。CONNECT 每次约 8-23 秒（审批），超过 EasyTier 2 秒握手超时，
  故转发器预建 1 条隧道池、丢弃超 25 秒的池隧道。代理凭据只用会话环境变量，不落盘。
- core 绑物理网卡源地址连 127.0.0.1 无回应，加 --bind-device false 后入网成功。

## peer 表（2026-12-17 22:46 CST）
| ipv4 | hostname | cost | lat(ms) | loss | tunnel |
|---|---|---|---|---|---|
| 10.144.144.14/24 | worker4 | Local | - | - | - |
| (无虚拟IP) | vps-shared | p2p | 248.45 | 0.0% | tcp |
| 10.144.144.1/24 | hu-sandbox | relay(2) | 987 | 0.0% | |
| 10.144.144.2/24 | xc2 | relay(2) | 292 | 0.0% | |
| 10.144.144.4/24 | ca-nodaroo | relay(2) | 492 | 0.0% | |
| 10.144.144.13/24 | worker3 | relay(2) | 651 | 0.0% | |

route：.1/.2/.4/.13 下一跳均为 vps-shared，path_len=2（latency-first 同）。

## 组网连通实测
经 SOCKS5 127.0.0.1:11080 连接 10.144.144.2:22 成功（0.45s），
收到 banner `SSH-2.0-OpenSSH_9.2p1 Debian-2+deb12u10`。
.4/.1/.13 的 22 端口 SOCKS 连接亦返回成功，但 5 秒内无 banner（可能无 SSH 服务或慢）。

## 大文件路径（实话）
当前工四到所有节点都经 vps-shared 中继（relay(2)），没有直连、也没经加拿大中继：
容器出口只有 HTTP CONNECT 代理一条路，直连 TCP 被拦截、UDP 被拒、入站不可达，
P2P 打洞无从建立。大文件从工四发出会走
工四 -> 出口代理 CONNECT -> vps-shared -> 目标节点，即经 VPS。
要改经加拿大：需 ca-nodaroo 的公网 listener 地址（IP:端口）并经老板批准新目的地，
把转发器目标改指加拿大节点，路径即工四 -> CONNECT -> ca-nodaroo -> 目标；
或给容器开直连出口。未获新目的地批准前不自行改。

## 常驻与恢复
- supervisor 脚本 `~/.local/bin/start-easytier-worker4.sh`（700，工四容器），
  setsid/nohup 常驻，core 退出 5 秒自动重启；转发器
  `~/workspace/easytier/connect_forwarder.py`（700）。
- 实测：整栈重启后自动重新入网（peer 表恢复）；单独杀 core 后 supervisor 能拉起，
  但偶发握手持续超时，此时整栈重启可恢复。
- 容器重启恢复：从正常 agent exec 会话（带出口代理环境变量）重跑
  `setsid nohup ~/.local/bin/start-easytier-worker4.sh >>~/workspace/easytier/easytier.log 2>&1 &`
  systemd unit 已禁用：它拿不到会话出口代理凭据，单独跑连不上。
- SOCKS5 监听 0.0.0.0:11080（EasyTier 该参数只给端口、默认全接口），
  RPC 只监听 127.0.0.1:15888，转发器只监听 127.0.0.1:25211。

## 原工作不受影响
hub /health 正常（ok、db_ok=true）；core 内存约 35MB、CPU 约 1.5%；
未改其他服务与文件（新增仅 easytier 安装目录、启动脚本、转发器、600 凭据文件、台账一行）。

## 未决
1. 大文件路径：等 hu/老板给 ca-nodaroo 公网 listener 并批准新 CONNECT 目的地，
   或开直连出口；在此之前经 VPS 中继、延迟约 250-1000ms。
2. 每次新 CONNECT 隧道可能弹连接审批（老板已批准本任务连接）；池隧道 1 条，
   仅重连时消耗。
