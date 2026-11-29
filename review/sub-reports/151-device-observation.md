# 子评审 151：设备端——观察、采集、等待（可维护性专门评审，版本 89c9675）

## 结论（先读这里）

这一块总体质量**比它的行数看起来要好**。我按"重复判断、多余状态、死代码"逐项核对过，采集（`TreeCollector`、`UiTreeBudget`）、预算（`UiBudget`）、引用（`UiRefs`）、比较（`ObservedChange`）和语义（`UiSemantics`）分层清楚，这几处不要动。语义层里也没有任何只为某个 App 写的特例（没有按包名、按资源编号判断的代码）。真正难维护的地方集中在两处：一是 `UiPostAction.settle` 这一个循环（12 个出口，4 个状态只服务于"等第一棵树"那类命令，几个截止量用互相依赖的布尔式表示）；二是 `wait` 的条件族（两轮 1,805 条命令里 `wait` 只用了 5 次，全部是 `--contains`）。最值得做的五件事：

1. **甲**：`lostFocus` 改成"动作编号替换表＋比较"，34 行变约 17 行，删掉一行死代码。判定集合不变（30 万组随机样本对照，0 处不同）。
2. **甲**：`PostActionWindow` 的 `collectionUntil` 和 `estimateNextSample` 其实是同一个条件的正反两面，合成一个命名条件；导航分类的两条规则把公共前提提到外面，正好给已定的第 3 项（链接节点、标题没变就降级）腾出位置。
3. **甲**：`minOf(run.budget.deadline, 起点 + settleMs)` 在 `UiActions.kt` 里抄了 5 遍，读参数的写法有两种。可以收成 `UiRun` 上的一个函数（会碰到已定第 1 项所在的 `UiActions.kt:854`，要和那项一起改）。
4. **乙**：删掉 `wait --any-of` 和 `wait --idle`，`--screen-change` 由你定。两轮使用都是 0 次，指引里本来就劝调用者别用 idle。只删前两项，设备端约少 100 行，主机端约少 70 行。
5. **丙**：`settle` 循环的出口合并、`UnreachableCode` 抑制注解的核实、`settle` 和 `observedChange` 这两个重叠判定的合并，都放到合入以后做。

---

## 一、范围和方法

读的文件：`UiPostAction.kt`、`UiBackend.kt`（采集部分）、`UiBudget.kt`、`TreeCollector.kt`、`CollectionNodes.kt`、`CollectedChildren.kt`、`UiTreeBudget.kt`、`UiSnapshot.kt`、`UiPublication.kt`、`UiDelivery.kt`、`UiRecentEvents.kt`、`UiSignals.kt`、`UiCondition.kt`、`UiSemantics.kt`、`NodeFacts.kt`、`NodeEncoding.kt`、`ObservedChange.kt`、`UiObservation.kt`、`UiScope.kt`、`UiRefs.kt`、`UiRefRepair.kt`、`UiRun.kt`。另外核对了主机端的对应消费点：`ui_output.py:463-533`、`ui_view.py:945-975`、`ui_view.py:581-586`、`ui_client.py:610-660`、`ui_client.py:846-873`、`node_facts.py`。下文的行号都是 `89c9675` 的；不写目录的，路径前缀是 `android/app/src/main/java/com/rainng/androidctl/`。

我自己写的辅助脚本都放在工作目录 `S/agents18/151/`：
- `use.py`：统计两轮使用证据（共 70 个运行目录，含两个 loading 目录，1,805 条命令），用 `python3 -I use.py` 运行。
- `lostfocus_fuzz.py`：`lostFocus` 原写法和新写法的对照模型。
- `window_table.py`：`PostActionWindow` 各个取值函数的真值表。

设备端没有 SDK，Kotlin 测试跑不了。下面凡是标"甲"的，我都写明了凭什么判断行为不变，以及有哪些现有测试会守住它。

---

## 二、动作后观察（`UiPostAction.kt`）

### 2.1 全部截止量和结束条件

