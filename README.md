# Kali XFCE Polish

Kali / Debian XFCE 4.20 桌面美化配置：中文字体（霞鹜文楷）、kitty 终端（Catppuccin Mocha）、Tokyo Night Storm 状态栏。

这是一份**纯配置仓库**——没有安装脚本，按下面的路径手动放到对应位置即可。全部为用户级配置（`~/.config`、`~/.local`），不碰系统目录。

## 结构

```text
.
├── fonts/
│   └── fonts.conf              # 中文优先霞鹜文楷的 fontconfig 规则
├── terminals/
│   └── kitty.conf              # kitty 完整配置
└── statusbar/
    ├── gtk.css                 # genmon 胶囊样式（空内容自动隐藏）
    └── scripts/
        ├── net-speed.sh        # 网速 genmon（下载蓝/上传橙 + 累计流量）
        ├── genmon-sys.sh       # 抽屉：内存/磁盘 → 天气 → 运行时间
        ├── configure-panel.sh  # 写面板插件配置并重启面板（可选）
        └── measure-panel.py    # AT-SPI 量插件宽度（可选）
```

## 手动安装

字体需自行安装（[霞鹜文楷 Screen](https://github.com/lxgw/LxgwWenKai-Screen)、[Maple Mono Nerf](https://github.com/SpaceTimee/Fusion-JetBrainsMapleMono)），然后：

```bash
# fontconfig：中文优先文楷
mkdir -p ~/.config/fontconfig
cp fonts/fonts.conf ~/.config/fontconfig/fonts.conf
fc-cache -f

# kitty 终端
mkdir -p ~/.config/kitty
cp terminals/kitty.conf ~/.config/kitty/kitty.conf

# 状态栏脚本 + CSS
mkdir -p ~/.local/bin ~/.config/gtk-3.0
cp statusbar/scripts/*.sh ~/.local/bin/
chmod +x ~/.local/bin/*.sh
cp statusbar/gtk.css ~/.config/gtk-3.0/gtk.css

# 面板插件配置（可选，会写 xfconf 并重启面板，先备份）
cp statusbar/scripts/configure-panel.sh ~/.local/bin/
~/.local/bin/configure-panel.sh
```

重启已打开的应用让字体生效；kitty 用 `ctrl+shift+,` 重载配置。

## 字体策略

`fonts/fonts.conf` 只对 `lang=zh` 生效，用 `binding="strong"` + `prepend` 把文楷插到 `sans-serif / serif / monospace` 最前；英文与无语言标记仍走 DejaVu，缺字回退 Noto CJK / Droid Sans Fallback / Emoji。

```bash
fc-match 'sans-serif:lang=zh-cn'   # LXGW WenKai Screen
fc-match 'monospace:lang=zh-cn'    # LXGW WenKai Mono Screen
fc-match monospace                 # DejaVu Sans Mono
```

## 状态栏

- 网速：下载蓝 `#7aa2f7` / 上传橙 `#ff9e64`，tooltip 带本次启动累计流量，点击开 `nm-connection-editor`
- 系统占用抽屉：内存紫 / 磁盘绿阈值变色，点击循环切换 内存/磁盘 → 天气 → 运行时间
- 天气：国内源（国内出口 IP 定位城市 + 百度天气），避开代理按海外 IP 定位到新加坡；10 分钟缓存，断网用旧缓存兜底
- 胶囊：`.genmon_plugin` 通用样式，背景画在内容容器上，空内容时宽度归零自动隐藏（如 VPN 断开）

> Kali 的 `/usr/share/kali-themes/fix-old-genmon-config.sh` 会把 `plugin-15` 重置为 VPN IP 脚本，所以网速固定用 `plugin-25`、系统占用用 `plugin-24`，不要占用 `plugin-15`。

细节见 [statusbar/README.md](statusbar/README.md)。

## 依赖

XFCE 4.20.x、`xfce4-genmon-plugin`、`xfconf-query`、`bash`、`curl`、`python3`、`ip`、`awk`。可选：`python3-gi` + `gir1.2-atspi-2.0`（仅测宽脚本）。
