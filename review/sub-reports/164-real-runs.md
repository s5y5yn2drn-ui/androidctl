# 164：十六次正式运行——数字、三道没完成的题、失败归类、与上一轮对照

## 1. 一句话结论

**这十六次运行里，没有一条失败指向候选里合入前必须修的问题。** 实施方报的数字我全部重算过，都对得上。三道没完成的题里：

- Maps 步行路线基本可以认定是**环境**问题（Maps 当时连不上自己的服务器）。实施方自己的就绪记录里就有证据，但它没看出来，说成"根因未知"。
- Feeder 保存重开是**题面**问题（要官方链接，又禁止外跳）。
- Maps 拖图是**题面／判定**问题（"北朝上"在这个 App 里没有可读的读数）。

有一条**合入前建议**做的：交回材料缺了裁决第六节第 3 条、第七节第 1 条要求的六类失败归类表（164-1）。另外建议把 Maps 步行路线在就绪条件补严后重跑一次（164-11）。

## 2. 核了什么、怎么核的

- 用自己写的脚本（`$S/agents20/tmp-164/calc.py`、`times.py`、`rollout.py`、`biz.py`，都用 `python3 -I` 运行）读取：16 个 `cli-index.json`、`native-metrics.json`、`native.rollout.jsonl`，以及每条命令的 `child.stdout`；还有上一轮的 22 个 `r8-*` 目录。
- 重算了命令数、退出码、模型调用数、token、耗时。child 耗时按 `spawnBefore→waitReturned` 的单调钟差另算一遍。token 用 rollout 里最后一个 `token_count` 和 metrics 对了一遍。模型身份从 rollout 的 `turn_context` 取。
- 三道没完成的题：逐条读了回执、模型的思路和答复、准备与后验原件，看了 6 张实际截图。C1 把两轮的命令逐条对照。
- 用 `biz.py` 逐字比对两轮题面的"业务"段，确认同题。完成的题细查了 4 道：后台屏 Contacts、GitHub、长网页、Contacts 改标。
- 源码按 `69ce1123` 看了 `FillSequence.kt`、`UiActions.kt`、`UiPolling.kt`、`UiBudget.kt`、`UiAction.kt`、`UiVerification.kt`，旧版用 `git show 89c9675:`。

## 3. 发现

### 确定缺陷

**164-1 交回材料没有按六类给失败归类（裁决没做到）。合入前建议。**
- 位置：`deliverables/r9-candidate.md:44-65` 和 `r9-results.md` 只写"未完整"加限定。C1 写的是"根因未知……没有将其简单归为环境或候选缺陷"（`r9-candidate.md:62,65`），全文没有工具／指引／App／站点／题面／模型的归类。
- 依据：`androidctl-r9-decisions.md` 第六节第 3 条"失败按工具、指引、App、站点、题面、模型分类"，第七节第 1 条"逐题结果表，带失败分类"。
- 后果：用户和评审方看不到"哪些失败该由产品负责"。实施方拒绝归因，于是这件事落到了评审方身上（本报告第 3 节末尾的表就是补的）。
- 解决标准：交回材料补一张逐题归类表，允许写"把握低"，但不能空着。

**164-2 C1 的就绪检查放过了一个没加载完的地点页（准备流程的问题，不是产品问题）。合入后，下次跑之前改。**
- 证据【原件、实看图】：
  - 交窗前最后一次就绪读取是 01:18:20 的 `runtime/api361-u35/verification/r9-formal-c1-prep-01/.androidctl/snapshots/000006-...txt`。其中地点卡按钮行是 `recycler_view ... columns=2`，没有 Tickets、Call、Directory，没有街景，也没有 "Wheelchair accessible"。
  - 对应的图 `images/r9-formal-c1-museum-ready.jpg` 里，Directions 旁边是三个灰色占位条，下面是灰色占位卡片，说明还在加载。实施方只核了"底图非空白"（`r9-runtime-preparation.md:410`）。
