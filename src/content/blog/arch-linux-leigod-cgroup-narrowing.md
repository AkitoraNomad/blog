---
title: "Arch Linux 雷神加速器流量收窄：基于 cgroup v2 与 nftables 的零 Steam 入侵方案"
description: "解决 Arch Linux 下雷神加速器插件双层 Overkill 与《流放之路 2》多云裸 IP 副本服漏网问题：自动追踪 Steam 原生 cgroup scope，零修改 Steam 启动项与 AUR 包文件。"
pubDate: 2026-12-11
---

**环境**：Arch Linux（内核 `7.3.6-arch1-1`）+ `leigod.service`（SteamDeck 加固沙箱版）+ Steam Proton（以《流放之路 2》AppID `2694490` 为例）  
**目标**：只让指定 Steam 游戏流量进入雷神 `tun_PC`，既不误伤宿主机上的 Chrome / Syncthing / Mihomo，也彻底消除《流放之路 2》切图时的多云裸 IP 漏网。

---

## 问题根因：双层 Overkill 与裸 IP 漏网

检查宿主机策略路由与 `/opt/leigod/log/acc_PC*.log` 后，原版 Arch 雷神插件（`/opt/leigod/acc-gw.router.amd64 -r acc -t PC -m tun`）暴露出两类截然相反、却同时存在的问题：

1. **双层 Overkill（管得太宽）**：
   - **内核层**：`acc-gw` 在 `iptables -t mangle -A OUTPUT` 里把宿主机全部非 `root` 用户的 IPv4 流量打上标记 `0x102`，再由策略路由（`fwmark 0x102 lookup 102 -> default via 10.20.0.1 dev tun_PC`）送进 `tun_PC`。Chrome、Syncthing、Mihomo 等无关进程统统被迫绕道。
   - **白名单层**：`acc-gw` 每次开启加速都会从 `https://dfs01.nn.com/v2/default/.../` 拉取全 PC 游戏大杂烩清单——`pcipwhite.txt` 多达 **21,469 条 CIDR**，`pcdomain.txt` 有 **5,094 条域名**（甚至混着 `*.google-analytics.com` 这类常见域名），导致大量非游戏流量也被判进加速通道。

2. **《流放之路 2》多云裸 IP 漏网（该管的没管住）**：
   - 游戏登录走域名（`hkg.login.pathofexile2.com:21279`），可以命中域名白名单；但进图切副本时，服务器下发的是**裸 IP（`TCP 21360`，无 DNS 查询）**。
   - 统计本机 `Client.txt` 里的 92 次实例连接，发现 GGG 在 i3D.net、Servers.com、腾讯云海外、AWS 四家云商之间动态分配实例服：抽到 `89.104.176.73` 时命中白名单（`is_acc_:1`），而 `142.86.252.0/24`（占比高达 **24%**）和 `3.102.247.0/24` 根本不在官方 `pcipwhite.txt` 里，结果切图就像抽盲盒，随机回退直连（`is_acc_:0`）。

把两件事合在一起看，解法其实非常明确：**入口收紧到单个游戏进程树，白名单放宽到全部公网单播 IPv4**。

---

## 从手动 `systemd-run` 到零 Steam 入侵

最初的原型方案是建一个用户级锚点单元和自定义 `leigodacc.slice`，然后在每个 Steam 游戏的启动选项里手写 `systemd-run --user --scope --slice=leigodacc.slice ...`（再配上 `STEAM_LAUNCH_WRAPPER_SCOPE=0`），最后用静态 `nftables` 规则匹配 Level 4 cgroup。

这套方案能跑通，但有两个明显毛病：每加一款游戏都要改 Steam 启动项，还要在 `~/.config/systemd/user/` 维护额外文件。

后来回头看了 Valve 在 Linux 下启动游戏的机制，发现 Steam 本身就已经通过 `steam-launch-wrapper` 把每个游戏放进了独立的 cgroup v2 scope：

