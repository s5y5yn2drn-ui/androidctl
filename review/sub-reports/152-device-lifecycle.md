# 152 设备端：会话、后台屏、启动、连接、文件和其余（版本 89c9675）

## 结论（先看这里）

这一块总体质量中上。会话状态全部收在 `Sessions` 一个对象、一把锁里，"先占位、锁外做系统调用、再回锁复核"的两段式写得清楚；连接、配对、网关、文件、shell 作业这些基线代码九轮里几乎没动，结构稳定。真正偏重的是**后台屏任务保护**（设备端约 430 行、主机端约 110 行、测试约 800 行），以及 `open` 的启动参数族。在 70 次真实运行里，后台屏任务保护的阻断一次都没有触发过；启动参数族里只有 `--action` 用过（6 次）。最值得做的几件事：

1. **乙**：把后台屏任务的四分类合成两类。"本会话打开的"和"来历不明的"两类处理完全相同，区别只是标签，删掉能少约 35 行设备端代码和一整套登记逻辑（第 2.2 条）。
2. **乙**：`session close` 遇到搬来的或外来的任务时，默认直接归还，不再先拒绝一次；只保留 `--discard-tasks` 作为出口（第 2.1 条）。
3. **乙**：`open` 启动参数族保留 `--action/--data/--package/--component`，删掉 `--extra/--mime-type/--category/--grant-read-uri-permission`（第 2.3 条）。
4. **甲**：给 `HiddenApi.kt` 加一份系统接口清单，并把散在 18 个文件里的反射收进来。系统升级时这是最容易坏、也最难定位的地方（第 1.1 条）。
5. **甲**：删掉 `Sessions` 里的别名入口和重复的开场检查，删掉 `ActivityLaunch` 里三次重复的 `moveExisting` 校验。另外 `WorkerConnection.bind` 现在在锁内回调 `changed()`，要移到锁外（第 1.2 到 1.5 条）。

自动重连和 60 秒例外建议**不动**（第 2.4 条）。

---

## 0. 范围和数字

我负责的文件中，有 34 个属于本任务（不含 150、151 两份任务书列出的"动作和输入""观察、采集、等待"文件）。按块分：

| 块 | 文件（行数） | 基线行数 | 第八、九轮改动 |
|---|---|---|---|
| 会话、后台屏 | Sessions 424、TargetManagement 333、WorkDisplay 214、DisplayTasks 187、SessionExpiry 38、DisplayTarget 36 | 231（只有 Sessions） | 第八轮 8 次提交，第九轮 0 次 |
| 启动 | ActivityLaunch 602、ActivityTasks 198、ActivityIntent 210 | 0 | 第九轮各 1 次 |
| 连接、网关 | WorkerConnection 368、GatewayService 453、NetworkGateway 447、WorkerService 183、WorkerBinding 69、TrackedChannel 124、GatewayClient 82 | 基本都已存在 | 几乎没动 |
| 文件、shell | FileJob 255、FileJobs 57、TransferHandle 194、NativeFiles 81、ShellJob(s) 229、ShellProtocol 237、JobTable 55、OutputStore 83 | 与基线相同 | 0 |
| 通知 | NotificationProjection 278、NotificationOperations 175、NotificationAccess 77、ControllerNotification 20 | 0 | 第八轮 1 次 |
| 图片 | ImageRegion 226、ImageMarks 220、ImageCoordinates 58 | 0 | 第八轮 1 次 |
| 其余 | HiddenApi 238、MainActivity 266、ManagementScreen 398、ManagementState 154、SystemActions 200、DeviceFacts 91、DeviceWake 77、ClipboardOperations 165、ClipboardProjection 170、AccessibilityConnection 176、AutomationCleanup 82 等 | — | — |

任务书提到的 `DisplayTaskHistory*.kt` 不存在，相应的类在 `DisplayTasks.kt:13-28`。

**使用证据**：统计脚本是 `S/agents18/152/use.py`，统计范围是两轮共 70 个运行目录、1,805 条命令（含 baseline、loading 目录；去掉这两类是 58 次、1,531 条）。

