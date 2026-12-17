# T-20261217-026 EasyTier worker2 加入 op3t-mesh

完成时间：2026-12-17 23:02 CST（验证快照）

## 结果

- EasyTier 官方包 v2.6.4（`easytier-linux-x86_64-v2.6.4.zip`），
  SHA256 `61b659eaedba658fa66fe47d17e1426cdd77e5d02fa15fed447bb4357c09dfd6`，
  与 GitHub release 页 expanded_assets 公布的 sha256 一致。
  二进制版本 `2.6.4-8428a89d`。
- 节点：hostname `worker2`，虚拟 IP `10.144.144.12/24`，网络 `op3t-mesh`，
  Secure Mode + `aes-256-gcm`，`--need-p2p true --latency-first true`，
  `--no-tun true --socks5 11080 --rpc-portal 127.0.0.1:15888`。
- 安装位置（工二容器）：`~/workspace/easytier-worker2/`
  （`v2.6.4/` 二进制、`start-easytier.sh` 启动脚本、
  `connect_forwarder.py` 本地转发器、`logs/` 日志）。

## 容器网络适配（关键）

容器直连 TCP 被出口代理拦截（任意目标的 SYN 都落到代理网关），
EasyTier 原始 TCP 握手会超时。实际链路：

```
easytier-core -> 127.0.0.1:25211（本地转发器）
              -> HTTP CONNECT 出口代理
              -> 39.98.39.179:52811（vps-shared）
```

- 转发器预建 3 条 CONNECT 隧道池：EasyTier 连接器握手超时约 2 秒，
  新建 CONNECT 约 0.5 秒，预建池避免握手被 CONNECT 延迟吃掉；
  池中已失效的空闲隧道在取用前会被检出并丢弃。
- 必须加 `--bind-device false`：默认设备绑定会把 socket 强制从
  host0 发出，连 127.0.0.1 的 peer 连接都到不了本地转发器
  （实测 SYN-SENT 超时；关掉后立即连通）。

## 验证证据（2026-12-17 23:02 CST）

peer 全表：

| ipv4 | hostname | cost | lat(ms) | loss | tunnel |
|---|---|---|---|---|---|
| 10.144.144.12/24 | worker2 | Local | - | - | - |
| （无） | vps-shared | p2p | 438.50 | 0.0% | tcp |
| 10.144.144.1/24 | hu-sandbox | relay(2) | 997 | 0.0% | |
| 10.144.144.2/24 | xc2 | relay(2) | 569 | 0.0% | |
| 10.144.144.4/24 | ca-nodaroo | relay(2) | 771 | 0.0% | |
| 10.144.144.13/24 | worker3 | relay(2) | 996 | 0.0% | |
| 10.144.144.14/24 | worker4 | relay(2) | 787 | 0.0% | |

- 组网连通实测：经 SOCKS5 `127.0.0.1:11080` 连 `10.144.144.2:22`，
  0.4 秒建立，收到真实 SSH banner
  `SSH-2.0-OpenSSH_9.2p1 Debian-2+deb12u10`。
- 监听：SOCKS5 `0.0.0.0:11080`（该参数只接受端口号，
  `127.0.0.1:11080` 写法实测导致 core 退出，已恢复端口号写法）、
  RPC `127.0.0.1:15888`、转发器 `127.0.0.1:25211`。
- 常驻恢复实测：`kill -9` easytier-core 后 systemd
  `Restart=always` 自动拉起（NRestarts=1），peer 表恢复完整。
- 原工作不受影响：`--no-tun`，未改系统路由
  （默认路由仍 `default via 198.19.0.1 dev host0`），
  开工前 Hermes healthz 本就未监听，状态未被本任务改变。

## 大文件路径（现状与未决）

现状：worker2 只有一条直连隧道到 vps-shared，其余节点全部
`relay(2)` 经 vps-shared 转发（route 表 next_hop 均为 vps-shared）。
UDP 打洞实测全部超时（容器无 UDP 出口、STUN 失败、无入站），
所以当前大文件传输会走 VPS 中继，延迟约 440ms 起。

要改走直连/加拿大中继，需要 ca-nodaroo（或目标节点）一个可达的
公网 TCP listener 地址：拿到后照 vps-shared 的方式再加一条本地
CONNECT 转发 + 第二个 `--peers` 即可，脚本结构已支持扩展。
在拿到该地址前，不要用这条链路传大文件。

## 常驻与重启恢复

- systemd 单元 `easytier-worker2.service`（enabled，Restart=always，
  RestartSec=5），ExecStart 为 `~/workspace/easytier-worker2/start-easytier.sh`，
  日志追加到 `~/workspace/easytier-worker2/logs/easytier.log`。
- 容器重建后 `/etc/systemd/system/` 单元会丢失，恢复步骤：
  1. 确认 `~/workspace/easytier-worker2/` 仍在（workspace 持久）；
  2. 从普通 shell 先跑一次 `start-easytier.sh` 刷新出口代理快照
     （脚本在环境里有代理变量时自动刷新），或直接重建单元后启动；
  3. 重建单元：ExecStart 指向上述脚本，Restart=always，
     `systemctl daemon-reload && systemctl enable --now easytier-worker2`；
  4. 验证：`easytier-cli -p 127.0.0.1:15888 peer` 应见 vps-shared p2p
     与 .1/.2/.4 relay(2)。
- 出口代理凭据轮换后转发器 CONNECT 会失败：从普通 shell 重跑一次
  启动脚本刷新快照，再 `systemctl restart easytier-worker2`。