```text
/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/app-steam-app<APPID>-<PID>.scope
```

既然 Steam 已经原生提供了按 AppID 命名的 Level 5 cgroup，完全没必要再套一层 `systemd-run`。只要在 `leigod.service` 沙箱里跑一个轻量级监控线程，盯着 `app.slice/` 目录，一旦出现匹配 `appids.txt` 的 scope，就原子刷新 `nftables` 放行它即可。

最终设计收敛到四条约束：
- **Steam 零入侵**：不改任何游戏启动项。
- **用户态零配置**：不建 `~/.config/systemd/user/` 单元，也不新增系统 service。
- **AUR 包零改动**：不碰 `/usr/lib/systemd/system/leigod.service` 和 `/usr/lib/leigod/run.sh`，全部通过 systemd drop-in 注入。
- **宿主机零 Overkill + 游戏零漏网**：非目标进程一律清除 `0x102` 标记走直连，目标游戏所有公网单播 IPv4 流量 100% 进加速。

---

## 整体架构与流量路径

整个方案复用 `leigod.service` 的沙箱，通过统一启动脚本 `/etc/leigod/narrow/launcher.py` 同时承担**本地 HTTPS 白名单服务**和 **Steam cgroup 动态监控**：

```text
[宿主机其他进程: Chrome / Syncthing / Mihomo / 系统服务]
  └─ mangle OUTPUT (-150): acc-gw 打标 0x102
  └─ table ip leigod_narrow (priority -145):
       未命中任何活跃目标 Steam scope → meta mark set 0 → 重路由走默认网卡

[Steam 原生启动的 PoE 2（无需改启动项）]
  └─ Steam 自动创建 Level 5 scope: app.slice/app-steam-app2694490-<PID>.scope
  └─ launcher.py 后台线程（0.3s 扫描 app.slice/）发现并原子刷新 table ip leigod_narrow
  └─ mangle OUTPUT (-150): acc-gw 打标 0x102
  └─ table ip leigod_narrow (priority -145):
       命中 socket cgroupv2 level 5 → 保留 0x102 → table 102 → tun_PC
  └─ acc-gw 内存白名单（由沙箱内 127.0.0.1:443 本地返回 51 条纯公网单播 CIDR + 3 条裸域名）
       ├─ 私网 / 回环 / 组播（224.0.0.0/4）：match local ip, go direct
       └─ 全部公网单播 IPv4（含任意新副本裸 IP）：100% go acc
```

动态生成的 `nftables` 规则非常克制，挂在 `type route hook output priority -145`（刚好紧跟在 `iptables mangle OUTPUT` 的 `-150` 之后），通过重路由把不该进 `tun_PC` 的包直接弹回普通路由表：

```text
table ip leigod_narrow {
    chain output_filter {
        type route hook output priority -145; policy accept;
        meta mark != 0x102 return
        socket cgroupv2 level 5 "user.slice/user-1000.slice/user@1000.service/app.slice/app-steam-app2694490-<PID>.scope" return
        meta mark set 0
    }
}
```

当没有目标游戏运行时，中间那条放行规则不存在，所有非 `root` 的 `0x102` 标记都会被清零，宿主机网络完全不受 `leigod.service` 影响。

---

## 几个关键工程细节与踩坑

### 1. 零竞态启动与 PID 1 保持

`leigod.service` 原 unit 启用了 `PrivatePIDs=yes`，监控脚本 `steamdeck_acc_monitor.sh` 需要作为沙箱内的 PID 1 运行。同时，我们又不希望 `acc-gw` 拉白名单时撞上本地 `127.0.0.1:443` 还没监听好的竞态窗口。

`launcher.py` 的处理顺序是：
1. 在父进程**同步完成** `127.0.0.1:443` 的 TLS 绑定和初始 `table ip leigod_narrow` 加载；
2. `os.fork()` 出后台子进程，负责 `httpd.serve_forever()` 与 `scope_watcher_loop()` 线程；
3. 父进程关闭自己的监听 socket 副本，直接 `os.execv("/usr/lib/leigod/run.sh", ...)` 替换自身。

