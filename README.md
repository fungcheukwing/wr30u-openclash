# WR30U（112M 布局）闭源驱动 + OpenClash 固件

基于 `hanwckf/immortalwrt-mt798x`（ImmortalWrt 21.02 分支，内核 5.4，MTK 闭源 mtwifi + HNAT），只保留系统必要组件与 OpenClash。

## 编译配置

- 设备：`xiaomi_mi-router-wr30u-112m`（大分区 112M，对应 hanwckf bl-mt798x uboot 的 immortalwrt-112m 布局）
- 无线：闭源 mtwifi（`kmod-mt_wifi` + `mtwifi-cfg` 配置工具），默认开启 802.11k/v
- 有线：MTK 原厂驱动 + HNAT/PPE 硬件加速（`luci-app-turboacc-mtk` 里可开关）
- 新增：`luci-app-openclash` 及依赖（dnsmasq-full、ip-full、ruby、kmod-tun、kmod-inet-diag、iptables-mod-tproxy、ipset）
- 精简：移除 UPnP、EQoS、htop、tcpdump

## 产物

- `*xiaomi_mi-router-wr30u-112m-squashfs-factory.bin`：在 hanwckf uboot 的 Web 恢复界面刷入用
- `*xiaomi_mi-router-wr30u-112m-squashfs-sysupgrade.bin`：系统内 sysupgrade 升级用

## 刷机

1. 断电，按住 reset 再上电 ~10s 进入 uboot，电脑设为 192.168.1.2/24，打开 192.168.1.1。
2. 分区布局选 **immortalwrt-112m**，上传 `factory.bin` 并执行 update。
3. 重启后管理地址 192.168.1.1，用户名 root，密码空（首次登录自行设置）。
4. 进「服务 → OpenClash」下载内核（首次需在线更新内核），再导入订阅配置。

## 注意

- 该分支内核锁在 5.4，与 OpenWrt 主线 22.03/23.05/24.10 的软件包不通用，不要混用官方 opkg 源。
- 112M 布局不做 NMBM 坏块管理，务必先备份原厂分区。
