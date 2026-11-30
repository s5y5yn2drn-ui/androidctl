# 159：fill 聚焦后名字变了就拒绝写入（F2）与目标身份核对链

## 1. 一句话结论

没有"合入前必须处理"的问题。现规则在 36 次运行里只拦过 1 次（天气题），代价是 1 条结果未知的命令加 1 条恢复命令，而且拦下时没有写入任何文字。但实施方有两处说法站不住。第一，"地址是否变了未知"不对：这个检查点上地址和窗口按构造不可能变，只能是角色、名字或行变了；结合前后两次观察，可以相当确定这次只有名字变了。第二，"写入前必须严格核名字"并不是现有代码一贯坚持的原则：写入之后，submit 本来就会发给已经改了名字的同一个框。这两点让"放宽"的风险比实施方描述的小，但收益也小，所以我倾向合入后再改（159-3）。另外顺带发现一个与本题相关的回执缺陷（159-1）：等待就绪超时后，"目标没有输入焦点"这个原因被泛化成"请求预算用完"。

## 2. 核了什么、怎么核的

- 源码（以 `69ce1123` 为准，逐行打开）：`UiVerification.kt`、`SelectionIdentity.kt`、`UiSemantics.kt`、`FreshNodes.kt`、`UiActions.kt`、`FillSequence.kt`、`FocusedInput.kt`、`UiRefRepair.kt`、`UiRefs.kt`、`UiRun.kt`、`UiPolling.kt`、`UiBudget.kt`、`UiAction.kt`；主机端 `ui_output.py`；指引 `skills/androidctl/SKILL.md`、`actions.md`、`input.md`；测试 `UiVerificationTest.kt`。用 `git diff 89c9675..HEAD` 确认身份规则本身（`UiVerification.kt`）这一批没有改动，fill 流程是从 `UiActions.kt` 搬到了新文件 `FillSequence.kt`。
- 原始记录：天气题第 1–13 条命令的 `child.stdout`、`intent.json`、`events.jsonl`，以及 `native.rollout.jsonl`（模型的推理内容是加密的，只能看到它说给用户的话和它发出的命令）；诊断 02 的原始树 `runtime/api34/verification/r9-focus-name-diag-02/evidence/after-single-tab-raw.json`；`r9-runtime-preparation.md` 第 366–394 行；Sol 和 Astra 的两份核查。
- 统计：我自己写脚本（`$S/agents20/tmp-159/`，用 `python3 -I` 运行）扫描这一批 16 个 `r9-*` 和上一批 22 个 `r8-*` 目录里全部 `child.stdout`，取每条命令首行的 `code=`/`subject=`，并单独列出所有 fill 命令。

## 3. 发现

### 问题 1：身份由哪些部分组成、在什么时候核对、哪里有豁免

- 身份由六部分组成：`sourceId`（安卓无障碍节点地址）、`windowId`、角色 `role`、名字 `name`、行标签 `rowLabel`、行列位置链 `positions`（`SelectionIdentity.kt:8-15`，由 `UiSemantics.kt:321-335` 生成）。只要角色、名字或行有一项不完整，身份就算"未知"（code=identityUnknown），不算"变了"。
- 输入框的名字取自 `description`，没有就取 `hint`，不取输入的值（`UiSemantics.kt:95`）。Chrome 会把描述性文字并进 hint：诊断 02 的原始树里，这个框的 `hint` 和 `view.name` 都是"Search for a place 5 suggested locations listed below. …"，`description=null`，`resourceId=location-search-input`。
- **地址和窗口在这个检查点不可能变。** `readOriginal` 是对原来那个节点句柄调用 `refresh()` 再读事实（`FreshNodes.kt:41-42`）。`refresh` 只按原来的窗口和原来的节点地址重新读取；读不到就抛 `stale/ref`，不会抛 `changed`。所以 fill 报 `changed/selection` 时，变的只能是角色、名字或行。
- fill 的核对时刻：
  1. 入口 `awaitAction(FILL)`，严格核对（`UiActions.kt:209` → `674`）；
  2. 框还没聚焦时，再做一次 `awaitAction(FOCUS)`，严格核对（`FillSequence.kt:135`）；
  3. 发出聚焦后，`awaitInputFocus` 严格核对，并要求焦点窗口就是原窗口（`FillSequence.kt:153` → `UiActions.kt:707` → `652-657`）。**天气题就停在这一步。**
  4. 写入前 `awaitFocusedFill`，严格核对（`FillSequence.kt:316`）；
  5. 写入后 `awaitValue`，`afterValueWrite=true`，这里豁免名字，其余五项照核（`UiActions.kt:506`、`UiVerification.kt:31`）；核值时 `afterAcceptedTextWrite` 只影响"值等于 hint 时算不算空"（`UiVerification.kt:60`），和身份无关；
  6. 发 submit 前，`awaitInputFocus(submitIdentity)` 严格核对，但比对的基准换成了第 5 步读到的**新身份（带新名字）**（`FillSequence.kt:199-201,216-223`）。
