# 合并上游实录与索引（构画 Moon 定制版）

> **产权**：本文件为 fork 本地文档（上游无此文件），存放于 `docs/fork/`。
> **用途**：本文＝**合并实录索引的唯一存放处**（卷首版本索引表全历史一览）。SDC 的逐版本裁决细节历史上沉淀于根 `AGENTS.md` 的 git 历史（`git log -p AGENTS.md` 按版本回查，`git show <合并提交>` 看上游能力摘要）——回查旧版本仍走该途径；**新合并的实录从这里开始写**（新版本节 + 索引加行）。当前契约见 [`fork-contracts.md`](./fork-contracts.md)；流程与判定法见 [`merge-playbook.md`](./merge-playbook.md)；门禁与当前状态见根 [`AGENTS.md`](../../AGENTS.md)。
> **旧编号解析**：历史材料中残留的 `AGENTS §N` 式旧编号按 [`fork-contracts.md`](./fork-contracts.md) 卷首对照表解析。

## 0. 合并索引总表（原 AGENTS.md §6.1，全历史一览）

| 上游版本 | 日期 | 合并提交 | 冲突与裁决要点 | 当期全量 |
| :--- | :--- | :--- | :--- | :--- |
| v3.7.12 | — | `7021114` | 本文件自 `memory.md` 更名 `AGENTS.md`；sourcePolicy/validL1Entries/确认式落盘等记忆语义更新 | — |
| v3.7.13 | — | `3145766` | 唯一 manifest 冲突；千千结召回语义变更 → 本地适配 4 例断言（上游自带 4 例红） | 148 |
| v3.7.14 | — | `31310a3` | 唯一 manifest 冲突；人物卡提名、移除构画自设 token 上限、面内空摘要回退最近 6 楼；资产域零字节变化 | 152 |
| v3.7.15 | — | `652fb95` | 唯一 manifest 冲突；剧情创作偏好/panel-failure/deadline/诊断链；save-transaction 引作者机器路径 → vendor fast-json-patch（产权 12→14） | 201 |
| v3.7.16 | — | `ed85bdc` | 唯一 manifest 冲突；TT metadata-only saver、Ticket 编号分类；上游仍缺 fast-json-patch，本地适配存活 | 208 |
| v3.8.0 | 10-05 | `29bc7e7` | 5 冲突；`_callApi` 并集规则沉淀；上游 Windows 红测试适配；回收 fast-json-patch shim（产权 14→13）；`spAdditionalParams` 新增修复 MK 跨仓红 | 203 |
| v3.8.2 | 10-06 | `c001d45` | 唯一 manifest 冲突，48 文件自动合并；narrativePace / 事件制门票 / daily-menu | 227 |
| v3.8.3 | 10-07 | `1739c19` | 唯一 manifest 冲突；上游改大纲合同文案未同步自带 2 红测试（纯上游树复现），断言随上游新文案适配、语义不变 | 245 |
| v3.8.5 | 10-11 | `4a7e09a` | gzip codec + Quick Reply 接入；保留四模式清洗器、通用包裹规则、标签设置校验及 jobSignal finally 清理；保留 Windows loader 适配 | 258/259（1 宿主测试跳过） |
| v3.9.0 | 10-15 | `dc05fe9` | 7 文件冲突：index.js 保本地文案；memory.js 保本地+补 normalizeTagRules import；narrative 两测试**取上游**（本地旧版 import 已删除函数）；context.test 取上游+本地 2 例；删 2 例上游过时用例（纯上游同红） | 306/308（1 EPERM 伪红）/1 skip |
| v3.9.4 | 10-20 | `b3da109` | 6 文件冲突/10 块：settings keepTags 取 M0；tag-names 取本地泛化（上游正则无外部引用）；memory.js 整体取本地；index.js 文案+DRAFT 举例；test/tag-sanitizer 9 例按 moon 合同适配；2 处自动合并静默保留过时适配（判据见 merge-playbook §6） | 353/355（1 EPERM）/1 skip |
| v3.9.5+v3.9.6 | 10-24 | `8222038` | 6 文件冲突/16 块：共享包裹符容器采纳；tag-names/memory.js/index.js 保本地并嫁接上游管线；test/tag-sanitizer 6 段按 moon 合同适配。上游原生红 1 例：narrative-preferences「semantic-route applies…」纯上游同败，保留不修 | 409/411（1 上游原生）/1 skip |
| v3.10.0+v3.10.1 | 10-25 | `fa0572f` | 3 冲突：manifest→`3.10.1moon`+js→`gouhua-app.js`；settings.js 三处并集；index.js 采上游 HTML、本仓三参 bindTagField 保留；rolldown 构建整套采纳。代修 2 处。上游原生红 3 例（纯上游同红） | 451/455（3 上游原生）/1 skip |
| v3.10.2 | 10-27 | `3449f33` | 4 冲突：bundle 重建（49 hunk）、manifest→`3.10.2moon`、store-local-applied 保 `fileURLToPath` 并删上游已移除夹具、AGENTS 采上游 3 条新契约并删 `read-local-diagnostics` 条款。存储迁移无本地产权交集，纯上游直通。上游原生红 3 例同集合（dish-CAS 用例已更名） | 458/454（3 上游原生）/1 skip |
| v4.0.0+v4.0.1 | 10-31 | `b607e24` | 7 冲突：qianqianjie/context/index-chat-boundary 三测试整取上游（本地适配被上游吸收，差异清单 18→16）；index.js 上游 sp-prompt-body 结构 + 本地三句文案；tag-sanitizer 测试上游终止标记/掩码桩 + 保本仓 stripTags 直连导入；manifest→`4.0.1moon`；bundle 重建。classifySpaceIntent 被掏空 → 本地 2 例意图断言退役；dish-CAS 代修 `pathToFileURL`；旧 3 红 → 剩 1 上游原生（刻度刷新，单跑绿） | 502/500（1 上游原生）/1 skip |
| v4.0.2 | 10-31 | `11b4358` | 2 冲突（预判全中）：manifest→`4.0.2moon`、bundle 重建；index.js 账本自动化区自动合并（上游重摇防重复计数，无本地产权交集）；新测试 20 例整取上游；旧基线红不变（单跑仍 2/2 绿） | 522/520（1 上游原生）/1 skip |
| v4.1.0+v4.1.1 | 11-01 | `dce0dfa` | 2 冲突（预判全中）：manifest→`4.1.1moon`、bundle 重建；QQJ 取材改按当前问题读已存剧情（整取上游）、story-clock 统一时间戳解析直通——均无本地产权交集，moon 三句与三参 bindTagField 核对在位 | 536/534（1 上游原生）/1 skip |
| v4.1.2+v4.1.3 | 11-03 | `8c56433` | 2 冲突（预判全中）：manifest→`4.1.3moon`、bundle 重建（34 hunk）；action-menu 新模块直通 | 542/540（1 上游原生）/1 skip |
| v4.1.4 | 11-07 | `3fec748` | 2 冲突（预判全中）：manifest→`4.1.4moon`、bundle 重建；user-name-mask 局部刷新直通 | 545/543（1 上游原生）/1 skip |
| v4.1.5 | 11-08 | `9864eac` | 2 冲突（预判全中）：manifest→`4.1.5moon`、bundle 重建；GPT 推理模型参数兼容直通 | 597/595（1 上游原生）/1 skip |
| v4.1.6+v4.1.7 | 11-09 | `30ff186` | 2 冲突（预判全中）：manifest→`4.1.7moon`、bundle 重建；RESPONSE_STYLE_GUIDE 表达规则直通、视口面板布局（新 ui/panel-window.js）与故事日期精修均无本地产权交集 | 617/615（1 上游原生）/1 skip |
| v4.1.8~v4.2.0 | 11-13 | `a04995d` | 2 冲突：manifest、bundle；移动几何/记忆上下文直通，定制资产保留 | 642/640+1上游红+1skip |
| v4.2.1~v4.2.3 | 11-17 | `48ed1e7` | 3 冲突：fork AGENTS 骨架、manifest `4.2.3moon`、bundle 重建；Shadow DOM/窗口诊断直通，jobSignal 保留 | 721/717+1时序红+2 EPERM+1skip |
| v4.2.4~v4.2.6 | 11-21 | `f788a3a` | 2 冲突（预判全中）：manifest `4.2.6moon`、bundle 重建；坐标便签收藏/世界书标题目录/防剧透铺垫直通，moon 资产逐点核验在位 | 735/733+1时序红+1skip |
| v4.2.7~v4.2.8 | 11-22 | `31320e6` | 2 冲突（预判全中）：manifest `4.2.8moon`、bundle 重建；线潜伏注入补回/功能开关管手动+自动直通，moon 资产逐点核验在位 | 729/727+1时序红+1skip |
| v4.2.9 | 11-24 | `48657ac` | 2 冲突（预判全中）：manifest `4.2.9moon`、bundle 重建；桌面拖选松手不误关弹窗直通，moon 资产逐点核验在位 | 730/728+1时序红+1skip |
| v4.2.10 | 11-29 | `a83cf29` | 2 冲突（预判全中）：manifest `4.2.10moon`、bundle 重建；间按需查千千结/追问出处直通（走 MK 公开桥），moon 资产逐点核验在位 | 737/735+1时序红+1skip |
| v4.2.11+v4.2.12 | 12-04 | `57b6df7` | 2 冲突（预判全中）：manifest `4.2.12moon`+新增 hooks 键、bundle 重建；间取资料/线推进/TT 2.4-2.5 适配直通，§6 index.js MATCH | 760/758+1时序红+1skip |
| v4.2.12 tip（未发版） | 12-14 | `fd08cf6` | 2 冲突（预判全中）：manifest `4.2.12moon`+键 `20261214.cc271aeffd819cf2`、bundle 重建；轴只读历法/五位数年份/365 天直通，§6 index.js MATCH | 784/783+1skip |

