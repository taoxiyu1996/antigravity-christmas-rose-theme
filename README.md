# Christmas Rose (冬夜星树) — Antigravity Dark Theme Plugin

为 **Google Antigravity** 打造的原生深色圣诞主题插件，零入侵、无需修改客户端本体，安装后即可在主题列表中一键启用。

## 主题特色

- **深蓝灰冬夜底色**（取自雪夜暮色与远林）：
  - 主背景 `#1F2734` · 侧边栏 `#161C26` · 卡片与输入框 `#293342`
  - 正文 `#EEF1F9`（对比度：背景 `13.29:1` / 卡片 `11.29:1`）
  - 细边框 `#CCCFF224` · 卡片边框 `#EFCCEA36`
- **雪村粉玫点缀与语法高亮**：
  - 主高亮粉玫 `#E892C8`（按钮文字 `#161C26`，对比度 `7.63:1`）
  - 行内代码 `#F4C5E6` · 链接矢车菊蓝 `#93B4EB`
  - 状态色：松枝绿 `#82C8B5` · 烛光暖金 `#F5D89A` · 缎带红 `#F4767B`
- **轻盈动态 SVG 壁纸**（全部支持 `prefers-reduced-motion: reduce` 减弱动态效果）：
  - `assets/home-wallpaper.svg`：冬夜孤立星光云杉、远林地平线与斜坡雪地，搭配渐变发光六芒星与三层细雪。
  - `assets/chat-wallpaper.svg`：低干扰深蓝灰底色 + 三层轻柔小圆点飘雪。
  - `assets/chat-column-wallpaper.svg`：根级 `100% × 100%` 无 `viewBox` 渲染，1:1 像素零拉伸；动态云杉与六芒星锚定在聊天输入框右肩上方，树根落入输入框顶部积雪带。
  - `assets/logo.svg`：配套插件图标。

## 在新电脑上安装

### 方式一：Windows PowerShell 一键安装（无需 Git）

打开 PowerShell，粘贴并执行以下命令：

```powershell
$zip = Join-Path $env:TEMP 'christmas-rose-dark.zip'
$extract = Join-Path $env:TEMP 'christmas-rose-dark-extract'
$pluginsDir = Join-Path $env:USERPROFILE '.gemini\config\plugins'
$target = Join-Path $pluginsDir 'christmas-rose-dark'

Invoke-WebRequest -Uri 'https://github.com/taoxiyu1996/antigravity-christmas-rose-theme/archive/refs/heads/main.zip' -OutFile $zip
if (Test-Path $extract) { Remove-Item $extract -Recurse -Force }
Expand-Archive -Path $zip -DestinationPath $extract -Force

New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
if (Test-Path $target) { Remove-Item $target -Recurse -Force }
Move-Item -Path (Join-Path $extract 'antigravity-christmas-rose-theme-main') -Destination $target

Remove-Item $zip, $extract -Recurse -Force
Write-Host "已安装到: $target"
```

### 方式二：macOS / Linux 一键安装

使用 Git：

```bash
mkdir -p ~/.gemini/config/plugins
rm -rf ~/.gemini/config/plugins/christmas-rose-dark
git clone https://github.com/taoxiyu1996/antigravity-christmas-rose-theme.git ~/.gemini/config/plugins/christmas-rose-dark
```

若未安装 Git，可使用 `curl` + `unzip`：

```bash
mkdir -p ~/.gemini/config/plugins
curl -fsSL https://github.com/taoxiyu1996/antigravity-christmas-rose-theme/archive/refs/heads/main.zip -o /tmp/christmas-rose-dark.zip
rm -rf /tmp/antigravity-christmas-rose-theme-main ~/.gemini/config/plugins/christmas-rose-dark
unzip -q /tmp/christmas-rose-dark.zip -d /tmp
mv /tmp/antigravity-christmas-rose-theme-main ~/.gemini/config/plugins/christmas-rose-dark
rm -f /tmp/christmas-rose-dark.zip
```

### 方式三：手动下载 ZIP 安装

1. 在本仓库页面点击 **Code → Download ZIP** 并解压。
2. 将解压后的文件夹重命名为 `christmas-rose-dark`（确保文件夹内直接包含 `plugin.json`、`themes/`、`assets/`）。
3. 将整个 `christmas-rose-dark` 文件夹放入全局插件目录：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\`
   - **macOS / Linux**：`~/.gemini/config/plugins/`

## 启用与使用说明

1. 新复制插件后，如界面暂未刷新出该插件，请**重启或刷新 Antigravity**。
2. 打开 **Customizations / Plugins** → **Christmas Rose (冬夜星树)** → 点击 **Apply**；也可以随时在 **Settings > Appearance > Preset** 中选择 **圣诞玫红** 或切回 `Default`。
3. 打开 **New chat**（主页）或任意对话即可预览动态星树与飘雪效果。
4. **关于输入框顶部雪条与四角冰霜**：若希望输入框内部保持纯色 `#293342` 不带冰霜纹理，可在 **Settings > Appearance > Seasonal touches** 中关闭客户端自带的冬季彩蛋（或悬停输入框上方雪区点击 **Hide snow**）；关闭后本主题自带的细腻飘雪和右上角动态六芒星圣诞树仍会完整保留。
   > 小提示：树根默认贴合开启 **Seasonal touches** 时的白色积雪带上沿；若关闭后觉得高度需微调，可直接编辑 `assets/chat-column-wallpaper.svg` 中的 `transform-origin` 与树坐标。

## 文件结构

```text
christmas-rose-dark/
├── plugin.json
├── README.md
├── themes/
│   └── christmas-rose-dark.json
└── assets/
    ├── logo.svg
    ├── home-wallpaper.svg
    ├── chat-wallpaper.svg
    └── chat-column-wallpaper.svg
```