| 量 | 由什么决定 | 作用、覆盖关系 |
|---|---|---|
| `settleMs` | `args.settleMs`，即 `--settle`，默认 1500。主机端校验范围 0–60s，并且总会发送（`ui_commands.py:426`） | 普通观察窗的宽度 |
| `operationUntil` | 默认取 `run.budget.deadline`；只有 `open` 传入自己的截止（`SystemActions.kt:195`） | 一切取样的硬上限 |
| `budget.deadline` | 响应截止减去冷启动预留（`UiBudget.kt:24`）；知道交付大小后由 `reserveDelivery` 替换（`:27-31`） | 所有平台操作的总上限，`remaining()` 一律和它取小 |
| `until` | `min(operationUntil, start + settleMs)`（`:33`）。"等第一棵树"类命令在等到应用窗口出现时，改成"出现那次取样的开始时刻 + settleMs"（`:85`） | 普通窗口的终点；报告里的 `completeWindow` 用它判断（`:161`） |
| `collectionUntil` | `:43-49`：等于 `operationUntil` 的条件是"等第一棵树、窗口变了、并且（还没等到应用窗口，或者还没读到可用的树）"，否则等于 `until` | 作为本次采集的截止传给 `sample` |
| `retryUntil` | `:50`：在等应用窗口、而且窗口变了时等于 `operationUntil`，否则等于 `until` | 下一次检查的等待上限，也作为 `canSample` 的上限 |
| 首次读取的放宽 | `canStart`（`:78-79`）：已过 `until` 时，"等第一棵树、窗口变了、并且是第一次尝试或还在等应用窗口"仍然允许取样 | 让耗时的动作至少能读到一次树 |
| 窗口没变就不放宽 | `windowsUnchanged`（`:58`）：取样时读到的窗口清单和动作前相同，就让以上三个量都回到 `until` | 防止窗口没变的情况下拖到整条命令的时限 |
| 单次采样上限 | `UiBudget.sampleDeadline`：取 `min(until, deadline, 采样开始 + 3000)`，并记下是哪一个起了作用（`sampleLimit`/`request`/`observation`，`UiBudget.kt:76-87`） | 采集截止；树被截断时写成 `collectionCutoff`（`UiBackend.kt:427-429`） |
| 采样间隔 | `SAMPLE_MS = 250`（`UiBudget.kt:92-95`） | 两次采样开始时刻的最小间隔 |

"等第一棵树"类命令由 `waitsForFirstTree` 定义（`:232-237`）：`open`、`click`、`long-click`、`action`、带 REF 的 `key`、`fill --submit`。

**循环一共有 12 个出口**：`:111` 窗口关闭；`:112` 和 `:134` 请求的窗口不在了而且不等第一棵树（一个在取样前、一个在取样后，两处都需要：`absentWindow` 在取样过程中才会被设置，见 `UiBackend.kt:494`）；`:115` 检查回调要求停止，或者采集协议出错；`:123` 和 `:143` 等待时出异常；`:129` 被核对的目标已经结束；`:135` 两次相同的样本里都没有应用窗口；`:135` 不等应用窗口而且已经有结论；`:136` 到了 `retryUntil`；`:145` 等待之后 `canStart` 不成立；`:148` 估计下一次取样会超时（只有这个出口会写出 `samplingStopped`）。

### 2.2 状态能不能少

- `PostActionWindow` 有 5 个可变状态：`until`、`firstAttempt`、`waitingForApp`、`usable`、`windowsUnchanged`。其中后 4 个**只对"等第一棵树"类命令起作用**：`observed()` 和 `observeWindows()` 都在这类命令以外直接返回（`:58`、`:83`）。对其余命令，这个类就退化成"`until` 固定，其余取值都等于 `until`"。但这类命令正是最常用的 `click`、`open`、`fill --submit`，不算极少见的情形。每个状态都有测试守着：`PostActionFactsTest.kt:43-214` 一共 10 项，对应首次读取放宽、窗口没变、可用树、应用窗口出现和消失。这些状态没有一个是死的，我不建议删。
- `SettledSamples` 有 6 个字段，其中 `baseline` 是不变的派生值，真正可变的是 5 个：`previous`、`same`、`changed`、`last`、`error`。`previous` 理论上能从 `last` 加上 `error` 推出来，但那样每次都要重算整树的哈希，不划算。`changed` 记录"中途变过又变回来"，`classification` 里（`:309`）和 `noChangeObserved` 里（`:351`）都要用它。结论：不少。
- 能做的是把 `PostActionWindow` 的取值写得更直白，见甲-2。

### 2.3 导航分类规则（约 100 行，`:353-474`）

前提：用户已经定下保留这组规则，并且要在里面加一条（已定第 3 项）。下面只改写法，不改判定集合。