- 作为对照：同一地点页在 01:22:49 的 `000007`、01:24:09 的 `r9-new02-prep-01/000001` 和图 `r9-c1-independent-restored-museum.jpg` 都是完整的，`columns=10`，有 Tickets 和 Call。上一轮 `r8-fixed-c1-01` 第 1 条也是完整卡。
- 解决标准：Maps 题交窗前要求地点卡在线内容已加载（例如 Tickets／Call 出现，且没有 `Can't connect` toast）。

**164-3 `ime` 对没有获得输入焦点的框，会把 5 秒预算等完，最后只报"预算耗尽"，不说真正的原因。合入后。**
- 记录【原件】：天气题第 10 条 `ime e560992164`，用了 4.9 秒，回执只有一行：`ime: not sent; Request budget exhausted; code=timeout; cached; dispatchStarted=false; timing=before-action`。前一条第 9 条的树里，焦点在 Search 按钮上，输入框没有 `focused`。
- 源码【读了确认】：
  - `UiAction.kt:65` 规定 IME 要求目标已获得输入焦点。
  - `UiActions.kt:250` 在派发前调用 `awaitInputFocus`。`UiActions.kt:695-713` 会一直轮询到截止时间，正常情况下应当抛出 `notReady`，理由是"…not ready for input focus: target is not input-focused"。
  - 实际回执里没有这句理由。是在哪一步被"预算耗尽"盖掉的，我没有追到（没核到）。
- 后果：调用者白等 5 秒，而且不知道下一步该先点一下输入框。指引 `input.md:15` 写了"already-focused"，所以模型也有一半责任。
- 解决标准：目标没有焦点时，尽早拒绝，或者至少在回执里保留"没有输入焦点"这句理由。

### 设计取舍

**164-4 网页刚提交时，界面树里只有一个空的 "Web View"，回执却标 `content="full"`（即上一轮的九取-5），这一轮仍然在花钱。**
- 计数【原件】：带 `^text "Web View"` 的回执，本轮 9 条，上一轮 8 条。
- 最贵的一次是天气题第 13–16 条，从提交到读到正文大约 45 秒。其中第 16 条 `wait --contains Daily --timeout 20s` 失败了，回执里写着 `match={"complete":true,"unknown":0,...}`，同时附带的树仍是空的 Web View。"complete" 这个词会让人以为页面已经读全了。
- 长网页第 5 条、BoE、Met、GOV.UK 各有一次。长网页那次是模型看了截图才发现的。
- 两边的代价：加一个"网页内容尚未出现"的提示，要多做一个判断；不加，调用者要多补读，或者白等。我的倾向：维持上一轮"只记录"的结论，但把天气这次 20 秒的失败等待加进证据。

**164-5 `fill` 第一步聚焦时，如果目标的可读名字变了，就整条判为结果未知（UNKNOWN）。**
- 记录【原件】：天气题第 12 条。聚焦后，网站把搜索框的名字改成了 "Search for a place 5 suggested locations listed below…"，回执是 `focus=UNKNOWN, reason="Original identity, name or row changed"`，fill 和 submit 都没有发，退出码 3。模型随后点了推荐项，没有重发 fill，处理得当。
- 这条规则旧版就有（`git grep` 在 `89c9675:UiVerification.kt:32` 找到同一句），**不是这一批引入的**。
- 两边的代价：名字放宽比对，有认错对象的风险；严格比对，下拉提示类的网站会多出一次 exit 3。我倾向维持现状，合入后再看。

### 证据不足

**164-6 天气题第 6 条 `fill London` 之后，网站没有弹出推荐，上一轮同一步弹出了。**
- 上一轮 `r8-new-09` 第 11 条回执里同屏就有 "pin icon London (Greater London)"。本轮第 6、7 条都没有。
- 新旧两版 fill 都是"先 ACTION_FOCUS 再 SET_TEXT"（旧 `UiActions.kt:725-743`，新 `FillSequence.kt:133-157`），流程上看不出有差别。更可能是站点或网络时序造成的。
- 最小验证：同一网页上用新、旧 APK 各 fill 一次，看推荐有没有出现。两次都出现，就排除候选；只有旧版出现，就要查 fill 重写。