- `session open`：18 次。其中 `--display virtual` 9 次（固定的后台屏 Contacts 题 7 次、新题 1 次、长网页 1 次），`--replace` 1 次。`session close`：9 次，其中 `--return-tasks` 1 次。`session takeover`：0 次。`--discard-tasks`：0 次。
- `open`：39 次。`--action` 6 次（都在主题题里，打开 `DISPLAY_SETTINGS`/`DARK_THEME_SETTINGS`），`--url` 1 次，`--move-existing` 1 次（长网页那次，与 `--return-tasks` 配对）。`--data/--mime-type/--category/--component/--extra/--grant-read-uri-permission`、`--package … --url`：都是 0 次。
- 输出里出现过的原因码：`externalTasks`（关闭被阻断）0 次，`taskOnOtherDisplay`（启动前发现该 App 在别的屏有任务）0 次，`unexpectedTaskMove` 0 次（2 处命中都是 `help actions` 的文字），落点"在别的屏上"0 次，权限框下的落点 0 次，"Worker exited unexpectedly"作废提示 0 次，60 秒例外 0 次，`workerUnavailable` 0 次，`sessionRequired` 1 次。
- `screenshot`：41 次，全部不带区域参数，所以区域截图是 0 次；`--marks` 1 次。`snapshot --screenshot` 109 次。`tap --image` 8 次，`swipe --image` 14 次。`notifications`：12 次（`--screenshot` 10 次，结构化 `list` 1 次）。`push/pull/shell/job/clipboard`：都是 0 次。

---

## 1. 甲类（内部，不改变可见行为）

### 1.1 隐藏接口清单与集中入口
- **位置**：`HiddenApi.kt:19-238`。另有 18 个文件直接做反射：AccessibilityConnection 20 处、ClipboardAccess 9 处、CollectionNodes 10 处、ActivityLaunch 9 处、DeviceFacts 8 处、UiBackend 8 处、WorkDisplay 7 处、NotificationAccess 9 处，其余各 1 到 3 处。按 `grep -c "HiddenApi\.\|Class.forName\|getMethod(\|getDeclared"` 统计。
- **现状**：
  - `HiddenApi` 用 `by lazy` 解析了约 45 个系统成员，但没有任何说明，看不出每个成员是什么系统签名、给哪些命令用、在哪些版本上核对过。全文件只有一条版本注释（`:194` "Android 14–17"）。
  - 还有一批反射不在这里：`ClipboardAccess.kt:58-206` 自己 `Class.forName("android.content.IClipboard")`、`IAppOpsService`；`ActivityLaunch.kt:106` 用 `HiddenApi.method(slice.javaClass, "getList")` 重复了 `HiddenApi.notificationList` 已经做的事；`ActivityLaunch.kt:116` 取 `getPermissionControllerPackageName`；`WorkDisplay.kt:76,89` 按名字取 `VIRTUAL_DISPLAY_FLAG_*` 和 `Display.FLAG_*`；`ActivityTasks.kt:63-74` 按名字读 `TaskInfo` 的 9 个字段；`DisplayTasks.kt:38` 读 `RecentTaskInfo.userId`。
  - 整个设备端只有 3 处 `SDK_INT` 判断（`AccessibilityConnection.kt:34`、`NodeFacts.kt:119,137`）。
- **失效时的退路**：基本一致。找不到成员时抛 `NoSuchMethodException`、`NoSuchFieldException` 或 `ClassNotFoundException`，经 `Wire.kt:81 problem()` 统一成 `workerFailure`，消息是 Java 异常原文，例如 `android.app.IActivityTaskManager.getTasks [int, boolean, boolean, int]`。系统服务返回 null 时，则由各处自己给出原因码（`activityUnavailable`、`clipboardUnavailable`、`mappingUnknown`、`screenshotUnavailable`、`inputUnavailable`）。所以"接口没了"统一报一种码，这一点不需要改；问题在于维护者没有清单可查。
- **建议**：
  - 在 `HiddenApi.kt` 顶部加一张注释表，每行写：成员、系统签名、用到它的命令、上次核对的 API 级别（最低 34，目标 36）。
  - 把上面列出的散落反射搬进 `HiddenApi`（ClipboardAccess 属于 150 号任务书的范围，要和那边协调）。
  - 删掉 `ActivityLaunch.kt:106` 的重复写法，改用 `HiddenApi.notificationList`。这是同一个 `ParceledListSlice.getList`，可以顺便改个通用的名字。