---

## 维护约定

- 新合并详情写本文件新版本节（§0 之后按版本追加）+ 卷首索引表加一行（≤120 字符）；逐版本裁决细节历史仍可 `git log -p AGENTS.md` 回查。
- 契约改动写 [`fork-contracts.md`](./fork-contracts.md) 对应条目；上游 AGENTS.md 新内容更新 [`upstream-agent-contract.md`](./upstream-agent-contract.md)；根 `AGENTS.md` 状态块只原地更新当前值，**禁止追加历史叙述**。

## v4.2.1~v4.2.3（2026-11-17，合并提交 `48ed1e7`）

上游 `3d1406b` 汇总 v4.2.1 至 v4.2.3。三处冲突按既有规则处理：根 `AGENTS.md` 保留 moon 治理骨架并补 BUILD/Shadow DOM 导航；manifest 版本改为 `4.2.3moon`，JS 使用本地源码重建后的真实哈希；`gouhua-app.js` 不手解压缩冲突，直接由 Rolldown 1.2.6 重建。

上游改动主要覆盖楼内内容、魔杖与收藏入口的 Shadow DOM 隔离，iPhone Safari/Fx 文本编辑几何修正，窗口诊断工具，以及轴、点、间、坐标和便携聊天数据的增量修复。旧调试会话与交接文档按上游清理，新的 `docs/shadow-dom.md` 成为状态入口。