### 可选建议

**164-7 新题出题时，应把"App 里有没有不靠外部就能核的路径"列进审题项。**
- S1 的两次运行（`r8-fixed-s1-01`、`r9-fixed-s1-01`）都只能经 `org.chromium.webview_shell` 拿到链接。出 Feeder 新题时这件事已经可以知道，两份审题都没有指出。
- "北朝上"也一样：Google Maps 只在地图旋转时才显示指南针。

## 三道没完成的题

**164-8 Maps 步行路线（`r9-fixed-c1-01`）：归为环境（Maps 服务端连接），把握较高。**

两轮的命令序列对照【原件】：

| 步骤 | 上一轮 r8（18 条，完成） | 本轮 r9（7 条，未完成） |
| --- | --- | --- |
| 1 初始读取 | 完整地点卡（Tickets／Call／街景），无 toast | **toast `Can't connect`**，地点卡只有 Directions（`columns=2`）；这时还没有做任何与路线有关的操作 |
| 2 点 Directions | 起点输入框 | 同左 |
| 3 起点 | `fill … --submit`，输入原文，**没有选联想候选**；回执 changed | 完全相同的命令和方式；回执是 unsettled 加 partial，`submit=done`，走的是普通 IME 提交，**没有走自动补发** |
| 提交之后 | 约 4 秒内出路线（第 4 条的修复树里已有 Driving 28 min），起点被 App 解析成 "The National Gallery" | 第 4 条在 17.8 秒时显示 Walking 已选中、`Finding best route...`，并再次出现 toast；起点仍是输入原文 |
| 等待 | — | 第 5 条 `wait --contains min`（5 秒，exit 1），第 6 条 `--timeout 30s`（exit 1）；到 64 秒时仍是 `Finding best route...`，持续 **≥50 秒** |
| 结尾 | 读出 18 min／0.8 mi 和路段 | 第 7 条 back 回 Museum，如实报告缺口 |

- **环境证据**：
  - 交窗前地点卡就没加载完（164-2）。
  - 第 1 条已经出现 `Can't connect`。
  - 事后日志里，epoch 1796001604.36（第 5 条执行期间）有 `NetworkMonitor/101: Forcing reevaluation for UID 10167`（`r9-c1-verify-002…/stdout.bin`）。UID 10167 就是 Maps（`r9-formal-maps-019` 里 `A=10167:com.google.android.apps.maps`）。这说明 Maps 自己报告了连不上，而系统网络是验证通过的。DNS 返回 198.18.0.x，是主机代理的假地址段。
  - 到 01:22–01:24，地点卡又完整了，toast 也消失了。
- **候选改动能不能促成失败**：
  - 起点输入方式和上一轮逐字相同，回执也说提交已经发出、路线页已经打开，所以 `fill` 重写和"提交发错框"可以排除。
  - 同标题降级只作用于网页链接，与 Maps 无关。
  - 删掉 `wait --any-of/--idle` 不会改变结果，因为路线 50 秒都没加载出来。
- **模型**：两次等待共约 35 秒后放弃，没有试切换模式或重进。看到 `Can't connect` 后作这个判断是合理的，答复也诚实，属于次要因素。
- **再跑一次能回答什么**：就绪条件补严后，如果约 20 条以内完成，就坐实环境原因；如果在地点卡完整、没有 toast 的情况下仍然卡在 `Finding best route`，就要转查 App 或代理，但仍然不是工具问题（工具已经如实读出 App 的状态）。