- `readOriginal` 抛出的 `Rejected` 不会被 `pollOriginal` 吞掉（`UiPolling.kt:3-16`）。所以第 3 步只要一次读到改了名字，就立即中止，不会等名字变回来。
- 普通 fill 路径没有调用"平台报告的输入焦点就在这个地址上"的精确检查 `requireCurrentInputFocus`（`FocusedInput.kt:87-111`）。这个检查只用在写入后换框 submit（`FillSequence.kt:299`）和 select（`UiSelection.kt:41,116`）。

### 问题 2：天气题第 10–13 条命令到底发生了什么（读原始记录确认）

- 第 9 条快照、第 11 条快照：`textbox e560992164 "Search for a place" value="London"`，框没有焦点，焦点在 Search 按钮上，键盘收起。
- 第 10 条 `ime e560992164`：等了约 4.8 秒，输出 `ime: not sent; Request budget exhausted; code=timeout`。真实原因是"框没有输入焦点"，回执里没有这句（见 159-1）。
- 第 12 条 `fill e560992164 "London (Greater London)" --submit`：用时约 2 秒。聚焦已发出（sent=true），写入和 submit 都没发。附带的观察里，同一个表单位置出现了 `textbox e560992364 "Search for a place 5 suggested locations…" value="London" … focused`，键盘弹出，下面出现了建议列表。
- 第 13 条：模型直接点了建议项 `e560992372`，恢复只用了 1 条命令。
- 能否断定"只有名字变了"：地址和窗口按构造没变（见上）；角色在前后观察里都是 textbox；这个框不在列表里，诊断 02 的原始树显示行链为空。新引用编号只说明完整身份变了（`UiRefs.kt:44,53`），本身不能说明是哪一项。拒绝那一瞬间的角色和行没有原件，所以不是百分之百；但"不能定论地址是否变了"这个说法不对。**我的判断是：可以相当确定只有名字变了，原因是自己发的聚焦让网页打开了建议列表，网页随即改写了输入框的描述。**

### 问题 3：这种拒绝有多常见、代价多大（读原始记录确认）

- 报错文字是 `Original identity, name or row changed; run snapshot`，原因码 `changed`，`subject=selection`（`UiVerification.kt:32`）。
- 这一批 16 次运行：全部命令里 `code=changed` 只有 1 条，就是天气题第 12 条，发生在聚焦之后。fill 共 25 条，其中 11 条在 Chrome 里。
- 上一批 22 个 `r8-*` 目录：`code=changed` 0 条；fill 共 42 条，其中 20 条在 Chrome 里。
- 同类带建议的框在这两批里都写入成功了：Met Museum `astrolabe --submit`、National Rail `London Victoria`、Maps `National Gallery… --submit`、GitHub 搜索，以及上一批的天气题 `fill London`。
- 代价：1 条结果未知的命令（退出码 3，约 2 秒），之后 1 条命令恢复。没有误写，没有重复写入。

### 确定缺陷

**159-1 等待就绪超时，丢掉了真正的原因（合入前建议）**
- 位置：`UiActions.kt:672-692` 的 `awaitAction` 循环。每一轮都调用 `readOriginal`，里面多处 `budget.check` 会抛 `timeout "Request budget exhausted"`（`UiBudget.kt:117-121`，在 `UiActions.kt:643-647`、`FreshNodes.kt:22,40` 等处被调用）。预算在一轮中间用完时，就抛超时，而不是走到第 692 行的 `notReady`。`notReady` 会带上"target is not input-focused"这样的原因。
- 可观察后果：天气题第 10 条命令的原文是 `ime: not sent; Request budget exhausted; code=timeout; cached; dispatchStarted=false; timing=before-action`。调用者只知道超时，不知道是框没聚焦，于是改用 fill，这才撞上了 F2。fill、click 等命令共用这段等待，"等到预算用完"的情况都可能这样报；这两批里同样的文字还出现在 `r9-web-rail-01` 和 `r8-new-01` 各一条命令里（那两条我没逐一核对是不是同一条路径）。
- 碰到的概率：每次目标一直没就绪、直到预算耗尽时都可能碰到。
- 解决标准：预算耗尽时，如果最后一轮已经算出了未就绪原因，就报 `notReady` 并带上这个原因；或者在超时消息后面附上最后一次的原因。JVM 测试应锁定："框一直没聚焦、预算耗尽"时报出 `target is not input-focused`。

### 设计取舍