`memory.js` 上游未触碰，本地 `_jobSignalDisposes` WeakMap、`runL0`/`runL1` 提升 signal 与 `finally disposeJobSignal` 闭环完整保留，并已进入重建 bundle。清洗器金样与千千结逐字节同 SHA。全量 721 项：717 通过；`ledger/ui-refresh` 首轮时序失败但单跑 2/2 通过；`menu-image-store` 与 `store-local-applied` 的测试内部显式 spawn 被沙箱 `EPERM` 拒绝；另 1 项宿主依赖 skip。bundle SHA-256 `ca4a7c2eeb63224af30966e4c45f3a3dbceffc551bcffb41ea9cf21c9ac7e556`，CSS SHA 与上游一致。

## v4.2.4~v4.2.6（2026-11-21，合并提交 `f788a3a`）

上游 `92a5e1f` 汇总 v4.2.4 至 v4.2.6：点/线/面生成按玩家知情范围铺垫未揭晓秘密（防剧透）；间聊天气泡一键收藏到坐标（按酒馆聊天归档、自动「间」标签、300 字内全文直显）；明确查问世界书时同轮取材带回可读条目标题；记忆源未就绪或读取失败时间用本轮问题+角色设定+已有对话继续聊天（主楼刚开场也可聊）。

冲突恰为预判两处：manifest（版本 `4.2.6moon`、描述采上游「坐标(楼层与便签收藏)」、css 键随上游 style.css 采纳 `20261120.2cc52f733fa30274`、js 键以重建 bundle 真实哈希回填 `20261121.509066b338e24747`）与 `gouhua-app.js`（Rolldown 1.2.6 重建，1,304,549 B）。`index.js` 3-way 自动合并：与上游增量逐 hunk 逐字节比对一致（仅行号偏移 +3），moon 三句文案区、三参 `bindTagField`（8766/8785/8786）、夜间模式判定逐点核验在位。其余 13 个产权文件（AGENTS/memory.js/清洗器/settings/测试适配等）与合并前逐字节零变化。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