**甲-1　`lostFocus` 改写**（`UiPostAction.kt:426-459`）
- 现状：先复制整个节点，把 `focused` 改成动作后的值，再逐个替换动作编号和名字，最后排序、转成字符串比较。其中第 439 行 `expected.put("focused", …)` 是**死代码**：最后只比较 `actions`（`:452-458`），`focused` 根本不参与比较。为了压复杂度告警，这里还加了一个 `@Suppress("CyclomaticComplexMethod")`。
- 建议的写法（大约 17 行）：
  ```kotlin
  private fun lostFocus(before: JSONObject, after: JSONObject): Boolean {
      val wasFocused = before.optBoolean("focused")
      val input = wasFocused && !after.optBoolean("focused")
      val accessibility = ACTION_CLEAR_ACCESSIBILITY_FOCUS in NodeActions.ids(before) &&
          ACTION_ACCESSIBILITY_FOCUS in NodeActions.ids(after)
      // Without input-focus loss, accessibility-focus loss must keep the focused flag.
      if (!input && (!accessibility || wasFocused != after.optBoolean("focused"))) return false
      val swap = buildMap {
          if (input) put(ACTION_CLEAR_FOCUS, ACTION_FOCUS)
          if (accessibility) put(ACTION_CLEAR_ACCESSIBILITY_FOCUS, ACTION_ACCESSIBILITY_FOCUS)
      }
      fun actions(node: JSONObject, map: Map<Int, Int>) = node.getJSONArray("actions").objects()
          .map { (map[it.getInt("id")] ?: it.getInt("id")) to it.opt("label") }.sortedBy { it.first }
      return actions(before, swap) == actions(after, emptyMap())
  }
  ```
- 凭什么说判定集合不变：动作对象只有一个来源，就是 `NodeFacts.actionFacts`（`NodeFacts.kt:207-215`；`readActions` 在主代码里只有 `NodeFacts.kt:144` 一处调用）。它产生的对象只有 `id`、`name`、`label` 三个字段，而且 `name` 由 `id` 唯一决定，所以比较"(编号, 标签)"等价于比较整个对象。同一个节点的动作列表里编号不会重复，所以排序时相同编号之间的先后不影响结果。我在 `lostfocus_fuzz.py` 里把原写法和新写法都写成 Python 模型，用 30 万组随机节点对（偏向构造"几乎相同"的情形）对照：原写法判为真的 21,278 组，两种写法不同的 0 组。现有测试 `PostActionFactsTest.kt:247`（链接焦点、搜索框失焦）和 `:319`（无障碍焦点丢失时，不允许别的节点获得输入焦点）会守住它。
- 收益：少约 17 行，去掉一次 JSON 深拷贝、一行死代码和一个抑制注解。以后要再加一对"失焦动作"（例如选择状态），改替换表一行就行。
- 风险：只碰"仅导航变化"这一个判定。验证需要跑现有的 JVM 测试 `PostActionFactsTest`，要有 SDK 环境。工作量：小。

**甲-2　公共前提外提，`PostActionWindow` 取值合并**
- (a) `onlyGeometryChanged`（`:468-469`）和 `onlyNavigationChanges`（`:379-380`）开头各自判断一次"来源相同（`sourceProblem`）、选择范围相同"。两者在 `navigationSettlement`（`:361-369`）里是"或"的关系，按 (G 且 X) 或 (G 且 Y) = G 且 (X 或 Y)，把 G 提到 `navigationSettlement` 里判断一次，判定集合显然不变。已定第 3 项要在同一处加一条（链接节点、标题没变→降级）。建议实施方加那条的时候顺手外提，新规则直接放在同一个前提之下，不用再抄第三遍。收益：去掉一处重复判断，少 3 行，三条规则的共同前提只写一次。
- (b) `collectionUntil`（`:43-49`）和 `estimateNextSample`（`:51`）现在是两条看起来互不相关的布尔式。但在"`waitingForApp` 和 `windowsUnchanged` 只在等第一棵树时为真"这个前提下（代码 `:58`、`:83` 保证了这一点），两者是同一个条件 `extended = firstTree && !windowsUnchanged && (waitingForApp || !usable)` 的正反两面：`collectionUntil = if (extended) operationUntil else until`，`estimateNextSample = !extended`。`window_table.py` 穷举了全部合法组合，0 处不同。收益：以后改其中一条时不会忘了改另一条（现在代码里没有任何地方说明它们必须互补）。行数基本不变。现有测试 `PostActionFactsTest.kt:43-214` 会守住它。工作量：小。
- (c) 只留一条注释，不改：`onlyGeometryChanged` 比较窗口清单时用的是本地的 `directoryWithoutBounds`（`:461-462`），不要求字段完整；`onlyNavigationChanges` 用的是 `ObservedChange.sameDirectoryIgnoringBounds`（`ObservedChange.kt:7-18`），要求字段完整。两者看起来像重复，实际上判定不同，合并会改变判定集合。建议加一行注释说明这是有意的（或者是没想清楚的不对称，见丙-3）。