- **收益**：维护者升级 Android 版本时，打开一个文件就能对着逐项核对，不用全仓库 grep 18 个文件；也不会再出现同一个成员两种写法、只修好一处的情况。
- **风险**：只是搬家和加注释，查找时机没有变（原来就是在第一次调用时才解析，`ClipboardAccess` 在 `prepareRead` 时才解析，搬进 `lazy` 后仍在同一条调用路径上抛出）。
- **工作量**：中。**验证**：跑现有 JVM 测试；最好在一台设备上把 `open`、`snapshot`、`screenshot`、`notifications` 各跑一次。

### 1.2 `Sessions` 的别名入口和四份开场检查
- **位置**：`Sessions.kt:89-99`（`admitted`）、`:101`（`acquireExistingUi`）、`:149-166`（`checkChange`）、`:186-197`（`prepareClose` 的开场）、`:253-262`（`acquireDeviceUi`）。
- **现状**：
  - `acquireExistingUi` 就是 `acquire` 的别名。唯一调用点是 `UiDelivery.kt:389`，另有 5 处测试。
  - "停止检查、授权检查、到期检查、别人占用就报 busy"这四步，在四个入口各写了一遍，每份的差别都很细：`released` 只在 `acquire` 和接管时检查；接管按配对比较，其他入口按配对加名字比较。差别本身是对的（重新 `open` 正是从"已释放"状态出来的路），但它们散在四处，维护者改其中一处时很难看出另外三处要不要跟着改。
  - `prepareChange` 和 `prepareClose` 的两段式骨架完全相同（占位、锁外预检、回锁比较 `current !== held`、作废、失败时 `finished`），一共约 30 行，写了两遍。
- **建议**：
  - 删掉 `acquireExistingUi`，调用点改用 `acquire`。
  - 把开场四步收成一个私有函数 `admit(owner, matchPairingOnly, checkReleased): Lease?`。
  - 两段式抽成一个私有函数 `reserveThenCommit(held, resource, label, preflight)`。
- **收益**：约少 25 行；会话准入规则从四处变成一处，以后加准入条件（例如新的撤销类型）只改一处。
- **风险**：不改变任何错误码和文字。`SessionsTest.kt` 有 27 个测试，覆盖了 `sessionReleased`、`busy`、`sessionChanged`、接管同配对这些情况（例如 `:68`、`:102`、`:383-397`）。
- **工作量**：小。**验证**：跑 `SessionsTest`、`DisplayTasksTest`。

### 1.3 `ActivityLaunch` 里三次 `moveExisting` 校验和一个常量函数
- **位置**：`ActivityLaunch.kt:96`、`:351`、`:592-602`；`ActivityIntent.kt:57`。
- **现状**：
  - `activityLaunchFlags(args)` 永远返回 `FLAG_ACTIVITY_NEW_TASK`，调用 `activityMoveExisting(args)` 只是为了校验类型。
  - `ActivityIntent.request(args)` 在 `prepare()` 第一行（`:66`）已经校验过一次；`checkVirtualTasks` 又调用了第三次。
  - 测试 `ActivityLaunchTest.kt:740-741` 断言的正是这个常量。
- **建议**：`prepare()` 里直接写 `addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)`，删掉 `activityLaunchFlags` 和那条测试，保留 `request()` 里的那一次校验。
- **收益**：少一个误导人的函数（名字像是会按参数算出不同的标志）。约少 6 行。
- **风险**：无。`request()` 一定先于这里执行，`moveExisting` 的类型错误仍然报同样的 `arguments`。
- **工作量**：小。**验证**：跑 `ActivityLaunchTest`。

### 1.4 `WorkerConnection.bind` 在锁里回调 `changed()`
- **位置**：`WorkerConnection.kt:139-147`。
- **现状**：`changed()` 就是 `GatewayService.publishStatus`。它会读 worker 状态，再去拿 `lifecycleGate`（`GatewayService.kt:338`），并向主线程投递通知更新。这一路是在持有 `WorkerConnection` 的锁时调用的，所以锁的顺序固定成"WorkerConnection 先、lifecycleGate 后"。我核对过，现在没有反方向的调用：`startNetwork` 和 `beginStopping` 持有 `lifecycleGate` 时只碰 `NetworkGateway`。也就是说现在不会死锁，但这是一个"碰巧成立"的顺序；以后谁在 `lifecycleGate` 里调用 `worker.bind()` 或 `readFailure` 之外的同步方法，就会出现死锁。其余几处 `changed()` 都已经在锁外调用（`:93`、`:127`、`:169`）。
- **建议**：在锁里只算出一个布尔值，出锁后再调用 `changed()`。
- **收益**：消掉一种将来会出现的死锁。改动 3 行。
- **风险**：通知时间晚几微秒，不可见。
- **工作量**：小。**验证**：跑 `WorkerConnectionTest`（16 个测试）。