全量 735 项：733 通过、1 skip；唯一红为已知时序红 `ledger/ui-refresh`（单跑 2/2 绿，归因见 merge-playbook §4）。清洗器金样与千千结 SHA-256 逐字节一致（`a61361cb…`）。

## v4.2.7~v4.2.8（2026-11-22，合并提交 `31320e6`）

上游 `9b15a4e` 汇总 v4.2.7 至 v4.2.8：4.2.7 修复酒馆重建聊天后「线」潜伏注入丢失（主楼生成前按开关补回当前聊天活跃线）；4.2.8「线/冷知识/刻度」功能开关同时管手动与自动生成（关着时点击生成、推进、标注或更新提示先开启对应功能），关闭「刻度」立即撤下潜伏注入，间隔设 0＝只手动执行对应任务。业务改动全部落在 `business/ledger|lines|space` 与 `index.js` 设置面板文案，`runtime/settings.js` 仅注释改写（开关语义描述）。

冲突恰为预判两处：manifest（版本 `4.2.8moon`、js 键以重建 bundle 真实哈希回填 `20261122.a9c5c8b16d046dd1`、css 键与描述不变）与 `gouhua-app.js`（Rolldown 1.2.6 重建，1,306.24 kB）。`index.js` 3-way 自动合并：与上游增量逐行比对，差异恰为本仓两处本地资产（标签清洗面板 moon 文案、三参 `bindTagField` 两栏同名冲突拒绝落存），其余逐字节一致；`runtime/settings.js` 本仓 M0 挂接四处（getWrapperSettings 初始化后置等）逐点在位。清洗器金样与千千结 SHA-256 逐字节一致（`a61361cb…`）。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

全量 729 项：727 通过、1 skip；唯一红为已知时序红 `ledger/ui-refresh`（单跑 2/2 绿，归因见 merge-playbook §4；上游本次给该文件 settings 桩补 `ledgerCaptureEnabled: true`，时序红形态不变）。测试总数 735→729 系上游重组刻度/线测试所致（lines ±168、ledger-automation-reroll ±97、stable-floor +58、dashed-failure +46）。

## v4.2.9（2026-11-24，合并提交 `48657ac`）

上游 `a8249fc` 单发布：修复桌面端在 API 编辑窗中拖选文字、移到弹窗外松手时误关窗口——选区与未保存内容保留，单击遮罩仍可关闭。改动仅 `modal.js`：遮罩点击关闭改由 `ui/panel-window.js` 既有的 `bindOutsideClose`（pointerdown/up/click 路径判定，base 已存在）接管；配套两个上游测试文件改用 `EventTarget` 假 DOM 并新增拖选/遮罩分例。