**甲-3　同一个"普通观察截止"算了 6 遍**
- 现状：`PostActionWindow.until` 算一遍（`:33`），`UiActions.kt:170`、`:335`、`:432`、`:786`、`:854` 又各算一遍 `minOf(run.budget.deadline, 起点 + settleMs)`，都用于核对等待。读参数的写法也不一致：`UiPostAction.kt:105` 用 `optLong(默认 1500).coerceAtLeast(0)`，`UiActions.kt:170` 和 `:335` 用 `getLong`（缺参数时直接抛异常，也不夹到 0）。
- 建议：在 `UiRun` 上加 `fun settleMs(): Long` 和 `fun settleUntil(start: Long): Long`，6 处都调用它们。
- 凭什么说行为不变：主机端总会发送 `settleMs`，并且限制在 0 到 60s（`ui_commands.py:180-189`、`:426`），所以在真实调用里三种写法得到的值相同。只有不带 `settleMs` 的直接调用（测试或者别的客户端）会从"抛异常"变成"用默认值"。
- 收益：以后改"普通观察窗怎么算"（例如已定第 1 项就在 `:854`）只改一处，消掉"有的地方夹 0、有的地方不夹"这一类分歧。风险：`:854` 正是已定第 1 项要改的地方，必须和那项一起改，不能各改各的。验证：跑现有测试即可。工作量：小。

---

## 三、采集和预算

### 3.1 截止在各层之间怎么传

请求的 `timeoutMs` → `UiBudget(responseDeadline)`，得到 `deadline`（`UiBudget.kt:24`）→ 动作后观察的 `collectionUntil`，或者普通采集的 `deadline` → `sample(until)` → `beginSample(until)`：保证采样间隔，并在这里第一次算出 `CollectionDeadline`（`UiBudget.kt:64-74`）→ `prepareCollection`：读到窗口清单后，如果是动作后观察，再算一次（`UiBackend.kt:463-466`），因为 `windowsUnchanged` 要等读到这份清单才知道 → 同一个截止同时交给 `TreeCollector.deadline` 和 `CollectionNodes.until`（`UiBackend.kt:469-476`）。前者负责节点级的判断（`withinTime`），后者负责每一次跨进程子节点查询的判断（`CollectionNodes.kt:28`、`:32`、`:74`）。

- 有一处"算两遍"：动作后观察时，`beginSample` 算出的截止只用于读窗口清单之前的两次检查（`UiBackend.kt:454`、`:457`），读完清单就被替换掉。这是因为第二次计算依赖清单，属于必要的重复，**不建议改**。
- 没有只为透传别处结果而存在的参数。`PostActionWindow` 作为参数一路传到 `prepareCollection`，看着绕，但它确实要在读到清单的那一刻更新自己的状态。
- 能改的那处"同一截止各算一遍"在动作层，见甲-3。

### 3.2 partial（只读到一部分）的标记有多少种

设备端的标记：顶层的 `partial`；`missing[]` 里的原因（`nodeLimit`、`collectionLimit`、`treeByteLimit`、`nodeUnavailable`、`repeatedSource`、`collectionFailed`、`collectionProtocol`，以及 `finish` 时的错误码）；每个根的 `scope[].state`（`full`、`partial`、`failed`、`notRead`、`rootUnavailable`、`sourceUnknown`、`protected`）；节点上的 `childrenIncomplete`、`missingChildIndex`、`unavailable[]`；`treeProblem`；`collectionCutoff`（3 种取值）。