### 1.5 写明 `DisplayTaskHistory` 的线程约定
- **位置**：`DisplayTasks.kt:13-28`、`ActivityLaunch.kt:458-502`、`TargetManagement.kt:117-130`、`SessionExpiry.kt:19-36`。
- **现状**：三个 `mutableSetOf` 由不同线程读写：
  - 在请求线程上建立（`prepareChange` 的锁外预检）；
  - 在 `androidctl-ui` 单线程执行器上写（`open` 的登记）；
  - 在请求线程上读（关闭时的预检）；
  - 到期后在执行器上读。

  现在是安全的，靠两条规则：资源占位保证 `open` 和关闭不会同时进行；`Sessions` 的锁提供先后顺序。可是这两条规则没有写在任何地方。
- **建议**：在类上加一句注释说明这个约定。不加锁。
- **收益**：维护者以后想"在点击后也登记一下任务"时，会知道必须在占位期间做。
- **工作量**：小。**验证**：无。

### 1.6 `TargetManagement.execute` 的闭包传值（可选）
- **位置**：`TargetManagement.kt:14-115`。
- **现状**：外层 `execute` 定义两个可变量 `previous`、`disposition`，由闭包 `release` 在 `prepareChange` 的预检里写入，再通过 `{ disposition }` 传给同名的私有 `execute`（带 `@Suppress("LongParameterList")`）。读者要追三层才能看出"任务处置是在预检里算出来、在回执里附上的"。
- **建议**：用一个小的私有类 `TaskRelease(owner, mode, budget)` 持有 `previous`、`disposition` 和 `run(held)` 方法，私有 `execute` 改名为 `changeSession`。
- **收益**：去掉一处 `@Suppress`，消除重名，时序也显式了。行数基本不变。只有在第 2.1 或 2.2 条做的时候顺手做才划算，单独做收益不大。
- **工作量**：小。**验证**：跑 `DisplayTasksTest`、`WireContractTest`。

### 核对过、写得好、不要动的部分
- `Sessions` 的整体设计：一个对象、一把锁、资源占位，再加上锁外做系统调用后回锁复核 `current !== held`。注释写明了理由（`:132`）。
- `WorkDisplay`：所有权清楚（自己持有显示和图像读取器，截图归 VisualInput）；`close()` 可以重复调用，失败会累加，读取线程没停时保留读取器。
- `GatewayService` 的停止流程（超时、失败可见、不会误报"已停止"）。`MainActivity`、`ManagementScreen` 与 worker 的分界很干净：界面只通过 `GatewayService.current?.xxx()` 发命令、通过 `StateFlow` 读状态，没有和 worker 逻辑缠在一起。
- 文件传输、shell 作业、配对、TLS 网关：与基线逐行相同或接近相同，三轮零改动。真实运行里虽然 0 次使用，但它们是基础能力，代码也已经稳定，不建议动。
- `ImageMarks` 自带的点阵字形（`:170-220`，约 50 行）：看上去很怪，实际是为了让标签在 shell 进程里不依赖系统字体、测试结果可重复，可以保留。
- 设备端注解：`@Suppress` 共 28 处，我逐个看过。`DEPRECATION`、`UNCHECKED_CAST`、`MagicNumber`（启动结果码表、ACF1 帧格式）、`SpreadOperator`、`ComplexCondition`（矩形、文件身份）、`ManagementScreen` 的参数表都合理。只有 `TargetManagement.kt:64,231`、`DisplayTasks.kt:70` 的 `LongParameterList` 属于结构问题，见第 1.6 条。`AccessibilityConnection.kt:79` 的 `UnreachableCode` 理由写得含糊，可以顺手确认是否还需要；不确定，所以不算发现。

---

## 2. 乙类（可见，请用户定）

