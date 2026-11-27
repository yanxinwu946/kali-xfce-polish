# XFCE 状态栏：Tokyo Night Storm

[返回仓库首页](../README.md)。

用于 Kali / Debian XFCE 4.20.x 的 genmon 状态栏。配置方法见仓库首页，这里说明脚本和样式细节。

## 文件

```text
statusbar/
├── gtk.css                     # genmon 胶囊样式（空内容自动隐藏）
└── scripts/
    ├── net-speed.sh            # 网速 genmon（下载蓝/上传橙 + 累计流量）
    ├── genmon-sys.sh           # 抽屉：内存/磁盘 → 天气 → 运行时间
    ├── configure-panel.sh      # 写 xfconf 面板插件并重启面板
    └── measure-panel.py        # AT-SPI 量插件宽度（可选）
```

面板顺序：`... 15(VPN IP) 30(sep) 25(网速) 28(sep) 24(系统占用) 29(sep) 13(CPU) ...`，separator 均为 `style=0`（透明）。

> Kali 的 `/usr/share/kali-themes/fix-old-genmon-config.sh` 会把 `plugin-15` 重置为 VPN IP 脚本，所以网速固定用 `plugin-25`、系统占用用 `plugin-24`，不要占用 `plugin-15`。

## 天气

`genmon-sys.sh` 的天气抽屉用**国内源**：

1. `myip.ipip.net`（国内站，直连）拿到出口城市
2. 百度天气按城市名查中文实时数据（不走 IP 定位）

原 wttr.in 是国际站，软路由会走代理，按海外出口 IP 定位到新加坡。改用国内站后梯子干扰不到，且直接返回中文描述。缓存 `~/.cache/xfce4-statusbar/weather.txt`（tab 分隔，TTL 600s），断网时用旧缓存兜底。运行时间只在 tooltip 显示，不占状态栏宽度。

## 胶囊样式

XFCE 4.20.7 的 separator 固定 8px，CSS 改不动其宽度；GTK3 CSS 也不支持 `!important`。genmon 给每个实例挂 `.genmon_plugin`，背景画在 `.genmon_imagebox`（内容容器）上，padding 画在子元素上：

```css
.genmon_plugin {
  background-color: transparent;
  padding-left: 0;
  padding-right: 0;
}

.genmon_imagebox {
  background-color: rgba(122, 162, 247, 0.16);
  border-radius: 12px;
}

/* 按钮两端留 padding，空 label 宽度归零 */
.genmon_imagebox > button.genmon_valuebutton { padding-left: 12px; padding-right: 12px; }
.genmon_imagebox > button.genmon_imagebutton { padding-left: 12px; padding-right: 2px; }
```

这样没有可见内容时（例如 VPN 断开只剩空 label），容器宽度归零，胶囊自然隐藏。

## 自定义

- 胶囊背景 / 间距：只改 `statusbar/gtk.css` 一处。
- 网速颜色：`scripts/net-speed.sh` 的 `#7aa2f7` / `#ff9e64`；内存 / 磁盘颜色：`scripts/genmon-sys.sh` 的 `mcolor` / `dcolor`。
- 指定网卡：`net-speed.sh wlan0` 或改面板里的插件命令；默认自动选第一个非 `lo` / `docker0` 的 IPv4 网卡。
- 脚本直出：`~/.local/bin/net-speed.sh`、`~/.local/bin/genmon-sys.sh`。

依赖：XFCE 4.20.x、`xfce4-genmon-plugin`、`xfconf-query`、`bash`、`curl`、`python3`、`ip`、`awk`。可选 `python3-gi` + `gir1.2-atspi-2.0`（仅 `measure-panel.py`）。