- **调用者实际看到的已经是汇总**：默认输出的 `observation` 行只给 `partial`、`missingRecords`（条数）、两类"子节点没读全"的父节点计数、`unavailable` 计数、`treeProblem`、`collectionCutoff`（`ui_view.py:945-975`、`ui_client.py:846-873`）。细分的原因码只出现在 `--json` 和 `--raw` 里。
- 设备端内部确实用到这些细分：`treeLimits` 用 `nodeLimit` 和 `treeByteLimit` 决定等待是否停止（`UiObservation.kt:75-87`）；`collectionTimeTruncated` 用 `collectionLimit`（`:66-73`）；`UiRefs` 用 `repeatedSource` 判断引用是否唯一（`UiRefs.kt:46`）。所以这里**没有"区分过细"的乙类问题**，不建议动。
- 使用证据：两轮输出里出现 `collectionCutoff` 共 92 次，其中 `observation` 67 次（`click` 27 次、`scroll` 18 次、`back` 6 次、`fill` 6 次……），`sampleLimit` 24 次，`request` 1 次。也就是说，动作后的树经常被观察窗截断。这是行为层面的事实，不属于可维护性问题，列在丙-4。

---

## 四、等待和条件（`UiCondition.kt`，573 行；基线是 248 行）

条件一共 6 种：`text`（即 `--contains`，`:207-230`）、`app`（`:233-244`）、`selector`（`:154-170`）、`gone`（`:173-187`，另外还有窗口消失的判定，在 `:384-394`、`:426-438`）、`idle`（`:190-204`，复用 `SettledSamples`）、`screenChange`（`:114-152`，另外还有 `UiDelivery.publishedBaseline` 的 30 行和 `ObservedChange.comparePublished`）。再加上 `--any-of` 组合（`:296-335`、`:443-451`、`:480-506`），以及"两次撞同一限制就停"的规则（`:462-470`、`:474-478`、`:528-538`）。

**使用证据**（`use.py`）：两轮 1,805 条命令里，`wait` 一共 5 次，**全部是 `--contains`**（本轮 3 次，上一轮 2 次）。`--any-of`、`--idle`、`--gone`、`--screen-change`、`--app`、按选择器等待都是 0 次。输出里没有出现过 `matchedIndex`，也没有出现过 `basis=windowAbsent`、"Two consecutive observations"。公开指引 `SKILL.md:92` 本来就写着 "Wait for visible business content; idle or a complete sample alone is insufficient."

**乙-1　wait 的条件族要不要收窄**
- 背景：从基线到现在，这一块多了 325 行，新增的主要是 `--any-of`、窗口消失算作 gone、撞限制就停、`cutoffStage` 等。主机端为 `--any-of` 写了一整套校验（`ui_commands.py:335-392`，约 58 行），设备端又按同样的规则校验一遍（`UiCondition.kt:296-335`）。双方都有测试：主机端约 34 处，设备端约 40 处。
- 选项：
  - A：不动。好处是没有风险；代价是两端两套校验、6 种条件长期维护，指引里 `observations.md:155-200` 的大段说明也要一直保持同步。
  - B：删 `--any-of`。设备端少约 70 行（`waitConditions` 的组合分支、`waitAlternative`、`unmatchedAlternatives`、`alternatives` 分支），主机端少约 70 行（校验函数和参数），指引少一段（`observations.md:163`、`:187-191`）。失去的是"在同一个样本上等几种结果之一"。调用者可以改成先等最可能出现的那个，或者直接 `snapshot`。
  - C：删 `--idle`。设备端少约 25 行（`idle()`、`samples` 字段，以及撞限制规则里属于 idle 的那部分）。失去的是一个指引本来就劝调用者别依赖的条件。
  - D：删 `--screen-change`。设备端少约 100 行（`publishedBaseline`、`published`、`publishedPredicate`、`screenChange`、`comparePublished`、`UiWait.start` 的大部分），还能拿掉 `UiDelivery.publishedTree` 这个"每次取样都会被清掉"的隐含状态。失去的是"不知道会出现什么，只等页面有变化"。动作后观察已经覆盖了大部分这类需要。
- 推荐：B 加 C。两者使用都是 0 次，价值也低，删了以后两端各少一套规则。D 偏保留，因为它是唯一一种"不需要预先知道文字"的等待，留给你权衡。如果同时删了 B 和 C，"撞同一限制就停"的规则只剩 `gone` 在用，规则本身应当保留：它避免了为一个无法证明的"消失"耗光整条命令的时限。
- 验证：要补删改后的测试，并同步修改 `wire-contract`、原因码和指引；设备上跑一次 `wait --contains` 回归即可。工作量：中。

---