### 2.1 关闭后台屏时的任务保护：要不要先拒绝一次
**背景**：
- 后台屏建立时，会记下当时最大的任务号。`open` 前会查一遍：要打开的 App 在别的屏上有任务时拒绝（`taskOnOtherDisplay`），除非带 `--move-existing`。`open` 后会检查有没有别的屏的任务被搬了进来，有就报 `unexpectedTaskMove`。
- 关闭、替换、接管前，把后台屏上的任务分成四类：本会话打开的、经授权搬来的、外来的、来历不明的。只要有"搬来的"或"外来的"，默认拒绝关闭（`NOT_SENT`，`externalTasks`），让调用者去问用户，再从 `--return-tasks`（逐个在主屏重新启动并确认）和 `--discard-tasks`（直接随屏销毁）里选一个。
- 保护的状态：`DisplayTaskHistory` 的三个集合加一个任务号，`TaskReleaseMode` 有三种模式，处置结果有 `clear/blocked/inspectionFailed/partial/returned/discard` 六种状态。
- 代码规模：设备端约 430 行（`DisplayTasks.kt` 187 行，`TargetManagement.kt` 的 `:21-61`、`:117-130`、`:298-333`，`ActivityLaunch.kt` 的 `:340-373`、`:458-529`，`ActivityTasks.kt:84-104`，`SessionExpiry.kt`）；主机端约 110 行（`app.py:58-75`、`:225-310`、`:890-980`）；测试约 800 行（`DisplayTasksTest` 391 行、`ActivityLaunchTest` 约 20 个相关测试、`test_display.py` 的相关部分）。指引 `displays.md:58-104` 约 45 行。
- 这套保护本身就不完整：到期、worker 重启、设备端释放、撤销、停止执行器都会直接销毁后台屏，不做保护（`displays.md:97-99`）。

**使用证据**：后台屏会话 9 次，关闭时被拒绝 0 次。唯一的归还是长网页那次：调用者事先知道自己要搬 Chrome，所以第一条关闭命令就带上了 `--return-tasks`，没有经历"先被拒绝"这一步。

**选项**：
- **A 不动。** 好处：不碰行为。代价：每次搬过任务的关闭都要多一个来回，三种模式和六种状态继续维护。
- **B 保留但简化：默认归还。** 关闭时把搬来的和外来的任务自动归还主屏，归还失败才保留会话和屏，并报 `FAILED`（现在的 `partial` 分支原样保留）；保留 `--discard-tasks` 作为"不归还、直接销毁"和"查询失败也要销毁"的出口；删掉 `--return-tasks` 和 `CHECK` 阻断。收益：少一种模式、一种状态（`blocked`）、一个原因码（`externalTasks`）、三个命令上的一个参数；设备端约少 25 行，主机端约少 25 行，测试约少 100 行，指引约少 8 行。代价：归还会把那个 App 带到主屏最前面（`displays.md:89` 正是因此要求先征得用户同意）。不过，搬来的任务本来就是用户用 `--move-existing` 授权过的，关闭时归还是它的自然逆操作；外来任务归还也比销毁安全。
- **C 只销毁自己开的，不提供归还。** 删掉 `--move-existing`、归还和 `startTaskOnMain`。设备端约少 100 行，主机端约少 40 行，测试约少 250 行。代价：任何已经在主屏运行的 App（浏览器几乎总在）都不能在后台屏上打开，后台屏的实用价值会大降。不推荐。

**推荐**：B。理由有三：阻断从未触发；唯一一次真实归还走的就是"默认归还"的路径；保护本来就不覆盖到期和 worker 重启。**需要的验证**：补测试，并在设备上跑一次长网页那条路径。工作量：中。

### 2.2 任务四分类合成两类（可以和 2.1 一起做，也可以单独做）
**背景**：核对 `DisplayTasks.kt:20-27, 133-144` 和 `ActivityLaunch.kt:458-477` 后可以确定：
- "本会话打开的"集合只收任务号大于建屏时最大任务号的任务，"来历不明的"恰好就是这个范围里其余的任务。两类在关闭时都随屏销毁，在任何分支里都没有不同的处理。**这个集合只是一个标签。**
- 为了维护这个标签，`open` 成功落点后要做一次登记（`recordOpenedTasks`，20 行）；搬动时要从集合里删掉（`:496,500`）；第九轮还专门修了"带权限框新开的任务也要登记为本会话打开的"（第九轮报告 §3.1）。这是本次专项要找的典型：为一个不影响行为的标签反复投入。
- "搬来的"和"外来的"同理：都要保护、都要归还，区别也只是标签和主机端提示里的名字。

