# Fenno Diff UED Lab

聚焦 **云沙箱 / 云 Agent 代码与 Diff 展示架构** 的单文件可交互原型（含 10 张真实竞品截图与完整淘汰推导）。

## 打开方式
直接双击 [index.html](./index.html) 或访问本地预览 `http://127.0.0.1:8791/`（保持 `assets/` 同级目录）。

## 包含 4 个递进章节（职责唯一、零重复）
1. **① 竞品实拍与场景归因** — 收录火山云沙箱、Fenno 5174 初版、OpenHands（Changes / Terminal）、Devin Review、Google Jules、GitHub Copilot Mission Control、GitHub PR 新版、DiffsHub、Diffs.com 共 10 张真实截图，每张卡片统一按 **「人家什么场景 → 所以怎么摆 → 对 Fenno 启示」** 三行归因。
2. **② 架构对比与淘汰推导** — 用同一份 `yyt-05/AL` PR 数据（可切 2 文件 / 6 文件）按淘汰顺序对比 4 种可交互界面，并在顶部紧贴 **「人家基于什么场景做 / 我们为什么不选（或选） / 现场试一下」** 三列诊断条：
   - **① ❌ 现状初版（5174 套娃）**：直观标出对话与右侧两份 Diff 重复、111 个文件与本次改动混装。
   - **② ❌ 路线 C · 火山 / Manus 式（嵌完整 VS Code）**：可一键切换还原火山默认露 `.fnm_shell/include/node/v8-initialization.h` 系统文件现场，直观感受审 2 个文件拉起整套 VS Code 的沉重感与无法点行号回传批注的断链。
   - **③ ⚖️ 路线 B · Copilot / Jules 式（极简备选）**：砍掉全仓文件树，展示审 PR 的清爽及无法在网页查阅未改被测函数（`scripts/ai_daily.py`）的边界。
   - **④ ✅ 路线 A · 平级 Tab 分离（PR #3059 落地）**：参考 Devin / OpenHands 平级拆 Tab + Codex App / GitHub PR Review 布局，右侧收敛落地为 `Diff | Explorer` 平级分离（`Shell / Browser` 留作远期扩展），左代码瀑布流 + 右可折叠树窄栏，互不污染。
3. **③ 一张表拍板** — 一屏横向对比 4 种路线的「底层业务场景、各自强项、为什么选/不选」与收敛决策结论。
4. **④ 最终决策定稿（PR #3059 实际落地 + 标注）** — 对齐 `codeagent#3054` / `#3056` 拍板结论与 `PR #3059` 真实落地实现：
   - **左轻右清（`Diff | Explorer` 平级分离）**：对话流仅在改码轮次下方定格轻量文件清单（后续追问轮不跟随下移）；右侧顶栏钉死 `Diff` 与 `Explorer`（本期不开放 `Shell / Browser`，点击交付产物复用右侧单一预览槽位）。
   - **左代码主区 + 右可折叠树窄栏**：参照 Codex App + GitHub PR Review 布局，主区展示双列行号 Diff 瀑布流（`Viewed` 自动折叠）或只读源码，最右侧窄栏展示改动清单 / 多仓可折叠目录树（`M / A` 徽标一键跳回 `Diff`，支持休眠态 0 唤醒读快照与按需 2 分钟短唤醒）。
   - **行内批注归入聊天草稿（`In chat draft`）**：点击代码行号在行下展开内联批注框，保存后展示 `In chat draft` 卡片（支持 `Edit / Delete`）并自动挂入左下聊天框 `diff notes` 待发条；顶栏附 `PR #3059` 3 张真机实拍截图一键对照，左右两侧配动态 SVG 折线箭头标注。