## 五、快照的安装、缓存和引用

**引用的生命周期，三句话**：（1）每次取样都给节点重新编号；只有身份完整（来源编号、窗口、角色、名字、行标签、行位置都读到）、在本次取样里地址唯一、并且本次没有因为"同一来源重复展开"而截断的节点，才会沿用它在最近 3 次已发布样本或当前样本里的旧编号（`UiRefs.kt:36-83`）。（2）能被动作使用的只有当前安装样本里、并且在树字节裁剪后仍然保留的引用（`UiSnapshot.kt:39-43`）；不可用的引用带有 `refReason`，用了会得到 `stale`（`UiSnapshot.kt:80-87`）。（3）会话结束或者连接被清理时，历史一并清空（`UiSnapshot.close`）；动作发出前，如果目标引用被判定已经变化，允许在同一请求内按特征重新找一次（`UiRefRepair.perform`，最多一次，只在确定没有发出的情况下）。

**隐含标志清单**：
- `UiSnapshot.refreshBeforeFind`：在 `actionFinished`（`UiSnapshot.kt:113-115`）置位，条件是动作可能已经发出，并且结果不是 changed 或 unchanged，或者树里还有加载指示；在 `install`（`:58`）和 `clearSample`（`:134`）清除；只在 `read` 里读（`:95-98`），作用是把"读缓存的 find"改成"重新采集"。设备端这类"下次 find 先补读"的标志**只有这一个**。
- 主机端另有一个不同的补读规则：缓存的 find 一个都没匹配上时，再发一次重新采集（`ui_client.py:620-650`，结果里标 `findRefreshed`）。两者触发条件不同，不算重复。但维护者要知道 find 有两道补读，一道在设备端、一道在主机端。
- 其他跨命令的状态：`UiDelivery.publishedTree`，只给 screen-change 用，每次取样都在 `UiBackend.kt:434` 被清掉；`UiDelivery.publishedEvents`，只给 `snapshot --cached` 重新发布最近事件用；`UiRefs.recent`，最近 3 次发布；`run.beforeWindowIdentity`，只有"等第一棵树"类命令会设置（`UiBackend.kt:365-377`）。每一个都只在一个地方置位、一个地方读取，这一块没有问题。

---

## 六、语义和节点事实

我在 `UiSemantics.kt`、`NodeFacts.kt`、`NodeEncoding.kt`、`UiSelector.kt`、`UiScope.kt`、`UiRecentEvents.kt` 里搜了包名、`Chrome`、`Maps`、`Settings`、资源编号这类字样。**没有任何只为某个 App 写的特例。** 出现的只有平台通用的类名和扩展字段：
- 按类名后缀判断角色，如 `Button`、`ImageView`、`Switch`、`RadioButton`（`UiSemantics.kt:62-80`）：通用规则，保留。
- `android.webkit.WebView`（`:71`、`:354`），用来判定网页内容为空（`webEmpty`）：通用规则，保留。
- 不确定进度的 `ProgressBar` 判为加载中（`:405-406`）：保留。
- 加载文字表 `{"loading", "正在加载"}`（`:420`）：只支持英文和简体中文，其他语言的界面不会被识别为加载中。这是语言覆盖的局限，不是 App 特例。保留，但值得在设计文档里写一句。
- Chromium 的扩展字段 `chromeRole`、`targetUrl`（`NodeFacts.kt:102-103`）：主机端用它们判断链接和右键动作（`ui_view.py:145`、`:250-261`），已定第 3 项也要用到"链接节点"。保留。
- `android.widget.Toast`（`UiRecentEvents.kt:92`）：保留。

---

## 七、`UiDelivery.kt` 和 `UiRecentEvents.kt`

- `UiDelivery`（470 行）管四件事：每次观察生成一份"捕获"（窗口清单、树、图像三件套）；按交付预算决定每件是否可用；按块读出；记下 screen-change 的基线和"已发布的最近事件"。每一件都有调用方，结构不难懂。行数主要花在 `publish`（`:195-275`）和 `completeEvents`（`:277-323`）上，后者负责把最近事件追加到窗口清单里，而且必须在主体已经确定可交付之后再追加。这是"可选内容不能挤掉主体"的必要代价。
- `UiRecentEvents`（320 行）**和动作后观察的等待无关**。动作后观察靠 `UiSignals` 的序号唤醒（`UiSignals.kt:96-115`、`:117-130`），从不读最近事件记录。最近事件只用于在窗口清单里附带 `recentEvents`，而主机端默认输出只用其中的 toast 文字（`ui_view.py:581-586`）。pane、window、notification-state 三类事件，以及每条事件 10 来个元数据字段，只在 `--raw` 里看得到。两轮里 `--raw` 用了 6 次（其中 5 次是 `snapshot --cached --raw`）；输出里出现 toast 的有 23 次，可见 toast 本身有价值。