冲突恰为预判两处：manifest（版本 `4.2.9moon`、js 键以重建 bundle 真实哈希回填 `20261124.994f7d2ea327cc8b`、css 键与描述不变）与 `gouhua-app.js`（Rolldown 1.2.6 重建，1,306.28 kB）。`modal.js` 与两个上游测试文件 3-way 合并结果与上游逐字节相同（本仓未改这些文件）；20 个产权文件清单核对无增删，其余 18 个（AGENTS/memory.js/清洗器/settings/测试适配等）与合并前逐字节零变化，moon 文案与三参 `bindTagField` 经重建 bundle 实检在位（`本栏改动会同步到构画`、`sp-mem-keeptags`）。清洗器金样与千千结 SHA-256 逐字节一致（`a61361cb…`）。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

全量 730 项（+1 上游新例）：728 通过、1 skip；唯一红为已知时序红 `ledger/ui-refresh`（单跑 2/2 绿，归因见 merge-playbook §4，形态与上轮相同）。

## v4.2.10（2026-11-29，合并提交 `a83cf29`）

上游 `8d9f38a` 单发布（`971065d` 为文档微调）：在「间」按需查千千结——新模块 `business/space/qianqianjie.js` 按问法触发千结/千事/千人查询，平时闲聊不再读全局记忆源（即使全局选了其他记忆源也可点名查询）；查到记录经 `qqjEvidence`/`qqjEvidenceRef` 随 assistant 楼持久化出处（区分事情在哪楼提出、哪楼解决，关窗重开可续问）；涉及人物头像时随消息送模型图，诊断只记「头像图像未写入诊断」占位（`api/client.js` 新增 `redactDiagnosticImages`）；便携聊天导出剥离两类证据字段（`coordinateNote` 旧剥离保留）。查询走千千结公开桥 `readContext`（兄弟仓 MK v1.3.5 未改公开桥与 `docs/public-api.md`，跨仓兼容）。上游自带新测试：`business/space/qianqianjie.test.js` 6 例 + `api/client.test.js` 1 例，`context.test.js`/`memory-source-production.test.mjs` 随新行为改写。

冲突恰为预判两处：manifest（版本 `4.2.10moon`、js 键以重建 bundle 真实哈希回填 `20261129.a425d2e87fa9e3a8`、css 键与描述不变；`package.json` 随上游 4.2.10）与 `gouhua-app.js`（Rolldown 1.2.6 重建，1,331.34 kB）。`index.js` 3-way 自动合并：§6 行集合 md5 与合并前本地 delta 全等（上游仅 MODULE_INTROS 新增一行「帮我查千事」说明），moon 三句文案、三参 `bindTagField`（8775）、清洗设置区逐点在位，重建 bundle 实检 `本栏改动会同步到构画`、`sp-mem-keeptags` 命中。合并提交改动恰为上游 19 个变更文件，17 个未涉产权文件与合并前逐字节零变化。清洗器金样与千千结 SHA-256 逐字节一致（`a61361cb…`）。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

全量 737 项（+7 上游新例）：735 通过、1 skip；唯一红为已知时序红 `ledger/ui-refresh`（单跑 2/2 绿，归因见 merge-playbook §4，形态与上轮相同）。

## v4.2.11+v4.2.12（2026-12-04，合并提交 `57b6df7`）

上游 `0b664b2` 汇总两个发布（40 文件、+1853/−383）。v4.2.11：「间」按问题读取相关创作资料并区分已发生剧情与讨论中的设想，追问世界设定时重读世界书正文；「间」直接点名「千千结」也能查档，省略主题沿用当前窗口话题；适配 TauriTavern 2.4/2.5（主楼流式保留楼内卡、虚拟列表回滚恢复卡/展开/收藏；重复通知保页面弹窗、同聊天重载读新记录保草稿、插件内生成失败进请求错误处理）；「线」手动/自动推进参考近期玩家行动与 AI 正文判断进展/暂搁/收束/淡出，「结案/已结案」归收束、终态可空「下一步」。v4.2.12：修复「间」日常说法生成的面草稿误报较早方案，空大纲可应用，应用前核对正式面版本。落点：`business/space/*`（context、ui、qianqianjie、feature、schema、prompts、material-references、render）、`business/lines/*`（history 增玩家楼层、schema 终态别名）、`business/inline|coordinate|axis`、`index.js`（+228，新增 `registerChatSurface`）、manifest 新增 `"hooks": {"chatSurface": "registerChatSurface"}`。

