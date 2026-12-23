# 星隙塔罗 · Stellar Tarot

一个可以直接在浏览器里打开的塔罗占卜单页应用。78 张韦特牌、9 种牌阵、正逆位随机、逐张深度解读，全部写在一个 HTML 文件里，无需安装、无需联网接口、无后端。

![首页](screenshots/desktop.png)

> 仅供娱乐与自我觉察，不替代医疗、法律、投资等专业意见。

## 功能

- **78 张韦特塔罗**：22 张大阿卡纳 + 56 张小阿卡纳，每张含正位/逆位牌义、关键词、图标与「具体做法」。
- **9 种牌阵**：每日一牌（1）、时间之流（3）、问题透视（3）、十字牌阵（5）、二选一（6）、六芒星（7）、关系牌阵（7）、马蹄牌阵（7）、凯尔特十字（10）。
- **五套解读主题**：综合运程 / 感情关系 / 事业工作 / 财富金钱 / 身心健康，同一张牌在不同主题下的说法不同。
- **六层解读结构**：牌义 → 画面意象 → 牌理（花色·数字·宫廷牌·大牌阶段）→ 位置含义 → 对你的问题 → 与其它牌的呼应 → 具体做法。
- **综合解读**：大牌与小数牌比例、领域重心、元素缺失、数字重复、逆位比例、前后半段走势、时间线、最重的一张牌，最后给「今天 / 这周 / 这个月」三段建议。
- **交互细节**：3D 翻牌、星空与流星背景、六芒星真实阵形、逆位整卡 180° 翻转、本地占卜记录（localStorage，可回看历史解读）、一键复制文字解读。

## 本地运行

双击 `index.html` 即可，或起一个本地静态服务：

```bash
python3 -m http.server 8000
```

浏览器打开 `http://localhost:8000/`。

## 技术说明

- 单文件自包含：CSS 在 `<style>`、JS 在 `<script>`，无构建工具、无框架、无打包。
- 纯原生 JavaScript，状态用普通对象 + 重渲染函数管理。
- 无图片资源，全部视觉由 CSS 绘制 + 内联 SVG symbol 图标构成。
- 外部依赖仅一处网络字体（`miaoda.feishu.cn` 的 Noto Serif/Sans SC），加载失败会自动回退到系统字体，页面仍可正常使用。
- 占卜记录存在浏览器 `localStorage`，key 为 `xingxi.tarot.history.v1`，不涉及任何服务端存储或用户数据上传。

## 目录

```
index.html          # 全部代码与牌库（唯一产物，同时是 GitHub Pages 入口）
screenshots/        # 首页截图，仅 README 使用
README.md
LICENSE
.gitignore
```

> 想保留中文文件名也可以：把 `index.html` 改回 `星隙塔罗.html`，Pages 的根路径会 404，需要访问 `/星隙塔罗.html`（浏览器会转成 URL 编码）。

## 可以怎么改

| 想改什么 | 找哪里 |
| --- | --- |
| 牌库文案 | `const CARDS = [...]`（每张牌 `up` / `rev` / `kw` / `adv`） |
| 牌阵与位置含义 | `const SPREADS`（每个位置含 `t` 名称、`about` 这里看什么、`ask` 追问） |
| 主题解读模板 | `const TOPIC_LINES`、`CARD_ADV`、`CARD_IMG`、`NUM_MEANING`、`COURT_MEANING` |
| 综合解读逻辑 | `function buildSynth()` |
| 配色与排版 | 顶部 `:root` 里的 CSS 变量 |

## License

MIT，见 [LICENSE](LICENSE)。

## 手机端

<img src="screenshots/mobile.png" width="300" alt="手机端首页">