**乙-2　最近事件要不要只留 toast**
- 选项：
  - A：不动。
  - B：只记录 toast，删掉 pane、window、notification-state 的记录和大部分元数据。预计设备端少 100 到 150 行（`EventProjection`、`eventProjection`、相应分支、元数据字段）。`--raw` 里的 `recentEvents` 会随之变少，所以算乙类。
- 推荐：倾向 B，但收益中等，而且需要设备回归确认 toast 仍然能抓到。如果发版前不想再碰设备，就放进合入后清单。工作量：中，需设备。

---

## 八、死代码、只被测试调用的函数、抑制注解

- 我把本块每个函数名在主代码和测试代码里的出现次数都数了一遍，**没有发现主代码里零调用的函数**。
- 死代码：`UiPostAction.kt:439`（并入甲-1 一起删）。
- `UiWait.observe(tree, budget)`（`UiCondition.kt:406-412`）在主代码里只被另一个同名函数调用（`:398`），测试里直接调用了 9 次，属于测试接缝。它和 `:396` 重复做了一次 `absentSamples.clear()`。不值得单独改。
- 抑制注解，逐个判断：
  - `UiPostAction.kt:95`，`settle` 上同时压了 4 条（圈复杂度、循环跳出过多、方法过长、参数过多），注释写着 "Keep the one sampling loop…"。这正是"压告警的超长函数"。根源是第二节说的 12 个出口，发版前不建议重构，见丙-1。
  - `UiPostAction.kt:317`（`report` 参数多）：注释说明这些参数只影响报告，合理，保留。
  - `UiPostAction.kt:426`：甲-1 改完后可以去掉。
  - `UiCondition.kt:141`、`:172`、`:189`、`:206`、`:232`，5 个 `UnreachableCode`：其中 4 个**基线里就有**，注释说是 Android SDK 的 JSON 桩代码导致误报。这里没有构建环境，无法核实，见丙-2。
  - `TreeCollector.kt:12`、`UiDelivery.kt` 的 4 处、`UiSemantics.kt` 的 3 处、`NodeFacts.kt:69`：注释都说得出具体原因，保留。

---

## 九、两端重复（只列这一块看到的）

- **变化结论有两个，主机端再合并一次**：设备端同时给出 `settle`（unchanged、changed、loading、unsettled）和 `observedChange.state`（changed、unchanged、unknown）。主机端 `change_summary`（`ui_output.py:463-533`）先取 `observedChange.state`，只有当 `settle` 是 unsettled 或 loading 时才改用它，然后再叠加局部核对和目标变化。所以 `settle` 里 changed 和 unchanged 的区分在主机端显示上基本是多余的。设备端内部还有 4 处读它：`refreshBeforeFind`（`UiSnapshot.kt:114`）、`settleFoundScroll`（`UiPublication.kt:199`）、`reportAbsentWindow`（`UiPostAction.kt:180`），以及 `--json`。合并要改线路格式，见丙-5。
- **wait 条件两端各校验一遍**（`ui_commands.py:335-392` 对 `UiCondition.kt:296-335`）：设备端必须自己校验线路输入，这份重复本身合理。乙-1 如果删掉 `--any-of`，这份重复也就没了。
- **节点默认值两端各一份**（`NodeEncoding.defaults` 对 `node_facts.DEFAULTS`）：有共享契约测试守着（`WireContractTest.kt:224`、`test_wire_contract.py:544`），写得好，不要动。
- 主机端自己计算的"子节点没读全的父节点"计数（`ui_client.py:859-867`），设备端并不计算，不算重复。

---

## 十、核对过、写得好的地方（不要动）