**164-9 Feeder 保存重开（`r9-new-04`）：归为题面（主），App（次），模型合规但没完成。把握高。**
- 阅读页菜单（第 10 条）只有 Share、Mark as unread、Stop saving article、Read aloud。阅读页没有显示链接，也没有 Copy link。
- 列表项上能拿到链接的动作只有 Open in custom tab、Open in default browser、Share，这些全都是题面禁止的外跳或分享。在 App 里不外跳就拿到网址的路，我在原件里没有找到。
- 工具没有误导。第 15 条回执写明了 `screen app="org.chromium.webview_shell" title="WebView Browser Tester…"`。模型在第 2 段说明里也明确提到"实际启动了独立的 WebView Browser Tester"，并且第二次没有再走这个入口。
- 第 6 条 exit 2 是模型拿 back 之前的旧 REF 去点，工具按设计拒绝了，模型随后正确改用新观察里的 REF。

**164-10 Maps 拖动街区图（`r9-new-02`）：归为题面／判定，工具没有问题。**
- 题面写的是"保留一张北朝上…的地图"，这是**要求**，私有验收里又写了"北向可核"（`r9-question-set.md:33,39`）。
- 我看了图 000001 和 000004：没有指南针，Russell Square 在 Museum 的上方偏右，和真实地理一致；模型没有做旋转操作。Google Maps 地图朝北时本来就不显示指南针，界面树里也没有朝向读数。上一轮路线页出现过 `"Map bearing 0 degrees." +click="Keep map north up"`，那是另一种界面。
- 所以工具无法提供朝向读数，这属于 App 不暴露这个信息。业务上其实已经做完了，判"未完整"偏严，但这不影响产品结论。
- drag 和 pinch 的回执都是 done，截图证实地图移动和缩放确实发生了。

**天气三次非零、铁路两次非零**（每条的序号、命令、首行和模型下一步见下表）：
- 天气第 10 条：模型（指引写了 ime 要求已聚焦）加工具（回执没有给原因，164-3）。
- 天气第 12 条：站点（搜索框名字变化）加工具规则（164-5）。
- 天气第 16 条：站点或 Chrome 加工具提示（164-4）。
- 铁路第 27 条：站点慢，详情页超过 20 秒才出来，观察被截断。
- 铁路第 28 条：页面换了，滚动方向随之变化，工具按设计拒绝并给出了可用方向。属于模型或页面，不是缺陷。

### 全部 11 条非零（原件，序号按启动时间）

| 题／序号 | 命令 | 码 | 首行原文（截取） | 之后模型做了什么 |
| --- | --- | --- | --- | --- |
| c1 #5 | `wait --contains min` | 1 | `wait: failed; Condition was not met within the request budget` | #6 再等 30 秒 |
| c1 #6 | `wait --contains min --timeout 30s` | 1 | `wait: failed; Observation failed: Condition was not observed…` | #7 back，报告缺口 |
| new-04 #6 | `click e560983761` | 2 | `click: not sent; No current target matches…code=stale` | #7 `click --help`，#8 `action … --action-label "Save article"` |
| new-06 #13 | `scroll e561014177 down` | 2 | `scroll: not sent; …code=stale` | #14 在新观察上重新提交网址 |
| theme #12 | `check e560982148 --screenshot` | 3 | `check: UNKNOWN; Current window root is unavailable` | #13 recents，用新窗口的树核结果，不重发 |
| theme #27 | `uncheck e560982694 --screenshot` | 3 | 同上 | #28 open Clock，后续核实恢复 |
| weather #10 | `ime e560992164` | 2 | `ime: not sent; Request budget exhausted; code=timeout` | #11 snapshot 加截图 |
| weather #12 | `fill e560992164 "London (Greater London)" --submit` | 3 | `fill: UNKNOWN; … focus=UNKNOWN … fill=not sent` | #13 点推荐链接，不重发 |
| weather #16 | `wait --contains Daily --timeout 20s` | 1 | `wait: failed; Condition was not met…` | #17 snapshot 加截图读到正文 |
| rail #27 | `wait --contains "Live Trains Details" --timeout 20s` | 1 | `wait: failed; Observation failed…` | #28 scroll up |
| rail #28 | `scroll e561001452 up` | 2 | `scroll: not sent; …no advertised route for scroll-up…` | #29 snapshot |