冲突恰为预判两处：manifest（版本 `4.2.12moon`、js 键以重建 bundle 真实哈希回填 `20261204.77d7b9aab9c25305`、css 键与描述不变；上游新增 `hooks` 键在冲突块外自动并入并保留；`package.json` 随上游 4.2.12）与 `gouhua-app.js`（Rolldown 1.2.6 重建，1,352,490 B）。`index.js` 3-way 自动合并：§6 行集合 md5 与合并前本地 delta 全等（`d38e2e13…`）；合并树实检 moon 三句文案、三参 `bindTagField`、两栏同名拒绝落存与上游 `registerChatSurface` 同帧共存，0 冲突标记。本仓 20 个产权文件清单核对无增删，其余 17 个（AGENTS/memory.js/清洗器/settings/测试适配等）与合并前逐字节零变化；清洗器金样与千千结 SHA-256 逐字节一致（`a61361cb…`）。上游新增/改写测试无 `<content>/<location>` 或 `removeTags` 依赖 → 无 §2.1 适配。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

全量 760 项（+23 上游新例）：758 通过、1 skip；唯一红为已知时序红 `ledger/ui-refresh`（单跑 2/2 绿，归因见 merge-playbook §4，形态与上轮相同）。

## v4.2.12 tip（未发版，2026-12-14，合并提交 `fd08cf6`）

上游 `0b664b2`（v4.2.12 tag）之后到 `115fc18` 的 6 提交（3 合并；36 文件、+767/−413），**未发新版本号**（`manifest.version` 仍 `4.2.12`，上游 tip 缓存键已到 `20261213.f6832b51…`）。能力：**「轴」只读历法接口**（PR #23）——`business/axis` 提供当前历法与聊天日期只读读取（MK 同轮「跟随构画历法」对接）；**五位数年份**（PR #22）——`business/calendar/date.js`/`utils/cn-date.js`/`ledger`/`point/parse` 统一 `\d{4,5}` 年，编辑默认历法后仍保留自定义年份；**内置历法固定 365 天**（`115fc18`，未设置/独立十二月/跟随模式二月 28 天）；`business/axis/phone.js` 自定义月表/年表对齐。

两处物理冲突（预判全中）：manifest（版本保 **`4.2.12moon`**、js 键以重建 bundle 真实哈希回填 **`20261214.cc271aeffd819cf2`**、css 键/描述/hooks 不变；`package.json` 版本随上游仍 4.2.12）与 `gouhua-app.js`（Rolldown 1.2.6 重建，1,350,523 B）。`index.js` 3-way 自动合并：§6 行集合 md5 与合并前本地 delta 全等（`b14ecd6f…`）；上游独有改动文件与上游逐字节一致；本仓 moon 资产（`memory.js`、`runtime/tag-sanitizer.js`、`runtime/settings.js`、`utils/tag-names.js`、金样、测试适配、AGENTS/docs）合并后零变化；清洗器金样与 MK SHA-256 逐字节一致（`a61361cb…`）。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

**本轮无 §2.1 适配**（上游新增/改写测试无 `<location>/<content>/<story>` 或 `removeTags` 依赖）。

**测试基线与归因（新形态）**：逐文件执行 **784 项 / 783 通过 / 0 失败 / 1 skip 全绿**。而 `--test-isolation=none` 合并跑为 775/759/15 红——**纯上游树同命令复现同一失败集**（742 项/724 通过/18 红，含 2 个环境例），根因是上游新测试在顶层/用例内调用 `bindStoryClock` 写模块级全局 deps（`business/axis/axis-calendar.test.js:159`、`business/ledger/stable-floor.test.js:29`），无隔离时多个测试文件互染时间解析全局态（单跑 `story-clock.test.js` 20/20 绿）；非本仓回归。`AGENTS.md` 全量基线改为以逐文件结果为准（命令注释同步）。