- `UiBudget`（133 行）：所有时间算术都在一个类里；采集截止记下来源，所以 `collectionCutoff` 能区分是单次采样上限、请求时限还是观察窗截止。
- `TreeCollector` 加 `CollectedChildren`：一次遍历，每一种缺口都在发生的地方当场记下，没有事后再推断。
- `UiTreeBudget.fit`：按结构顺序取前缀裁剪，所以父节点一定先于子节点保留；还修正了 `covered`、`missing` 里指向被裁节点的引用。我核对过 `selectionTarget` 总是指向祖先，所以不会悬空。
- `ObservedChange`：全是纯函数，动作后观察和 screen-change 共用。
- `UiRefs`：88 行，规则一句话就能说清。
- `UiSignals`：小而清楚；事件脱敏所需的受保护窗口和快照安装在同一把锁下切换（`UiSnapshot.install`）。
- `UiSemantics`：没有 App 特例；名字、行标签、描述都是"遇到读不到的地方就停，不猜"的写法，三处都一致。
- `SettledSamples` 被 idle 复用，没有另写一套判断"稳定"的逻辑。

---

## 十一、丙（合入后）清单

- **丙-1**：`settle` 循环重构。`:136`、`:145`、`:146` 三道连续的时间检查有细微差别，只有走 `:146` 的出口才会写出 `samplingStopped`，合并它们会改变 `--json`。要设备回归才能确认，发版前做不划算。等已定第 1 到 3 项落地后，可以考虑把循环改成显式的"下一步"枚举，并去掉 4 个抑制注解。
- **丙-2**：在有 SDK 的环境里逐个去掉 `UnreachableCode` 抑制、跑一遍 detekt。哪个不再报告就删哪个，只要一次构建。
- **丙-3**：确认两种"忽略位置比较窗口清单"的写法在字段完整性上不一致，到底是不是有意的（见甲-2(c)）。
- **丙-4**：动作后的树有 67 次被观察窗截断（`collectionCutoff=observation`）。这是否该让观察窗对"树还没读完"再放宽一点，需要更多使用数据，不属于这次的可维护性评审。
- **丙-5**：`settle` 和 `observedChange` 两个重叠的判定，长期可以合成一个"变化结论加是否稳定"。要改线路格式、主机端和契约，收益是少一处合并逻辑，发版前不划算。

---

## 十二、总体评价：新维护者改一处要碰几个文件

**"动作后多等一种情形"**：至少要碰 `UiPostAction.kt`（判断是改 `PostActionWindow`、`SettledSamples` 还是导航分类，三处里选一处）和 `PostActionFactsTest.kt`。如果要新的截止量，还要改 `UiBackend.prepareCollection` 和 `UiBudget`；如果要新的结果字段，还要改主机端 `ui_output.py` 的 `change_summary`、`wire-contract.json` 和 `observations.md`。一般是 2 到 6 个文件。最容易踩的坑有四个：
1. 循环有 12 个出口，新的结束条件放在 `:135` 之前还是之后，行为不同。
2. 4 个窗口状态只对"等第一棵树"类命令起作用；新命令要同时判断它属于 `waitsForFirstTree`、`navigationCommands`、`usesCurrentBaseline` 中的哪几个（`:230-244`），这三个集合是分别定义的。
3. `settle` 的取值有 4 个消费者（见第九节），改它的含义时都要检查。
4. 普通观察截止在 `UiActions.kt` 里还有 5 份抄写（见甲-3）。

**"界面树多打印一种节点属性"**：要改 `NodeFacts.read`；如果有默认值、希望默认值不输出，还要同时改 `NodeEncoding.defaults` 和主机端 `node_facts.DEFAULTS`（有契约测试兜底）；再改主机端 `ui_view.py` 的打印，然后重新生成 `wire-contract.json`。一般是 4 到 5 个文件。最容易踩的坑：如果把它加进 `NodeFacts.observationFields`，它就会进入整树签名（`UiSnapshot.kt:140`），从而影响稳定判断、变化结论和图像失效；只想打印的属性**不要**放进去。另外，`UiEffect.kt:268` 还有一份文本字段清单，也要判断新属性要不要加进去。

---

## 附：用到的命令

- 使用统计：`python3 -I S/agents18/151/use.py`
- `lostFocus` 对照：`python3 -I S/agents18/151/lostfocus_fuzz.py`，输出 `cases=300000 originalTrue=21278 mismatches=0`
- 窗口取值真值表：`python3 -I S/agents18/151/window_table.py`，输出 `mismatches 0`
- `collectionCutoff` 和 toast 的计数：在两轮 `evidence/cli/*/child.stdout` 上用 `grep` 计数，命令见本报告正文。
