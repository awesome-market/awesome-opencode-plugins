# 终末地平面设计 · Endfield Graphic Design Skill

一个 [OpenCode](https://opencode.ai) 技能：把《明日方舟：终末地》官方视觉里反复出现的版式、配色、字体与图形语言，压缩成**可执行的平面设计规则 + 可直接改的 HTML 模板**。

用于做海报、KV、干员档案卡、研发通讯栏目页、暗色终端警告屏、版本日历、活动网页、PPT 封面、社媒图、UI 卡片——任何需要「终末地味 / 工业科技档案风 / 信号黄」的东西。

> 非官方同人项目，与 Hypergryph（鹰角网络）无关。仓库内**不含任何官方图片**，详见文末[版权](#版权)。

## 预览

| S1 经典信号黄（横版 KV） | S1 红黑变体 | S2 暗色终端 |
|---|---|---|
| ![](templates/previews/kv_classic.jpg) | ![](templates/previews/kv_red.jpg) | ![](templates/previews/kv_terminal.jpg) |

| S1 竖版干员档案卡 |
|---|
| ![](templates/previews/card.jpg) |

全部为仓库内模板的真实渲染截图（1920×1080 / 1080×1920），不是官方图。

## 安装

克隆到 OpenCode 的全局技能目录，目录名即技能 ID：

```sh
git clone https://github.com/4zyz4/endfield-design-skill.git \
  ~/.config/opencode/skills/endfield-design
```

（Windows 为 `%USERPROFILE%\.config\opencode\skills\endfield-design`；也可以只放到某个项目的 `.opencode/skills/endfield-design`。）

重启 OpenCode 后，提到「终末地风格 / Endfield style / 信号黄 / 干员档案卡 / 研发通讯」等词即可自动触发，或直接用 `@endfield-design`。技能通过读取 `SKILL.md` 的 frontmatter 被发现，无需其他配置。

## 里面有什么

```
.
├── SKILL.md                      # 技能主入口：五句话心法、8 子风格选型、取色、字体、模板用法、渲染验证、QA、版权
├── references/
│   ├── style-guide.md            # 核心长文：十条风格 DNA、8 个子风格完整配方、字体系统、6 种版面骨架、部件库画法、反模式、AI 生图提示词
│   ├── palette.md                # 人读版实测色板：比例统计、渐变/纹理 CSS、五套主题 token
│   ├── palette.json              # 同上，机器可读（含 789 张图的取样统计）
│   └── image-index.md            # 149 张代表图索引，按 15 类版式编排：图号、库内路径、看点
├── templates/
│   ├── kv-classic.html           # S1 横版 KV 1920×1080（classic / red / terminal 三主题）
│   ├── operator-card.html        # S1 竖版档案卡 1080×1920
│   ├── kv-terminal.html          # S2 暗色终端警报屏 1920×1080
│   └── previews/                 # 上面 4 张渲染预览
├── scripts/
│   ├── fetch_library.py          # 从原站 JSON 索引 + CDN 下载参考图库（798 张，约 2 GB）
│   ├── make_contact_sheets.py    # 把图库切成 5×4 拼版，每格标注图号
│   ├── color_stats.py            # 复现 palette.md 的像素统计
│   └── render.sh                 # headless Firefox 截图封装
└── assets/                       # 放你自己的 Logo / 立绘 / 纹理，模板用相对路径引用
```

模板是纯 HTML/CSS/SVG，零外部依赖（字体走系统字体栈），浏览器打开即可改文案、换色、截图导出。

## 八个子风格

| 代号 | 子风格 | 用在什么场景 | 基底 / 主色 |
|---|---|---|---|
| **S1** | 经典信号黄（档案/蓝图）**默认** | 海报、KV、档案卡、栏目头图、PPT | 白纸 + 黄 `#FFFF0E` / `#FFFD3E` |
| **S2** | 暗色终端（警戒/HUD） | 故障/警告/系统界面/倒计时预告 | 黑屏 + 琥珀黄 + 白 |
| **S3** | 危机红黑（硬核/对抗） | 高燃活动、赛事、限定宣发 | 红黑 + `#C7222F` / `#EA0737` |
| **S4** | 故障墨迹拼贴（实验/叙事） | 挑战玩法、世界观、概念稿 | 灰白 + 墨黑 + 电光蓝/青/红块 |
| **S5** | 东方墨金（国风/雅致） | 国风版本、节令、文化联动 | 宣纸米白 + 墨黑 + 金 `#DBC17B` |
| **S6** | 活力橙（轻快/庆典） | 版本前瞻、周年、综艺、福利 | 橙黄流体 `#FF8702` + 撞色贴纸字 |
| **S7** | 冷青冰蓝（清冷/水/雪） | 春季、水/雪主题、治愈系 | `#69A7C9` / `#477AC3` / `#16457A` |
| **S8** | 节庆红金（年味/客栈） | 春节、中秋、庙会、限定皮肤 | 米白 + 朱红 + 金 + 墨绿 |

不确定就选 S1。完整配方（比例、部件、反模式）在 `references/style-guide.md`。

## 风格五句话

1. **双基底**：白纸方格纸 `#F2F2F0`（4.5% 黑网格）或黑屏终端 `#0A0A0A`，不要米色/奶油底（墨金主题除外）。
2. **单强调色 ≤15%**：默认信号黄 `#FFFF0E / #FFFD3E / #FFF15F`，其余全是黑白灰（实测中位高饱和占比仅 6.6%）。
3. **黄带 + 压边巨字**：贯穿全幅的纯黄横带，超大 900 字重纯黑标题贴边甚至被裁切。
4. **极端层级 + 硬边**：巨字 120–260px、正文 24–32px、等宽元数据 10–14px；斜切、三角、警示条纹、0–4px 圆角、无软阴影。
5. **档案细节与印刷残留**：`// ARKNIGHTS:ENDFIELD`、`[ ]`/`「」`、`10 / 15`、幽灵描边大字、等距线稿 + 虚线引出线数字圆标、半调网点、套准色条（品红 `#F82CA9` / 薄荷 `#5EFECF` / 黄 `#FAFA3F` / 黑）。

## 渲染

`scripts/render.sh` 用 headless Firefox 截图，无需 Chromium / Puppeteer：

```sh
./scripts/render.sh templates/kv-classic.html out.png 1920 1080
```

等价的原始命令（`MOZ_HEADLESS` 与软件 GL 是必须的，否则无 X 环境会挂）：

```sh
export MOZ_HEADLESS=1 LIBGL_ALWAYS_SOFTWARE=1
firefox --headless --profile /tmp/ffprof \
  --screenshot out.png --window-size=1920,1080 \
  "file://$PWD/templates/kv-classic.html"
```

出 2× 图：`--window-size=3840,2160`，或给模板根元素加 `zoom:2`。

## 参考图库（不随仓库分发）

风格结论来自对 9 个相册、798 张官方图的逐张浏览与像素统计。这些图版权归鹰角，因此**不进仓库**。想复现研究过程就自己抓一份：

```sh
python3 scripts/fetch_library.py --out ./library          # ~2 GB，仅本地学习用
python3 scripts/make_contact_sheets.py --library ./library/2026 --out ./sheets
python3 scripts/color_stats.py --library ./library/2026 --out color_stats.json
```

数据来自非官方资料站「终末地美术资源系统」<https://www.ignoredone.space/index.php/endfield_design/>：页面由静态 JSON 驱动（`/wp-content/plugins/ignoredone-oss-api/oss_data_cache.json`，取 key `endfielddesign`），图片走 CDN `cdn.ignoredone.cn/endfielddesign/<年>/<相册>/<文件>`，支持阿里云 OSS 缩放参数 `?x-oss-process=image/resize,w_640/format,webp/quality,q_75`。

图号规则：`<相册>-<文件名>`，如 `0101-009` = `library/2026/0101/009.png`。`references/image-index.md` 就是按这套图号编排的。

## 贡献

模板或规则改进欢迎 PR。请**不要**提交官方角色图、官方 Logo、拼版截图或图库副本——只提交原创的代码、文字、色值与自绘图形。

## 版权

- 本仓库的代码、文档、模板、色板与预览图：MIT，© 2026 4zyz4（见 [LICENSE](LICENSE)）。
- 《明日方舟：终末地》及其角色、标志、原始美术资源版权归 **Hypergryph（鹰角网络）** 所有。本项目是**非官方**的风格学习 / 同人创作参考，与鹰角无关联、未获授权。完整声明见 [NOTICE.md](NOTICE.md)。
- 请勿商用官方素材、勿二次分发图库、勿冒充官方发布。模板里的品牌标（`FIELD NOTES`、`STUDY / ARCHIVE` 等）与示例文案均为虚构占位。