**选项**：
- **A 不动。**
- **B 合成两组**：要保护的（搬来的加外来的，`--json` 里保留每个任务的来源字段 `source: moved|foreign`），随屏销毁的（打开的加来历不明的）。删掉 `opened` 集合、`recordOpened`、`recordOpenedTasks` 和对应测试。设备端约少 35 行，测试约少 80 行；主机端 `task_disposition_summary` 的类别元组和"Unknown-origin tasks were destroyed"提示要跟着改。
- **C 只合并 opened 和 unknown**，搬来和外来保持原样。设备端约少 30 行，`--json` 改动最小（`openedTasks` 并入 `unknownTasks`，或者改名为 `destroyedTasks`）。

**代价**：`--json` 的 `taskDisposition` 字段会变（`wire-contract.json` 有 17 处相关样例要重生成），指引 `displays.md:73-77` 要改。调用者真正关心的是"哪些会被救回、哪些会被毁掉"，合并后反而更直接。

**推荐**：C（最小、收益最确定）。如果做 2.1，就顺带做 B。**验证**：重生成契约，跑 `WireContractTest`、`test_wire_contract.py`、`DisplayTasksTest`。工作量：小到中。

### 2.3 `open` 的启动参数族
**背景**：参数有 `--action/--data/--mime-type/--category/--component/--package/--extra/--grant-read-uri-permission`，另有 `--move-existing`（见 2.1）。
- 设备端：`ActivityIntent.kt` 210 行，其中附加数据的解析和校验约 60 行（`:149-196`、`:9-24`），`ACTION_SEND` 的 ClipData 特例 4 行（`:44-47`）。
- 主机端：`activity_intents.py` 223 行（附加数据约 70 行），`ui_commands.py:1181-1272` 的选项约 70 行。
- 两端各写了一遍同样的校验（包名正则、附加数据类型），只靠契约对拍保持一致。
- 测试：`test_activity_intents.py` 429 行（14 个），`ActivityLaunchTest` 约 4 个相关测试，契约里约 76 处样例。

**使用证据**：`--action` 6 次（打开设置页），`--url` 1 次，其余全部 0 次，与第八轮的结论相同。

**选项**：
- **A 不动**（第八轮的裁决）。
- **B 保留 `--url`、`--action`、`--data`、`--package`、`--component`；删掉 `--extra`、`--mime-type`、`--category`、`--grant-read-uri-permission`。** `--component` 要保留：`unresolved()` 的提示（`ActivityLaunch.kt:299`）就是叫调用者用它。收益：设备端约少 90 行，主机端约少 120 行，测试约少 300 行，`ActivityIntent` 也不再需要 `@Suppress("LongParameterList")`。代价：失去"带附加数据启动"和"分享内容给 App"（`ACTION_SEND` 加 `EXTRA_TEXT`/`EXTRA_STREAM`）的能力，这类需求只能用 `shell am start` 替代，而 `shell` 拿不到落点确认。
- **C 只留 `--url` 和 `--action`**（第八轮"下次再考虑"的方案）。比 B 多删 `--data`、`--component`，代价是"无法唯一解析时给出出路"这一条退路也没了。

**推荐**：B。它删掉的是 70 次运行中一次都没用过、并且两端各写一份校验的那部分。**验证**：只跑现有测试，外加重生成契约。工作量：中。

### 2.4 自动重连和 60 秒例外
**它是什么**（`WorkerConnection.kt`）：
- App 通过 Shizuku 绑定 worker，状态有四种：未连接、绑定中（`Attempt.attaching`，5 秒超时）、已连接（`Attached`）、预期停止（`expectedStop`）。
- worker 意外断开时（`onServiceDisconnected`，`:98-130`），如果上一个连接活了超过 5 秒，就自动重新绑定；但如果上一个连接**本身就是自动重连出来的**，门槛提高到 60 秒（`MIN_AUTOMATIC_CONNECTED_MS`）。这就是"60 秒例外"，目的是防止 worker 一启动就崩、反复重连。手动刷新或 Shizuku 就绪事件会恢复资格（`:144`）。
- 每次意外断开都会置一个全设备一次性的标记 `recoveryNoticePending`。下一条收到 `sessionRequired` 的回复，会在错误后面附上"Worker exited unexpectedly; old sessions, work displays and their tasks are invalidated"，然后清掉标记；成功的 `open`/`takeover` 也会清掉它（`:172-209`）。
- 规模：相对基线这块净增约 100 行（基线没有自动重连），`WorkerConnectionTest` 572 行、16 个测试，其中约 10 个与自动重连和提示有关。

