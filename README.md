# 星隙塔罗 · Stellar Tarot

一个可以直接在浏览器里打开的塔罗占卜单页应用。78 张韦特牌、9 种牌阵、正逆位随机、逐张深度解读，全部写在一个 HTML 文件里，无需安装、无需联网接口、无后端。

**桌面版（macOS）与安卓版已发布**，安装包在 [Releases](https://github.com/JohnTsang848/stellar-tarot/releases/latest) 直接下载。

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-web-wide.jpg" width="820" alt="星隙塔罗 网页版"></p>
<p align="center"><sub>网页版 · 大屏（免费不限次）</sub></p>

- 仓库：<https://github.com/JohnTsang848/stellar-tarot>
- 在线体验（网页版，免费不限次）：<https://johntsang848.github.io/stellar-tarot/>
- 安装包下载：<https://github.com/JohnTsang848/stellar-tarot/releases/latest>

> 仅供娱乐与自我觉察，不替代医疗、法律、投资等专业意见。

## 三个版本，怎么选

| 版本 | 形态 | 牌面 | 免费额度 | 价格 |
| --- | --- | --- | --- | --- |
| **网页版** | 本仓库 `index.html` / GitHub Pages | 轻量矢量线描（内联 SVG） | **不限次数，全部功能开放** | 免费 |
| **桌面版** | macOS 应用（`.dmg`，双击安装） | 78 张 **AI 重绘美化牌面**（深蓝底 + 金线蚀刻插画） | **每台设备每天 2 次完整解读** | 解锁 ¥9.99，一次买断 |
| **安卓版** | Android 应用（`.apk`） | 同桌面版 | 同桌面版 | 同桌面版 |

网页版永远免费、不限次、不要授权码；桌面版与安卓版是同一套解读引擎的离线安装包，换成重绘牌面，并加上了「每天 2 次免费 + 解锁后无限次」的机制。当前版本：桌面版 / 安卓版均为 **1.1.7**。

## 网页版

打开即用，牌面是矢量线描，随机抽牌、逐层解读、占卜记录全套功能都在，不限次数、不需要授权码。浏览器地址栏可收藏，也能直接双击下载下来的 `index.html` 用。

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-web-phone.jpg" width="320" alt="网页版 手机"></p>
<p align="center"><sub>网页版 · 手机上（顶栏三个入口单行排布）</sub></p>

## 桌面版（macOS）

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-mac.jpg" width="760" alt="星隙塔罗 桌面版"></p>
<p align="center"><sub>桌面版 1.1.7 · 双击即开，完全离线</sub></p>

- **形式**：单文件页面 + 原生外壳（WKWebView），双击即开，完全离线，不联网、不上传任何数据。
- **牌面美化**：78 张牌全部换成 AI 重绘的「深蓝金线」蚀刻风插画，比网页版的线描更适合铺在大屏上看；逆位为整卡 180° 翻转。
- **导出原图**：单张在牌面详情页存 1167×2020 的 JPEG 原图（约 1 MB，存到「图片」并在访达里选中）；「塔罗牌组」页底部「导出所有卡牌」可把 78 张原图一键打成一个 zip（约 85 MB，默认存到「下载」）。
- **免费与解锁**：
  - 免费：**每台设备每天 2 次完整解读**，零点自动重置，按设备本地计数，不需要注册账号。
  - 次数用完后，牌面照常抽、单张牌义照常看，只有最后那段「综合解读」被锁住，并列出免费版 / 解锁版权益对照。
  - 解锁版：**无限次解读 + 导出 78 张牌面原图**（JPEG，1167×2020，单张约 1 MB；可单张存，也可整包导出）。
- **授权方式**：¥9.99 一次买断，应用内点「购买授权码」会显示联系方式；拿到 8 位授权码后输入即可解锁。**本地离线校验，不联网、永久有效**；一个授权码对应一台设备，换机请提前说明。
- **系统要求**：Apple 芯片 Mac（M1–M4），macOS 12 及以上；安装包为 arm64 单架构原生版，暂未提供 Intel 版。
- **窗口操作**：窗口任意位置都能正常拖动——按住顶栏最上方那一带（与红黄绿按钮同一条水平线的空白处）即可拖走窗口。
- **安装**：双击 `.dmg` → 把「星隙塔罗」拖进 Applications。首次打开若提示「无法验证开发者」，到「系统设置 → 隐私与安全性」点「仍要打开」，或右键应用 → 打开。

## 安卓版（Android）

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-android-home.jpg" width="300" alt="安卓版首页"><br><sub>安装后首页：选主题、选牌阵，页脚左版权右版本号</sub></p>

- **形式**：`.apk` 安装包，与桌面版同一份页面、同一套牌面与解锁规则。
- **额外能力**：解锁后除了在应用内查看原图，还能把单张原图（1167×2020）保存到相册（`Pictures/星隙塔罗`）；「塔罗牌组」页底部「导出所有卡牌」会把 78 张原图打包成一个 zip，存到 `下载/星隙塔罗/`。
- **安装**：允许「安装未知来源应用」后直接安装；覆盖安装不会清掉已解锁状态。
- **当前版本**：1.1.7（页脚与「关于」均显示版本号）

## 78 张美化牌面

78 张牌全部由 AI 重绘为「深蓝底 + 金线蚀刻」的塔罗插画，替换掉网页版的线描稿。抽牌时三张牌并排铺开，牌名与位置标在下方；也可以进「塔罗牌组」把 78 张全部铺开浏览，按花色与品阶筛选，点任意一张看它的画面与牌义。

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-android-reading.jpg" width="330" alt="抽牌结果：三张牌面并排"></p>
<p align="center"><sub>时间之流 · 过去 / 现在 / 未来，牌面为 AI 重绘版</sub></p>

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-android-atlas.jpg" width="300" alt="塔罗牌组：78 张铺开"><br><sub>塔罗牌组：78 张全铺开，可按大阿卡纳 / 权杖 / 圣杯 / 宝剑 / 星币筛选</sub></p>

## 免费用完了会怎样

每天 2 次用完后，再解读会弹出这个面板：牌面和单张牌义照常给，只有最后的「综合解读」和三件事建议锁住，顺带把免费版 / 解锁版权益和价格一并列清楚。额度在明天零点自动重置。

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-android-lock.jpg" width="300" alt="今日免费次数已用完的解锁面板"><br><sub>解锁面板：¥9.99 一次买断，含无限次解读与 78 张原图</sub></p>

## 下载与解锁

1. 打开 [Releases](https://github.com/JohnTsang848/stellar-tarot/releases/latest)，按平台下载：
   - macOS：`StellarTarot-1.1.7-macOS.dmg`（92 MB，Apple 芯片原生）
   - Android：`StellarTarot-1.1.7-Android.apk`（89 MB）
2. 安装后先免费用，每天 2 次完整解读。
3. 想无限次用、想拿到 78 张原图，就在应用内点「购买授权码」，或直接联系作者：

- 小红书：**@JohnTsang848**
- 微信：**@TsangBubu**（加好友请备注「塔罗」）

说明要哪个平台（macOS / Android），我会发你授权码；也可以先玩网页版，功能与安装包完全一致，只是牌面是矢量线描版。

## 功能

- **78 张韦特塔罗**：22 张大阿卡纳 + 56 张小阿卡纳，每张含正位/逆位牌义、关键词、图标与「具体做法」。
- **9 种牌阵**：每日一牌（1）、时间之流（3）、问题透视（3）、十字牌阵（5）、二选一（6）、六芒星（7）、关系牌阵（7）、马蹄牌阵（7）、凯尔特十字（10）。
- **五套解读主题**：综合运程 / 感情关系 / 事业工作 / 财富金钱 / 身心健康，同一张牌在不同主题下的说法不同。
- **六层解读结构**：牌义 → 画面意象 → 牌理（花色·数字·宫廷牌·大牌阶段）→ 位置含义 → 对你的问题 → 与其它牌的呼应 → 具体做法。
- **综合解读**：大牌与小数牌比例、领域重心、元素缺失、数字重复、逆位比例、前后半段走势、时间线、最重的一张牌，最后给「今天 / 这周 / 这个月」三段建议。
- **塔罗牌组**：78 张牌铺开成图谱，可筛选花色与品阶，点任意一张进单牌介绍页。
- **交互细节**：3D 翻牌、星空与流星背景、六芒星真实阵形、逆位整卡 180° 翻转、本地占卜记录（可回看历史解读、可清空）、一键复制文字解读。

## 更新记录

- **1.1.7**（2026-12）：桌面版改为 Apple 芯片 arm64 单架构原生包；新增「导出所有卡牌」，78 张原图一键打包成 zip（桌面版存「下载」、安卓存 `下载/星隙塔罗/`）；单张保存升级为 1167×2020 原图（约 1 MB），保存后自动在访达里定位；修复桌面版窗口无法拖动；顶栏重排为「标题行 + 两个按钮」整体落在红黄绿按钮下一行并与正文左右对齐，任意窗口尺寸自适应。
- **1.1.6**（2026-12）：页脚显示版本号与版权（左版权、右版本号，窄屏自动换行）；修复手机上顶栏被挤成两行的问题；「塔罗牌组」「单牌介绍」入口调整到「占卜记录」左侧，随时可看 78 张牌。
- **1.1.5**：桌面版窗口标题与页面标题重叠、右侧出现灰色滚动条带的问题一并修掉。
- **1.1.0**：加入 78 张牌组图谱、每天免费额度与解锁机制。

## 本地运行

双击 `index.html` 即可，或起一个本地静态服务：

```bash
python3 -m http.server 8000
```

浏览器打开 `http://localhost:8000/`。

## 技术说明

- 单文件自包含：CSS 在 `<style>`、JS 在 `<script>`，无构建工具、无框架、无打包。
- 纯原生 JavaScript，状态用普通对象 + 重渲染函数管理。
- 网页版牌面为内联 SVG；安装包版本的 78 张牌面为 webp 位图，内置在包里，离线可用。
- 外部依赖仅一处网络字体（`miaoda.feishu.cn` 的 Noto Serif/Sans SC），加载失败会自动回退到系统字体，页面仍可正常使用。
- 占卜记录存在浏览器 `localStorage`，key 为 `xingxi.tarot.history.v1`，不涉及任何服务端存储或用户数据上传。
- 安装包的授权码在程序内只存 `SHA-256(盐 + 归一化码)` 的哈希值，代码里没有任何明文码。

## 目录

```
index.html          # 全部代码与牌库（唯一产物，同时是 GitHub Pages 入口）
assets/cards/       # 78 张矢量牌面（网页版使用）
screenshots/        # README 截图
README.md
LICENSE
```

## 可以怎么改

| 想改什么 | 找哪里 |
| --- | --- |
| 牌库文案 | `const CARDS = [...]`（每张牌 `up` / `rev` / `kw` / `adv`） |
| 牌阵与位置含义 | `const SPREADS`（每个位置含 `t` 名称、`about` 这里看什么、`ask` 追问） |
| 主题解读模板 | `const TOPIC_LINES`、`CARD_ADV`、`CARD_IMG`、`NUM_MEANING`、`COURT_MEANING` |
| 综合解读逻辑 | `function buildSynth()` |
| 配色与排版 | 顶部 `:root` 里的 CSS 变量 |

---

## English

**Stellar Tarot** — a single-file tarot reading web app that runs straight from the browser.

<p align="center"><img src="https://johntsang848.github.io/stellar-tarot/screenshots/shot-mac.jpg" width="720" alt="Stellar Tarot desktop app"></p>

- **78 Rider–Waite cards** (22 Major + 56 Minor), each with upright / reversed meanings, keywords, an inline SVG glyph and a concrete "what to do" line.
- **9 spreads**: Daily (1), Three-Card Time Flow (3), Situation Insight (3), Cross (5), Two Options (6), Hexagram (7), Relationship (7), Horseshoe (7), Celtic Cross (10).
- **5 reading themes**: general, love, career, money, health — the same card reads differently per theme.
- **Layered interpretation**: meaning → imagery → card logic → what this position asks → what it means for your question → cross-card echoes → one concrete action, plus a synthesis section with "today / this week / this month" advice.
- **78-card atlas**: browse all cards in a grid, filter by suit and rank, tap one for its full profile.
- **Zero dependencies** for the web version: no framework, no build step, no backend, no tracking. Reading history lives in `localStorage` only.

**Desktop (macOS `.dmg`) and Android (`.apk`) builds are out now** — download from [Releases](https://github.com/JohnTsang848/stellar-tarot/releases/latest). Same engine, but with all 78 cards redrawn as dark-blue, gold-line etched illustrations, running fully offline:

- **Free**: 2 complete readings per device per day. When the quota runs out, cards and single-card meanings still work — only the final synthesis paragraph is locked.
- **Unlock (¥9.99, one-time)**: unlimited readings + export of the 78 full-resolution card illustrations.
- Unlock codes are 8 characters, verified offline, not tied to any account; one code per device.
- Contact the author on Xiaohongshu (**@JohnTsang848**) or WeChat (**@TsangBubu**) to get a code.

The web app runs by opening `index.html`, or `python3 -m http.server 8000`. Everything is static, so it deploys as-is to GitHub Pages.

> For entertainment and self-reflection only. Not a substitute for medical, legal or financial advice.

## License

MIT © 2026 [JohnTsang848](https://github.com/JohnTsang848)，见 [LICENSE](LICENSE)。