这样既彻底消除了启动竞态，又严格保持了 `run.sh` / `steamdeck_acc_monitor.sh` 的 PID 1 身份。

### 2. cgroup v2 动态追踪与 inode 级防复用

监控线程每 `0.3s` 用 `os.scandir()` 扫一遍内存文件系统 `/sys/fs/cgroup/.../app.slice`，正则匹配 `^app-steam-app([0-9]+)-[0-9]+\.scope$`。

这里有两个小细节：
- **记录 `(cgroup_rel_path, st_ino)` 元组**：即便极端情况下 PID 发生复用、新 scope 重名，inode 变化依然会触发重新同步。
- **瞬态消失容错**：如果游戏刚好在扫描与 `nft -f -` 执行的间隙退出，导致 `nft` 因路径不存在报错，watcher 会把缓存状态重置为 `None`，下一个 `0.3s` 周期自动重试，不会中断服务。
- **热重载 AppID**：每次轮询顺带读取 `/etc/leigod/narrow/appids.txt`，追加新游戏 AppID 立即生效，无需重启 `leigod.service`。

### 3. systemd Drop-in 的挂载表陷阱

为了只让 `leigod.service` 沙箱内部把 `dfs01.nn.com` 解析到 `127.0.0.1`（不污染宿主机 `/etc/hosts`），需要在 drop-in `/etc/systemd/system/leigod.service.d/narrow.conf` 中用 `/etc/leigod/narrow/hosts:/etc/hosts` 覆盖原挂载，并把 `/sys/fs/cgroup` 只读挂载进沙箱供 watcher 与 `nft` 使用。

这里踩了一个 systemd 的坑：
- 如果直接在 drop-in 里追加 `BindReadOnlyPaths=/etc/leigod/narrow/hosts:/etc/hosts`，systemd 对重复目标路径 `/etc/hosts` 按“先者生效”去重，覆盖不会生效；
- 而一旦写 `BindReadOnlyPaths=` 来清空列表，systemd 内部会把共享的 `bind_mounts` 列表一起清空，连带把原 unit 的 `BindPaths=` 也清掉。

所以 `narrow.conf` 必须先用 `BindReadOnlyPaths=` 清空，再完整重声明原 unit 的全部只读与可写挂载，并在 `CapabilityBoundingSet` 中并入 `CAP_NET_BIND_SERVICE`（用于绑定 443），以及配置 `ExecStopPost=-/usr/bin/nft delete table ip leigod_narrow` 确保停服时自动清理规则。

### 4. `acc-gw` 白名单解析器的两个怪癖

在测试最小化白名单时，发现 `acc-gw` 的解析器有两个非直觉行为：
- **拒绝 `0.0.0.0/1` 与 `0.0.0.0/8`**：最初想偷懒只写 `0.0.0.0/1` + `128.0.0.0/1` 覆盖全 IPv4，结果被 CIDR 解析器直接拒掉。最后改用 **51 条纯公网单播 IPv4 CIDR**（覆盖 `1.0.0.0`–`223.255.255.255`，精确剔除 `0.0.0.0/8`、RFC1918 私网、CGNAT、回环、链路本地与组播）。
- **`*.domain` 会被编译成精确匹配**：在 `pcdomain.txt` 里写 `*.pathofexile2.com` 反而匹配不到子域名，必须写裸域名（`pathofexile2.com`、`pathofexile.com`、`poecdn.com`），`acc-gw` 才会将其编译成通配规则（`complex_rules:3`）。

---

## 隔离命名空间全链路实测

正式部署前，先在 `unshare -Urn` 隔离网络命名空间中，用 Valve 真实的 `steam-launch-wrapper`（`SteamAppId=2694490 STEAM_LAUNCH_WRAPPER_SCOPE=1`）在内核 `7.3.6` 上跑完了 4 阶段验证：