**使用证据**：70 次运行里，意外退出、自动重连、60 秒例外、作废提示都是 0 次。第八轮的定向验证中，操作者故意杀进程，触发过 2 次自动重连、1 次 60 秒例外（`123-lifecycle.md:6`）。

**选项**：
- **A 不动。**
- **B 去掉 60 秒档，改成"自动连上的 worker 再死就不自动重连"。** 只少 2 到 3 行和 2 个测试，收益太小，不推荐。
- **C 删掉自动重连**：断开就报 `DISCONNECTED_NOTICE`，等人在设备上点 Refresh。作废提示保留（手动刷新后它同样有用）。主代码约少 25 行，测试约少 200 行。代价：无人值守时 worker 崩一次，整个任务就卡住，必须有人到设备上操作；而调用者（大模型）自己做不到这一步。

**推荐**：A。这块已经稳定，风险小，C 的代价正落在"调用者自己无法补救"的地方。

### 2.5 `session takeover`
**背景**：同一配对换一个会话名接管当前会话，涉及 `Sessions.kt:156-161`、`TargetManagement.kt:76`、主机端 `app.py:935-965`、指引两句，加上测试。使用 0 次。它能做的事，基本可以用"`status` 看名字，再用旧名字 `session close`，再 `open`"替代。
- **A 不动。**
- **B 删除。** 设备端约少 10 行，主机端约少 35 行，测试约少 60 行。

**推荐**：A。省得少，而且它是"调用者丢了自己的会话名"时唯一不用征得用户同意的出路。列在这里只是为了让用户知道它存在、没人用过。

---

## 3. 丙类（以后再做）

- **反射失败的专用原因码**：把 `NoSuchMethod/NoSuchField/ClassNotFound` 在 `problem()` 里映射成一个新的码（例如 `platformApi`），并让 worker 启动时预先解析所有 `lazy` 成员，在 `status.capabilities` 里报告缺了哪些。这对升级系统版本很有用，但要新增原因码和状态字段，还需要在设备上验证，放到发版之后。
- **`mainReadyForWorkDisplay` 报的码**：后台屏创建前要求主屏亮着，现在报的是 `inputUnavailable`（`DeviceFacts.kt:76-80`），而后台屏的其他前提报的都是 `displayUnsupported/displayUnavailable`。同一类前提用了两种码，改动会碰到码表，收益小。
- **`liveActivityTasks` 缺权限时报 `taskPreflightUnknown`**（`ActivityTasks.kt:55`）：这个函数同样被关闭、到期时的检查调用，码名里的"preflight"在那些场合不准确。可见，收益小。
- **`ActivityLaunch` 落点确认的结构**："发意图"约 280 行，"确认落点"约 290 行，另有 `ActivityTasks.kt:106-185` 约 80 行。落点规则一共七条：①顶层任务的包名加完整 UID 出现在目标屏；②出现在别的屏，报结果未知；③目标任务被系统权限框盖住时，以权限框为证；④后台屏启动前，查该 App 在别的屏的任务；⑤启动后发现外来任务被搬进来，优先报告；⑥登记本会话打开的任务；⑦观察窗口后再检查一次。观察前后各判一次**不算重复**：观察前是轮询等落点；观察后，对已确认的后台屏启动再查一次延迟搬动。两段的差别是故意的：观察后如果顶层变成别的对话框，不撤销"完成"（`displays.md:74-75`）。`confirmLanding`（`:375-410`）和 `inspectConfirmedLanding`（`:265-283`）可以合成一个带"已确认"标志的函数，约少 15 行，但 43 个测试都在这里，又碰上本批第 3 条已定改动的同一带（`UiPostAction` 的导航判定不在这里，但同属落点语义）。所以放到以后。
- **通知读取的字节预算**（`NotificationProjection.kt` 278 行）：结构化读取只用过 1 次，按字节逐项裁剪的逻辑偏重。但它防的是"大通知撑爆回复上限"这种真实问题，现在不动。
- **区域截图**（`ImageRegion.kt` 226 行，用过 0 次）和**标记**（`ImageMarks.kt`，用过 1 次）：功能独立、测试齐全，删掉要改命令。等下一轮有使用数据再说。

