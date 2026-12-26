# 哈Gemi 主题套件 · Antigravity HaGemi Theme

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-ff4d84.svg)](LICENSE) [![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Theme_Plugin-6cf2ea.svg)](plugin.json)

面向 **Antigravity** 的第三方社区角色主题插件，收录 **「哈Gemi · 午夜印画」（深 / 浅）**、**「哈Gemi · 午夜列车」（深）** 与纯净无底图的 **「哈Gemi · Q版极简」（深 / 浅）** 共五套原创预设，配备专属代码高亮，以及贴合聊天输入框上沿的 **12 表情动态互动 Q 版探头**。

## 主题预览

### 全幅插画系列（午夜印画 深/浅 · 午夜列车 深）
![哈Gemi 全幅插画主题预览](https://raw.githubusercontent.com/PorisRora/antigravity-hagemi-theme/main/docs/preview.png)

### 纯净极简系列（Q版极简 浅/深 — 仅留主页 Q 版与聊天输入框探头）
![哈Gemi Q版极简预览](https://raw.githubusercontent.com/PorisRora/antigravity-hagemi-theme/main/docs/chibi-minimal-preview.png)

---

## 输入框 12 表情动态 Q 版

![哈Gemi 动态 Q 版演示](https://raw.githubusercontent.com/PorisRora/antigravity-hagemi-theme/main/docs/chibi-demo.gif)

![哈Gemi 12 表情全览与躲框换脸示意](https://raw.githubusercontent.com/PorisRora/antigravity-hagemi-theme/main/docs/chibi-12-expressions.png)

- **双形态贴框陪伴**：聊天输入框上沿常驻粗线萌系画风的哈Gemi（**午夜印画 / Q版极简**为经典发饰造型，**午夜列车**配专属**车长帽 + 金色流光**），双爪 0px 贴合输入框边缘，并随头身动作轻轻按压微动。
- **12 种独立分层表情**：脸底、眉眼、嘴型、左右手完全独立分层，内置 **01 微笑 · 02 星星眼 · 03 俏皮眨眼 · 04 大笑 · 05 鼓腮 · 06 惊讶 · 07 委屈 · 08 害羞 · 09 得意 · 10 呆萌口水 · 11 打哈欠 · 12 安睡** 共 12 种神态。
- **同步“躲框换脸”动画**：每 9 秒一拍，露脸停留期间表情完全锁定不突兀闪切；仅在缩回输入框背后、侧边星星同步收起、只剩猫耳与小爪露出时悄悄切换下一张表情，再轻弹探起展示新表情。
- **细节与无障碍**：仅在 7 个睁眼表情中段自然眨眼，闭眼/笑眼/安睡表情自动停用眨眼避免重影；纯 CSS SVG 驱动（零 JS），系统开启 `prefers-reduced-motion`（减弱动态效果）时自动转为静态展示。

---

## 包含预设

| 预设名称 | 模式 | 视觉风格与亮点 |
| :--- | :---: | :--- |
| **哈Gemi · 午夜印画** | 浅色 (`light`) | 暖和纸米白 `#fff8ef` + 绯红点缀、折纸飞燕与纸飞机 Q 版主页、柔和水彩聊天底图 |
| **哈Gemi · 午夜印画** | 深色 (`dark`) | 午夜深紫 `#0d0a24` + 霓虹绯粉 + 星金代码高亮、星月夜景主页与聊天暗幕 |
| **哈Gemi · 午夜列车** | 深色 (`dark`) | 深海夜蓝 `#0c1424` + 暖琥珀灯效、移动星光大桥列车与专属**车长帽 Q 版**探头 |
| **哈Gemi · Q版极简** | 浅色 (`light`) | 纯净暖和纸 `#fff8ef` 零背景插画干扰、仅保留主页读书 Q 版星图与输入框 12 表情 Q 版 |
| **哈Gemi · Q版极简** | 深色 (`dark`) | 纯净午夜深紫 `#0d0a24` 零背景插画干扰、仅保留主页读书 Q 版星图与输入框 12 表情 Q 版 |

### 视觉与工程细节
- **全比例无断层适配**：主页与聊天壁纸覆盖 `21:9` 超宽屏、`16:9`、`4:3`、`1:1` 及窄分屏视口，无底边硬切线，主页欢迎语自动错开人物双瞳。
- **WCAG AA 可读性保障**：所有正文、按钮、链接、代码高亮与注释对比度均针对实际壁纸叠加像素完成校验。

---

## 快速安装

### 方式一：一句话让 Antigravity Agent 自动安装（推荐）

直接复制下面这段话发送给你的 Antigravity Agent，即可全自动完成拉取、校验并弹出应用链接：

```text
请帮我安装 GitHub 上的 Antigravity 主题插件 https://github.com/PorisRora/antigravity-hagemi-theme：
将仓库克隆或下载到全局插件目录 ~/.gemini/config/plugins/antigravity-hagemi-theme（Windows 为 %USERPROFILE%\.gemini\config\plugins\antigravity-hagemi-theme），确认 plugin.json 和 themes/ 完整无误后，给我打开该主题插件页的直达链接。
```

### 方式二：手动命令行安装

#### Windows (PowerShell)
```powershell
git clone https://github.com/PorisRora/antigravity-hagemi-theme.git "$HOME\.gemini\config\plugins\antigravity-hagemi-theme"
```

#### macOS / Linux
```bash
git clone https://github.com/PorisRora/antigravity-hagemi-theme.git ~/.gemini/config/plugins/antigravity-hagemi-theme
```

> 没有安装 `git` 时，也可以在仓库页面点击 **Code → Download ZIP**，解压并将整个文件夹重命名为 `antigravity-hagemi-theme` 放入 `~/.gemini/config/plugins/` 即可。

---

## 启用与推荐设置

1. **应用主题**：打开 Antigravity 的 **Plugins / Customizations** 页面找到 **「哈Gemi 主题套件」**，点击任意预设卡片上的 **Apply**（如果列表未立即刷新，重启一次客户端即可）。
2. **随时切换或还原**：前往 **Settings → Appearance → Preset**，在 **哈Gemi · 午夜印画**（深/浅）、**哈Gemi · 午夜列车**（深）与 **哈Gemi · Q版极简**（深/浅）之间切换，或随时切回 `Default`。
3. **最佳观感建议**：
   - 推荐在 **Settings → Appearance** 中**关闭 Strong contrast（强对比度）**。强对比度模式会在整个壁纸层上方叠加一层系统 55% 雾面遮罩，导致输入框上的 Q 版小人显得偏灰；本主题已在 Q 版下方内置了柔和的阅读遮罩（或直接选用零底图的「Q版极简」），关闭强对比度即可同时获得“正文清晰护眼 + Q 版 100% 鲜亮”。
   - 新建 **New chat** 可预览主页壁纸，进入任意对话即可看到输入框上沿的动态 Q 版探头。

---

## 目录结构

```text
antigravity-hagemi-theme/
├── plugin.json                              # 插件清单
├── README.md                                # 使用说明
├── LICENSE                                  # CC BY-NC-SA 4.0 协议
├── docs/
│   ├── preview.png                          # 三套全幅插画主题预览图
│   ├── chibi-minimal-preview.png            # Q版极简深浅双色预览图
│   ├── chibi-12-expressions.png             # 12 表情全览与躲框换脸分解图
│   └── chibi-demo.gif                       # 输入框动态 Q 版演示 GIF
├── themes/
│   ├── hagemi-midnight-print-dark.json      # 哈Gemi · 午夜印画（深色）
│   ├── hagemi-midnight-print-light.json     # 哈Gemi · 午夜印画（浅色）
│   ├── hagemi-midnight-train-dark.json      # 哈Gemi · 午夜列车（深色）
│   ├── hagemi-chibi-minimal-dark.json       # 哈Gemi · Q版极简（深色）
│   └── hagemi-chibi-minimal-light.json      # 哈Gemi · Q版极简（浅色）
└── assets/
    ├── logo.png
    ├── midnight-print-dark-{home,chat,column}.svg
    ├── midnight-print-light-{home,chat,column}.svg
    ├── midnight-train-dark-{home,chat,column}.svg
    ├── chibi-minimal-dark-{home,column}.svg
    └── chibi-minimal-light-{home,column}.svg
```

---

## 许可协议与致谢

本项目为第三方社区自制主题，与 Google / Antigravity 官方无从属或合作关系。

- **开源与美术协议**：全仓库统一采用 **[CC BY-NC-SA 4.0](LICENSE)**（署名 — 非商业性使用 — 相同方式共享 4.0 国际许可协议），禁止用于任何商业用途。
- **作者**：[PorisRora](https://github.com/PorisRora)
- **角色设定致谢**：角色形象基于 **[ZipZipPipe（胖次狐）](https://space.bilibili.com/4168597)** 的原立绘，并参考 [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)（CC BY-NC-SA 4.0）进行二次改设与衍生创作。
