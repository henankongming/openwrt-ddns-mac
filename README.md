# OpenWrt DDNS：按 MAC 获取 IPv6

本仓库保存针对 OpenWrt 官方源码的最小改动补丁，不复制整套 LuCI/ddns-scripts 源码。

## 上游源码基线

- `openwrt/luci`: `44f01161941456bf042f8d31181fabd4c4ce180f`
- `openwrt/packages`: `9f96ceb3194ee7db1ee3a7a4da02b3eb8b640071`

补丁以以上仓库的 `master` 内容为基线生成；应用到其他时间点的 master 前，请先检查并解决上下文差异。

## 功能

- 仅当 DDNS 服务的 IP 版本为 IPv6 时，LuCI 的 IP 来源列表才提供 `MAC`。
- MAC 下拉框复用 `network.fetchHostHints()`，不显示 IPv4；无 hostname 时显示“未知设备”，已保存但当前不在主机提示列表中的 MAC 仍会保留。
- UCI 字段为 `ip_source 'mac'` 和 `ip_mac 'AA:BB:CC:DD:EE:FF'`。
- 后端在现有 `get_current_ip()` 分支中查询 IPv6 邻居表，不改变 DDNS provider 或更新主循环。
- 从完整 IPv6 邻居表读取 MAC 对应记录，接受 `REACHABLE`、`STALE`、`DELAY`、`PROBE` 状态；排除 `FAILED`、`INCOMPLETE`。`STALE` 是正常的邻居缓存状态，不等同于设备离线。
- 排除 `fe80::/10` 链路本地地址、`fc00::/7` ULA、多播、未指定/回环和 IPv4-mapped IPv6 地址，并遵循 ddns-scripts 现有 `upd_privateip` 过滤策略。
- 对同一 MAC 存在多个符合条件的 IPv6 地址的情况采取 fail-closed：不猜测、不提交，按 ddns-scripts 的既有重试机制再次检测。

注意：Linux 邻居表不提供远端 IPv6 地址的 temporary/deprecated 标记。因此补丁无法从路由器端证明一个唯一的 REACHABLE 地址绝非临时地址；若多个候选地址同时可见，补丁会拒绝选择。需要设备稳定地址时，建议在客户端关闭隐私临时地址或使用固定 DHCPv6 地址，并在设备上验证。

## 应用补丁

在包含 OpenWrt 源码的工作区执行：

```sh
git -C openwrt/luci apply ../../openwrt-ddns-mac/patches/luci/001-ipv6-mac-source.patch
git -C openwrt/packages apply ../../openwrt-ddns-mac/patches/packages/001-ddns-scripts-ipv6-mac.patch
```

这里假设目录结构为：

```
workspace/
  openwrt/
    luci/
    packages/
  openwrt-ddns-mac/
```

如果你的源码目录不同，请相应调整路径。两个补丁可以独立应用到各自上游仓库。

## 编译

在 OpenWrt 构建根目录中：

```sh
./scripts/feeds update -a
./scripts/feeds install luci-app-ddns ddns-scripts
make package/feeds/luci/luci-app-ddns/compile V=s
make package/feeds/packages/ddns-scripts/compile V=s
```

具体 package target 可能随 feeds 布局而异；以本地 `./scripts/feeds list` 和 `make menuconfig` 中的软件包归属为准。

## 路由器验证

1. 查看 LuCI 主机提示是否能返回目标 MAC/hostname：

```sh
ubus call luci-rpc getHostHints
```

2. 查看目标 MAC 对应的 IPv6 邻居及状态（不要只用 `nud reachable` 过滤，因为正常设备可能处于 `STALE`）：

```sh
ip -6 neigh show
ip -6 neigh show | grep -i 'AA:BB:CC:DD:EE:FF'
```

3. 通过 helper 检查 MAC 来源（返回码为 0 表示检测成功）：

```sh
/usr/lib/ddns/dynamic_dns_lucihelper.sh -6 -m AA:BB:CC:DD:EE:FF get_local_ip
echo $?
```

4. 查看服务日志：

```sh
logread -e ddns
cat /var/log/ddns/<service-section>.log
```

5. 分别验证 IPv4 + network/web/interface/script、IPv6 + 原有来源，以及 IPv6 + MAC；目标设备断开后，内核可能暂时保留 `STALE` 邻居缓存；因此应结合实际断连测试确认行为。补丁只按允许的 NUD 状态和地址范围筛选，不把 `STALE` 一概视为离线。若同一 MAC 对应多个可达全局 IPv6，日志应显示拒绝歧义选择。

## 本次检查范围

LuCI 页面使用现有 `network.fetchHostHints()`；ddns-scripts 使用现有 `get_current_ip()`。无需改动 `dynamic_dns_updater.sh` 的执行流程，也无需增加 provider、守护进程或额外软件包。