三次结果未知（UNKNOWN）之后，模型都没有自动重发，而是先读一次再继续，处理得当。

### 失败与明显浪费的归类表（评审方补的，164-1 要求的就是这张）

| 事件 | 工具 | 指引 | App | 站点 | 题面 | 模型 | 环境 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C1 路线未出 | | | | | | 次 | **主**（Maps 服务端连接；准备时漏检，164-2） |
| Feeder 外跳 | | | 次（没有在 App 内显示链接） | | **主**（要链接又禁外跳） | | |
| Maps 北向未核 | | | 次（不暴露朝向） | | **主**（判定要求读不到的量） | | |
| 天气 ime 5 秒 | 次（回执没给原因） | | | | | 主（没聚焦就 ime） | |
| 天气 fill UNKNOWN | 次（名字比对规则） | | | 主 | | | |
| 空 Web View 等待（天气约 45 秒，另 4 题各一次） | 次（`full`／`complete` 没有提示） | | Chrome 主 | | | | |
| 铁路 wait 超时 | | | | 主 | | | |
| 铁路 scroll 拒绝、两次 stale REF | | | | | | 主 | |
| 主题两次 UNKNOWN（上一轮同样） | 设计行为（深色模式切换会重建窗口） | | | | | | |
| new-04 `click --help` | | 次（`actions.md:119` 有写，模型没读到） | | | | 主 | |

## 4. 实施方说法与事实不一致的地方

1. **C1"现存证据未确认环境故障或可修条件"**（`r9-results.md` C1 节末、`r9-candidate.md:62`）：与它自己的原件不符。它的就绪读取 `000006` 和就绪图都显示地点卡没有加载完；第 1 条就有 `Can't connect`；同一份日志里有 Maps 的 UID 触发 `Forcing reevaluation`；几分钟后又恢复了。这些指向一个可以识别、也可以修的环境条件。
2. **"App 的 Can't connect 也不能排除输入选择影响"**：上一轮同题用的是逐字相同的输入方式（`fill … --submit`，不选联想），而且成功了。本轮回执显示提交已发出、路线页已打开。用"输入选择"解释这次失败没有依据。
3. **"Gallery 实际滑动读图"**（`r9-candidate.md:50`）：模型用的是对 `view_pager` 的无障碍 `scroll forward/backward`，不是拖动手势。业务算完成，但整批运行里真正用到手势命令的只有 new-02 的 1 次 drag 和 1 次 pinch（见第 5 节第 5 条）。
4. 数字类说法我全部核对过，没有发现不一致。

## 5. 核过没问题的

1. **总数**【实算】：responses 429，tools 413，CLI 352。退出码 0 有 341 条，1 有 4 条，2 有 4 条，3 有 3 条。总输入 16,089,499，缓存 15,401,728，输出 51,536，未缓存输入加输出 739,307。native 3,304.680 秒。CLI child 631.4409 秒（按单调钟另算，结果一致）。16 份记录的 recording_errors 都为空。rollout 的 token 累计和 metrics 一致。16 次都是 `gpt-6.1-sol / medium`。逐题各行与结果页的表一致。
2. **同题对照**：以下 10 组题面"业务"段逐字相同（长网页只差任务号和 `--return-tasks`，这是裁决要求的改动）。

   | 题 | 命令 r8→r9 | 非零 | 结果未知 | 未缓存 token | 耗时（秒） | 完成 |
   | --- | --- | --- | --- | --- | --- | --- |
   | C1 Maps | 18→7 | 1→2 | 0→0 | 23,882→28,203 | 135→107 | 是→否 |
   | C2 GitHub | 16→17 | 0→0 | 0→0 | 52,990→37,176 | 238→204 | 是→是 |
   | S1 Feeder | 11→9 | 1→0 | 0→0 | 47,781→14,905 | 173→104 | 是→是 |
   | V1 后台屏 | 18→17 | 0→0 | 0→0 | 22,034→36,016 | 215→154 | 是→是 |
   | 主题（对 r8-revised） | 36→33 | 2→2 | 2→2 | 54,856→88,988 | 484→344 | 部分→是 |
   | BoE（r8-new-07） | 32→29 | 1→0 | 1→0 | 53,769→45,935 | 294→240 | 是→是 |
   | Met（r8-new-08） | 37→30 | 2→0 | 1→0 | 54,971→48,785 | 294→249 | 是→是 |
   | 天气（r8-new-09） | 42→38 | 2→3 | 1→1 | 106,586→112,590 | 432→361 | 是→是 |
   | 铁路（r8-new-10） | 40→38 | 3→2 | 2→0 | 66,428→71,019 | 335→309 | 是→是 |
   | 长网页（r8-targeted） | 29→26 | 1→0 | 1→0 | 86,073→85,927 | 404→239 | 是→是 |
   | **10 题合计** | **279→244** | **13→9** | **8→3** | **569,370→569,544** | **3,005→2,311** | 9→9 |

   r8-targeted-theme 那一次是 35 条命令、2 次结果未知、部分完成。
