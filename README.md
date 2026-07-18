# N1 OpenWrt 自编译固件

## 特性
- **底层系统**: ImmortalWrt (fw4/nftables，透明代理原生支持)
- **界面主题**: Argon (LEDE 风格)
- **代理翻墙**: PassWall + OpenClash + Xray + sing-box
- **网络加速**: BBR + Flow Offloading + irqbalance
- **默认设置**: IP 192.168.2.254，旁路由模式

## 预装软件
- luci-app-passwall (含 Xray + sing-box)
- luci-app-openclash
- luci-theme-argon
- chinadns-ng
- WiFi 支持
- USB 网卡支持

## 使用方法
1. 从 Releases 下载 `openwrt_s905d_*.img.gz`
2. 用 balenaEtcher 写入 U 盘
3. 插入 N1 启动
4. 访问 http://192.168.2.254 (密码: password)

## 编译
Push 到 main 分支或手动触发 Actions 即可自动编译。