---

## 4. 线程与并发（只列有把握的）

| 对象 | 谁会碰 | 靠什么保护 | 结论 |
|---|---|---|---|
| `Sessions` 全部状态 | 请求 binder 线程、`androidctl-idle` 定时线程、ui 执行器 | 每个方法 `@Synchronized`；锁外预检靠资源占位 | 正确 |
| `TargetManagement.taskReleaseFailureReceipt` | 请求线程 | 从外部 `synchronized(sessions)` 拿 `Sessions` 的锁 | 能工作，但依赖"`Sessions` 用 `this` 作锁"这个实现细节。可以在 `Sessions` 上加个注释，或提供一个同步方法 |
| `DisplayTaskHistory` | 见第 1.5 条 | 资源占位加 `Sessions` 锁的先后关系 | 正确但隐含 |
| `WorkDisplay` 的字段 | 创建、关闭都在 ui 执行器上；`displayId` 发布后才在请求线程上读 | 单线程执行器，加 `Sessions.publish` 的先后关系 | 正确 |
| `UiBackend.PendingUiCleanup` | ui 执行器 | 单线程执行器，字段带 `@Volatile`，列表有锁 | 正确 |
| `NotificationOperations.access` | ui 执行器（读取和 `endLease` 都在执行器上） | 单线程执行器 | 正确。靠"只有执行器会调用"，应在字段上注一句 |
| `WorkerConnection` | Shizuku 回调线程、主线程执行器、管理线程 | `@Volatile` 加对象锁；`recoveryNoticePending` 的每次访问都在锁内 | 正确；锁内回调见第 1.4 条 |
| `GatewayService` | 主线程、管理单线程池、停止线程 | `lifecycleGate`、`@Volatile` | 正确。`pendingDetach` 只在停止线程上访问 |

---

## 5. 总体评价：新维护者要碰几个文件、容易踩什么坑

**场景一：关闭后台屏时多处理一种任务。** 要碰的地方：
- 设备端 4 个文件：`DisplayTasks.kt`（分类、处置时初始化的 JSON 数组、处理分支）、`ActivityLaunch.kt`（如果这类任务要在启动时识别）、`TargetManagement.kt`（失败回执、`destroyed` 在 `attachTaskDisposition` 和 `taskReleaseFailureReceipt` 两处被覆写）、`SessionExpiry.kt`（自动跟随分类）；
- 主机端 1 个文件：`app.py` 的 `task_disposition_summary` 类别元组和提示；
- 契约：`wire-contract.json` 加两端的契约测试，可能还有 `reason-codes.json`；
- 指引：`displays.md`。

合计 6 个源文件，加契约和指引。**最容易踩的坑**：主机端 `app.py:286` 用 `disposition[category + "Tasks"]` 硬取键。设备端如果忘了在 `releaseDisplayTasks` 的初始 JSON（`DisplayTasks.kt:80-91`）里加上新数组，或者某条提前返回的路径没有带上它，主机端就会直接 `KeyError`。第二个坑：在 `open` 之外的地方登记任务，必须在资源占位期间做（第 1.5 条）。做完第 2.2 条后，"多一种任务"大多只需要加一个来源标签，这个场景会简单得多。

**场景二：适配新的 Android 版本。** 要碰 `HiddenApi.kt` 加 18 个直接做反射的文件，没有清单可查。**最容易踩的坑**：
- 失败统一报 `workerFailure`，加上 Java 异常原文，看不出是哪条命令依赖了哪个接口；
- `HiddenApi.captureDisplay` 用 `methods.single { name == "captureDisplay" }`，系统一旦加了重载就会抛 `IllegalArgumentException`；
- `ActivityTasks.kt:63-74` 按名字读 `TaskInfo` 的隐藏字段，改名后只会在运行时失败；
- `startActivityAsUser` 的 12 参数签名、`getTasks` 的 4 参数签名是最常见的变动点。

第 1.1 条的清单就是为这个场景准备的。