**159-2 写入前严格核名字，但写入后放宽，submit 发给新名字**
- 实施方（含 Astra）的理由是：写入后的豁免只是"核实已经发出的输入"，而聚焦之后是"决定要不要发一次还没发的写入"，所以必须严格。
- 但第 6 步里，submit 就是一次还没发的派发，它是按写入后读到的新名字放行的（`FillSequence.kt:199-201,216-223`）。也就是说，"同一个对象、名字被自己的操作改了，照样往下派发"，现有代码已经接受了一次。区别只在于：那次改名是写入引起的，这次是聚焦引起的。两者的风险性质相同。
- 所以"放宽会取消一项区分能力"这个说法成立，但同样的区分在 submit 那一步本来就没有坚持。它不足以单独构成"不改"的理由。

**159-3 要不要放宽：我倾向合入后再改，不是合入前**
- 不改的代价：带"聚焦后改写描述"的网页输入框，`fill`（尤其带 `--submit`）会在聚焦后停下，结果未知、退出码 3，调用者要多花 1–2 条命令。实测 67 条 fill 里只碰到 1 次。
- 改的风险：同一个无障碍对象、同一角色、同一行，名字却表示另一个业务字段，而且这件事恰好发生在自己发出聚焦后的几百毫秒里。
  - Chrome：节点地址按构造不变。我的理解（没在本仓核实）是 Chrome 的无障碍节点编号不会复用，DOM 元素换了就会换编号。所以同地址只会是同一个元素被改写了标签。
  - 原生列表复用视图：`RecyclerView` 默认会给行报告集合位置，换绑到另一条数据时 `positions` 会变，这时仍然会被拒。没有报告集合信息的自定义列表是剩下的风险。它在复用时一般会清掉焦点，再加上"平台输入焦点就在这个地址"这条要求，风险可以压得很低。但我没有证据说它是零。
- 收益小，风险也小，改动要贯通第 3、4 两步，还要补测试和指引。现有证据不支持把它当作合入阻断。
- 最小规则（如果改）：
  - 只在"本次命令自己发出了聚焦"之后的第 3 步生效；
  - 新身份与原身份相比，除名字以外全部相等，而且完整；
  - 仍可见、可用、可编辑、`focused=true`；
  - `requireCurrentInputFocus(node, fresh)` 通过（平台的输入焦点地址就是这个节点）；
  - 通过后，把这次读到的身份当作第 4 步的比对基准（做法同 `submitIdentity`）；
  - 回执在 focus 步骤里写明"聚焦后名字变化，已按同一输入框继续"。
- 需要的测试：
  1. 只有名字变了 → 写入发给原句柄；
  2. 名字和行一起变 → 拒绝；
  3. 名字变了但平台输入焦点在别处 → 拒绝；
  4. 第 3、4 步之间名字再变一次 → 拒绝；
  5. 进入 fill 时框已经有焦点（跳过聚焦）→ 仍然严格核对。

### 证据不足

**159-4 写入后网页刷新建议，会不会再拦一次 submit？**
- 写入后建议列表可能异步刷新，名字又变一次。第 6 步是严格核对，submit 会因此不发（`UiVerificationTest.kt:212-227` 正好锁定了"submit 前再改名就拒绝"）。这两批里带建议的 `--submit` 都成功了，没有反例；但也没有专门测过"值变了才刷新建议"的网页。
- 最小验证：在 Met Office 首页，对已经聚焦、正显示建议的新引用执行一次 `fill 新REF London --submit`，紧接着取 `snapshot --cached --raw`。成功就说明 159-3 的规则够用；如果报 submit 未发且原因是 changed，就说明自动补全的输入框需要把第 6 步也纳入同一条规则。

### 可选建议

**159-5 报错写明变的是哪一项（合入后，代价很小）**
- 在这个检查点，地址和窗口不可能变。把 `Original identity, name or row changed` 细分成 `name changed` / `role changed` / `row changed`，就能把这次"不能定论"变成可以直接读出的事实。只报变的是哪一项，不用打印长名字。

**159-6 指引补一句**
- `actions.md` 的 fill 一节（第 145–149 行）只写了"Once focus or writing occurred, a rejection cannot repair/retry the whole command"，没有告诉调用者：输入框可能在聚焦后改写自己的名字（常见于自动补全），这时 fill 只发了聚焦、没有写入。
- `SKILL.md` 第 4 步"repeat the same command once"用在这里是浪费：旧引用会因名字对不上，在修复时被拒为 stale（`UiRefRepair.kt:101-102`）。好在这是安全的。
- 建议在 `actions.md` 的 fill 一节加一句："如果 fill 报 focus 已发、fill 未发、code=changed，读附带的树：同一位置、同一值、已有焦点的框换了新引用，说明是它聚焦后改了名字；对新引用重新 fill（它已有焦点，不会再聚焦），或者改用页面给的建议项。"