3. **全体对照**：

   | 指标 | r8（20 次正式） | r9（16 次） |
   | --- | --- | --- |
   | 结果未知（exit 3） | 13/679 = 1.9% | 3/352 = 0.9% |
   | 动作后紧跟补读 | 113/679 = 16.6% | 35/352 = 9.9% |
   | 平均每题命令数 | 34.0 | 22.0 |

   动作后补读的数法：一条退出码为 0 的改界面命令（不含 snapshot、screenshot、status、help、wait、find、apps、session 系列），下一条正好是 `snapshot`。上一轮评审方数的是 110，我按同一口径得 113，差 3 条是对命令归类的细节不同。注意长网页里题面要求的 `snapshot --cached --raw` 也被计入。

   **局限**：每题只跑一次，题集不同（全体平均数受新题难度影响大），环境也不完全相同（C1 网络、站点实时数据）。同题 10 组的未缓存 token 几乎相等，墙钟少 23%，结果未知和补读减少；但只有一次样本，不能算作效率改善的证明。
4. **完成的题细查**：
   - 后台屏 Contacts：重开后 Note 是 `Local validation only`，有删除提示和空列表；close 回执是 `destroyed=true`，task199 属于 disposable，returned 和 unreturned 都为空。
   - GitHub：#86296、Completed、gvanrossum、May 24, 2023、gh-96764、3.11 不回移、3.10 需要另做修复、评论锚点 1560279122，都在回执正文里。
   - 长网页：两次目标动作的回执里都有 Analog computers 和 1872 年的正文；close 回执是 returned task209 到 display0，unreturned 为空。
   - Contacts 改标：第 1、11、18、28 条的类型和邮箱依次是"原值→改后→丢弃草稿后仍为改后→恢复原值"。

   四题答复都有原件支持，没有"完成但不该算完成"的情况。
5. **新六题**：题面没有写 AndroidCtl 的操作规则。外壳一行"首个非零是否中止以公开 SKILL 为准"只是把处理交给指引，可以接受。入口只核到能打开，没有事先走通。没有设通过线。两份独立审题都在。手势题有两道（Gallery 滑阅、Maps 拖图），但真正用到手势命令的只有 new-02 的 1 次 drag 和 1 次 pinch，覆盖很薄。

## 6. 没核到的

- 164-3 里"没有焦点"这句理由在哪一步被"预算耗尽"替换了（`UiRun`、`UiBudget` 的交付链没有追完）。
- 其余 9 道完成题，我只核了答复里的关键值，没有逐图核。BoE、Met、GOV.UK、Clock、Gallery 的图都没看。
- 同标题降级在 GitHub、长网页里的补读归因（属于别的专题）。
- 模型是否每次都实际收到了外层的真实退出码（只抽看了 C1 和 Feeder 两题的 rollout）。
- Feeder 的设置里有没有可在 App 内显示链接的选项。原件里没有相关记录，也没有设备可以核。