| 阶段 | 测试动作 | 实测结果 |
| :--- | :--- | :--- |
| **启动预检** | `exec ./launcher.py` 后零 `sleep` 立即请求本地 HTTPS | 通过：父 PID 严格保持不变，立即返回 `pcipwhite=51 行`、`pcdomain=3 行` |
| **Phase A（无游戏运行）** | 外部进程向 `1.1.1.1:5353` 发 UDP 包 | 通过：`allowed_scopes=[]`，`eth0 TX +1`，`tun_PC TX +0` |
| **Phase B（Steam scope 出现）** | `steam-launch-wrapper` 创建 `app-steam-app2694490-<PID>.scope`，scope 内外同时各发 1 包 | 通过：`<0.3s` 自动同步 `nft`；scope 内 `eth0 +0, tun_PC +1`，外部 `eth0 +1, tun_PC +0` |
| **Phase C（游戏退出）** | 模拟游戏退出，scope 销毁 | 通过：自动重载 `table ip leigod_narrow`，恢复为 `allowed_scopes=[]` |
| **Phase D（热加载 AppID）** | 运行期间向 `appids.txt` 追加 `999999` | 通过：无需重启，watcher 实时输出 `appids reloaded: ['2694490', '999999']` |

---

## 部署结构、日常维护与回滚

整个方案落地后全系统只新增 5 个文件，零用户态文件：

- `/etc/systemd/system/leigod.service.d/narrow.conf`：systemd drop-in
- `/etc/leigod/narrow/launcher.py`：本地 HTTPS 白名单服务 + Steam scope 自动监控 + `exec run.sh`
- `/etc/leigod/narrow/appids.txt`：允许走加速的 Steam AppID 列表（默认 `2694490`）
- `/etc/leigod/narrow/hosts`：沙箱专用 hosts（将 `dfs01.nn.com` 指向 `127.0.0.1`）
- `/etc/leigod/narrow/dfs.pem`：单文件自签证书与私钥（`chmod 600`）

### 上线后验收命令

开启加速并启动游戏后，可以按下面三步快速确认是否工作正常：

```bash
# 1. 确认服务、443 监听与自动识别到的 Steam scope
systemctl is-active leigod.service
ss -tlnp | grep ':443'
sudo nft list table ip leigod_narrow
journalctl -u leigod.service -n 20 --no-pager | grep leigod-narrow

# 2. 确认自定义白名单已加载（预期 ip white size:51, domain white size:3 且 complex_rules:3）
grep -E "ip white size|domain white size|domain black size|get_domain_size|invalid ip cidr" /opt/leigod/log/acc_PC.log | tail -n 10

# 3. 确认游戏连接全部走加速（is_acc_:1），且无宿主机其他进程误入
grep "acc_analyse" /opt/leigod/log/acc_PC.log | tail -n 15
```

### 日常维护与一键回滚

- **新增加速游戏**：往 `/etc/leigod/narrow/appids.txt` 追加一行 Steam AppID 即可，无需重启服务，也无需改动 Steam 启动项。
- **按需覆盖白名单**：在 `/etc/leigod/narrow/white/` 下放置同名 `pcipwhite.txt` / `pcdomain.txt` / `pcdomainblack.txt` 即可热覆盖内置默认清单，重新开启加速生效。
- **完全回滚**：由于零改动 AUR 原包与 Steam 配置，删除 drop-in、`nft` 表和 `/etc/leigod/narrow` 后重启服务即可恢复原状：

```bash
sudo rm -f /etc/systemd/system/leigod.service.d/narrow.conf
sudo rmdir /etc/systemd/system/leigod.service.d 2>/dev/null || true
sudo nft delete table ip leigod_narrow 2>/dev/null || true
sudo rm -rf /etc/leigod/narrow
sudo systemctl daemon-reload
sudo systemctl restart leigod.service
```