## 4. 实施方说法与事实不一致的地方

1. Sol 写"仍未知的是拒绝当次 fresh read 的 `sourceId`"；`r9-runtime-preparation.md:392` 也说不能判定是否换框。事实是：这个检查点对原句柄 `refresh()`，地址和窗口按构造不变（`FreshNodes.kt:41-42`）；换框或节点消失只会报 `stale/ref`。未知的只剩角色和行。
2. Astra 和 AUTHORITY 的 F2 用"写后豁免只核实已发输入，写前在决定派发"来解释为什么不对称。但 submit 正是一次按新名字放行的新派发（见 159-2）。这条理由只说对了一半。
3. 其余描述与原始记录一致：第 11 条命令是短名字、焦点在 Search 按钮；第 12 条命令聚焦已发、写入和 submit 未发；两次诊断都没有得到起点。

## 5. 回执是否如实（问题 5）

第 12 条命令首行原文：

> `fill: UNKNOWN; code=changed; subject=selection; change=changed at windows,content (change comparison is incomplete); dispatchStarted=true; focus=UNKNOWN, reason="Original identity, name or row changed; run snapshot", sent=true; fill=not sent, reason="Fill has not been dispatched", sent=false; submit=not sent; snapshotPath=…; Do not repeat automatically; first check the effect with read-only observations.`

- 如实：明确写了"只发了聚焦"（focus sent=true，fill 和 submit 都是 not sent），并附带了新的树。
- `--json`（我读源码推出来的，没有实际运行）：`FillProgress.fail` 和 `compoundResult`（`FillSequence.kt:376-381,436-461`）给出 `result=UNKNOWN`，顶层 `error={code:changed, subject:selection, message:…}`，`data.focus.data.sent=true`，`data.fill.data.sent=false`，`data.submit.data.sent=false`。与文本一致。
- 不够清楚的地方：
  - "run snapshot"是多余的，树已经附上了；
  - 末尾那句通用提示没有指出下一步；
  - 原因没有分项（见 159-5）。
- 模型并没有被误导：下一条命令就点了建议项。

## 6. 引用修复的两个真实例子（问题 6，读原始记录确认）

**Feeder（`r9-new-04` 第 6 条，`click e560983761`）**
- 第 5 条 `back` 回执说 `done; change=changed`，附带的树仍是文章页（键盘已收起）。第 6 条执行时，屏幕实际已回到搜索列表（键盘弹出），"Open menu"已不存在。
- 修复按名字和资源编号找不到匹配，拒为 `stale/ref`，`not sent`，`freshRepair=true`，附了新树。拒绝正确，回执清楚。
- 模型接下来跑了 1 次 `click --help`，然后在列表项上用 `action … --action-label "Save article"` 完成，相当于 2 条命令恢复。
- 旁支，不在本题范围：`back` 的观察在页面还没稳定时就给了 `changed`，没有标 unsettled。这可能是回执过早，建议负责回执的同事看一眼。

**GOV.UK（`r9-new-06` 第 13 条，`scroll e561014177 down`）**
- 第 12 条 `back` 回执是 `unsettled`、部分可读，附带的树仍是旧页面。第 13 条执行时，页面实际已是 New tab。
- 修复拒为 `stale/ref`，`not sent`，`freshRepair=true`，附了新树。拒绝正确。
- 模型下一条直接 fill 网址，1 条命令恢复。

两例都是在任何派发之前拒绝，符合 `UiRefRepair.kt:30,55`"派发开始后不修复"的规定。

## 7. 核过没问题的

- 身份规则这一批没有改（`UiVerification.kt` 无差异）。
- 写入后的名字豁免仍然核对其余五项，`UiVerificationTest.kt:229-247` 有覆盖。
- 拒绝时不写入；也不会在派发之后做引用修复（`UiRefRepair.kt:30,55`）。
- 引用保留按完整身份（`UiRefs.kt:44-54`），名字一变就换新引用，与 `actions.md:12-16` 的说法一致。
- 主机端 `freshRepair` 的提示文字（`ui_output.py:290-292`）与指引 `actions.md:22-25` 一致。

## 8. 没核到的

- 拒绝那一瞬间的角色和行（没有原件）。
- 159-1 的超时，是否就是 `r9-web-rail-01` 和 `r8-new-01` 那几条同样文字的成因。
- Chrome 节点编号永不复用（来自我对 Chrome 的理解，没有在本仓核实）。
- `--json` 没有实际运行，只是读源码推出来的。
- 引用修复成功的命令，文本首行不留痕迹（只有走选择器时才打印 `ref=`），所以"静默修复成功"的次数统计不到。
- docs 仓（`fa2f1309`）里对 F2 的表述。
