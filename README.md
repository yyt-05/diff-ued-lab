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
   - **④ ✅ 路线 A · Devin / OpenHands 式（推荐胜出）**：右侧拆成 `Diff | Files | Shell | Browser` 平级 Tab，互不污染。
3. **③ 一张表拍板** — 一屏横向对比 4 种路线的「底层业务场景、各自强项、为什么选/不选」与待带教拍板的 2 个收敛问题。
4. **④ 最终决策定稿（带标注）** — 彻底去掉三选一重复，只展示**唯一胜出的路线 A 定稿可交互闭环**（支持点文件名定位、切只读 `Files` 看未改源码、点代码行号收集批注并一键塞回输入框），左右两侧配 Before → After 动态 SVG 折线箭头标注。
