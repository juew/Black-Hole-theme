<div align="center">

<img src="assets/logo.svg" alt="Event Horizon Logo" width="88" height="88" />

# Event Horizon · 黑洞动态主题

**An animated black hole & starship dark UI theme plugin for [Antigravity](https://antigravity.google).**  
**面向 Antigravity 的原生动画黑洞吸积盘与深空星舰暗黑主题插件。**

[中文介绍](#中文介绍) · [English](#english)

<br />

<img src="assets/photon-ring-full.webp" alt="Event Horizon Full-Disk Animated Preview" width="860" />

</div>

---

## 中文介绍

### 主题特性

- **全盘开普勒流动物理解算动态壁纸（`960×540` · `60 fps` · `3.85 MiB`，≤ 4 MiB 上限）**：由 WebGL2 相对论测地线着色器烘焙为纯不透明极速解码 60 fps 无缝循环动态 WebP（[`assets/photon-ring-full.webp`](assets/photon-ring-full.webp)），完整还原前后盘 $R^{-3/2}$ 开普勒差速旋转、引力透镜光子环包裹流光、星海微闪与飞船蓝焰脉动；零脚本依赖，在 Antigravity 客户端与 GitHub README 中均可原生流畅播放。
- **首页沉浸 + 对话防干扰双层调校**：
  - **Home 首页**（`opacity: 0.98`）：全视觉呈现黑洞吸积盘与引力环动效。
  - **Chat 对话页**（`opacity: 0.24`）：低透明度微动背景，兼顾深空氛围与长文本、代码块的阅读清晰度。
- **星际科幻暗黑配色与代码高亮（通过 WCAG AA 对比度校验）**：
  - 深空宇宙底色 `#06090f` · 半透明星舰玻璃卡片 `#0e1421e6`
  - 吸积盘熔岩金主色 `#f2a24c` · 离子尾焰冰蓝代码与链接色 `#7cd8ff` / `#6ed2ff`
  - 完整定制 Prism 语法高亮，正文对比度 `17.38:1`，按钮 `9.42:1`，注释 `5.49:1`。

### 快速安装

将本仓库直接克隆到 Antigravity 的全局插件目录即可（插件目录名建议使用 `event-horizon-theme`）：

#### macOS / Linux

```bash
git clone https://github.com/juew/Black-Hole-theme.git ~/.gemini/config/plugins/event-horizon-theme
```

#### Windows (PowerShell)

```powershell
git clone https://github.com/juew/Black-Hole-theme.git "$env:USERPROFILE\.gemini\config\plugins\event-horizon-theme"
```

#### 手动下载 ZIP 安装

1. 点击本仓库页面右上角 **Code → Download ZIP** 下载并解压。
2. 将解压后的文件夹重命名为 `event-horizon-theme`，放入：
   - **macOS / Linux**：`~/.gemini/config/plugins/event-horizon-theme`
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\event-horizon-theme`

### 如何启用与切换

1. 打开 Antigravity（若客户端已打开但暂未刷出新插件，刷新或重启一次客户端）。
2. 进入 **Customizations / Plugins** → 打开 **Event Horizon** → 在 **Themes** 卡片点击 **Apply**；  
   或直接前往 **Settings > Appearance > Preset** 选择 **Event Horizon**。
3. 打开 **New chat**（Home 页）或任意对话窗口即可预览动态壁纸。随时可在 **Settings > Appearance > Preset** 切回 `Default`。

### 自定义微调

编辑 [`themes/event-horizon.json`](themes/event-horizon.json) 中的 `wallpapers` 字段即可实时生效（保存后在主题页重新点击 **Apply** 刷新）：

- **调整对话页壁纸亮度**：修改 `wallpapers.chat.opacity`（取值 `0` 到 `1`，默认 `0.24`）。
- **关闭对话页壁纸（仅保留首页动态）**：删除 `wallpapers.chat` 配置块即可。

### 目录结构

```text
event-horizon-theme/
├── plugin.json                 # 插件清单元数据
├── README.md                   # 中英文说明文档
├── themes/
│   └── event-horizon.json      # 暗色配色、语法高亮与壁纸配置
├── assets/
│   ├── logo.svg                # 插件矢量图标
│   └── photon-ring-full.webp   # 全盘流动 60 fps 动态黑洞壁纸 (3.85 MiB)
```

---

## English

### Features

- **Full-Disk Relativistic Animated Wallpaper (`960×540` · `60 fps` · `3.85 MiB`, within the 4 MiB theme limit)**: Baked directly from a WebGL2 geodesic shader into a zero-alpha fast-decode 60 fps seamless animated WebP ([`assets/photon-ring-full.webp`](assets/photon-ring-full.webp)), featuring $R^{-3/2}$ Keplerian foreground/background plasma flow, gravitational-lensing photon-ring sweep, starfield parallax, and pulsing starship ion thrusters—zero scripts required, playing natively in both Antigravity and GitHub README.
- **Balanced Home & Chat Surfaces**:
  - **Home** (`opacity: 0.98`): Full-presence animated black hole backdrop.
  - **Chat** (`opacity: 0.24`): Subtle ambient motion tuned to keep prose, tool rows, and code blocks crisp and legible.
- **WCAG AA Verified Dark Palette & Syntax Highlighting**:
  - Deep-space canvas `#06090f` & translucent starship-glass cards `#0e1421e6`
  - Molten accretion-disk gold primary `#f2a24c` & ion-thruster cyan accents `#7cd8ff` / `#6ed2ff`
  - Full Prism syntax token overrides (body text `17.38:1`, primary controls `9.42:1`, comments `5.49:1`).

### Installation

Clone this repository directly into your Antigravity global plugins directory:

#### macOS / Linux

```bash
git clone https://github.com/juew/Black-Hole-theme.git ~/.gemini/config/plugins/event-horizon-theme
```

#### Windows (PowerShell)

```powershell
git clone https://github.com/juew/Black-Hole-theme.git "$env:USERPROFILE\.gemini\config\plugins\event-horizon-theme"
```

#### Manual ZIP Install

1. Click **Code → Download ZIP** and extract the archive.
2. Rename the extracted folder to `event-horizon-theme` and move it to:
   - **macOS / Linux**: `~/.gemini/config/plugins/event-horizon-theme`
   - **Windows**: `%USERPROFILE%\.gemini\config\plugins\event-horizon-theme`

### How to Apply

1. Open Antigravity (if it was already running and the new directory hasn't appeared yet, refresh or restart the app).
2. Open **Customizations / Plugins** → **Event Horizon** → click **Apply** on the **Event Horizon** card under **Themes**;  
   or go to **Settings > Appearance > Preset** and select **Event Horizon**.
3. Open **New chat** (Home) or any conversation to preview the animated wallpaper. You can switch themes or revert to `Default` anytime under **Settings > Appearance > Preset**.

### Customization

Edit `wallpapers` in [`themes/event-horizon.json`](themes/event-horizon.json) and re-click **Apply** to refresh:

- **Adjust chat wallpaper visibility**: Change `wallpapers.chat.opacity` (range `(0, 1]`, default `0.24`).
- **Home-only wallpaper**: Remove the `wallpapers.chat` block to keep conversations on a pure `#06090f` backdrop.

### Repository Layout

```text
event-horizon-theme/
├── plugin.json                 # Plugin manifest metadata
├── README.md                   # Bilingual documentation (ZH / EN)
├── themes/
│   └── event-horizon.json      # Dark palette, Prism syntax, and wallpaper config
├── assets/
│   ├── logo.svg                # Plugin vector icon
│   └── photon-ring-full.webp   # Full-disk 60 fps animated WebP wallpaper (3.85 MiB)
```
