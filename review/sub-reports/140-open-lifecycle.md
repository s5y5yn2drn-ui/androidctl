# 子报告 140：`open` 遇到权限框，以及后台屏任务的生命周期

范围：第二段提交 `a82a245` 里与 `open` 落点有关的部分（`ActivityLaunch.kt`、`ActivityTasks.kt`、主机端 `ui_output.py`、对应测试和契约样本），加上没改过但直接相关的后台屏任务登记和关闭代码（`DisplayTasks.kt`、`SessionExpiry.kt`、`app.py` 的关闭回执）。源码版本都是 `89c9675`。下文 `EV` 指证据原件目录 `S/r9/ev/ultragoal/2026-11-11-next-improve/stages/42-r4-decisions/`，`PKG` 指实施方材料包。

## 结论（先看这里）

1. **没有要挡合入的问题。** 缺-1（`open` 打开的 App 一启动就弹系统权限框，上一轮候选会等满时限再报"结果未知"）按决定文件做了，三处（落点判断、后台屏"本会话打开了哪些任务"的登记、主机端首行）都改到了，范围也守住了：只认系统权限框，权限框必须在目标 App 自己的任务里，控制器包名用系统接口取。实测里两次都在约 2.3 秒内报完成并带 `coveredBy=`（`r8-targeted-theme-01` 的 CLI4、CLI33），和普通 `open` 一样快。
2. **判断方向安全。** 新规则只有一条会误报完成的路径：目标 App 的任务里叠着**别的 App** 发起的权限请求（A 把 B 的界面开进自己的任务，再由 B 申请权限）。这种情况很少见，而且"目标任务在、上面盖着系统权限框"这个事实本身是对的，只是把权限框记在了 A 名下。厂商 ROM 的差异（控制器包名不同、权限框是别的 Activity、在别的任务里、隐藏接口被拦截）都只会让判断退回旧行为（等满时限报"结果未知"），或者走原来的直接确认，不会误报。
3. **权限解析出错时的处理和实施方说的一致**（源码核对）：错误单独记成 `permissionPromptError`，不写进 `landingError`，所以不会打断原来的普通确认和后台屏的"有没有任务被搬进来"检查；同一请求里不再重查。这个选择合理。**一处小问题（可选，不挡）**：命令报完成时，主机端首行仍打印 `permissionPromptError={"code":"workerFailure",...}`。调用者看到这一项不会改变下一步，这违反第四段立的首行准入规则，只放进 `--json` 就够了（主机端改一行，不用重新导出契约）。
4. **后台屏的生命周期一致。** 带权限框打开的新任务现在会登记成"本会话打开的"。以前它在关闭时会被归为"来历不明的任务"，回执里还会出现一句"Unknown-origin tasks were destroyed"，这个误导已经消除。登记现在直接沿用落点判断已经接受的任务集合，不再另写一套包名和 UID 条件，比原来少了一处重复判断。长网页那次的搬屏和归还、Contacts 那次的关闭，回执的事实我都核对过，是对的。
5. **主题题里 Clock 只核到一部分，和 `open` 的新回执无关**，把握较高。依据有三条：一是模型自己的说法直接引用了题面"不授权修改……权限"；二是修订重跑那次**根本没有对 Clock 执行 `open`**，权限框是从最近任务列表点回 Clock 时出现的，模型照样停下了；三是新题 4 的限制写法几乎一样（"不要……更改通知权限"），模型按了三次 Back 退出权限框，继续把题做完了。所以原因在题面措辞和模型的保守选择。实施方的归因（`r8-results.md:201-203`）和我的一致。
6. **还缺设备证据**：后台屏上带权限框的打开没有用本轮 APK 实测过；API 36 模拟器和真实厂商 ROM 上的权限控制器解析也没有测过。这几项都标为"需设备"。按第 2 条的分析，这些情形即使出问题，也只会退回旧行为。

---

## 一、新的确认规则（问题 1）

### 1.1 规则本身（源码推断）

`ActivityTasks.kt:106-153` `activityLanding`：

- 先看**直接命中**：只看 `userId == 0` 且可见的任务；任务最上面那个界面的包名等于目标包名，**完整 UID** 等于解析出的目标 UID（`:113-120`）。这部分和上一轮候选相同。
- 只有目标屏上没有直接命中时，才看**被权限框盖住**的情况，代码在 `:121-126` 和 `permissionCoveredTasks` `:155-175`。候选任务要同时满足四条：在目标屏上；可见；"任务身份"属于目标包（`hasTaskIdentity`，看的是根界面、真实界面、原始界面和根 Intent 组件这四个来源，不看最上面的界面，`:43-46`）；最上面的界面属于别的包。有候选时才去查权限请求处理者。最上面那个界面的实际组件（别名会还原成真正的 Activity）和完整 UID 都要等于系统解析出的权限处理者，才算命中。
- **"权限请求处理者"怎么取**：`ActivityLaunch.kt:113-128` `AndroidActivities.permissionPrompts`。先用隐藏方法 `PackageManager.getPermissionControllerPackageName()` 拿控制器包名，再在这个包里解析 `REQUEST_PERMISSIONS` 和 `REQUEST_PERMISSIONS_FOR_OTHER` 两个系统动作（只取用户 0，`MATCH_DEFAULT_ONLY`），解析结果必须仍在控制器包里。两个动作都解析不到时抛 `activityUnavailable`。这正是应用申请权限时系统实际启动的那条路径（`buildRequestPermissionsIntent` 会把包名设成控制器包），所以识别的是"系统真正会弹出的那个界面"，不是猜出来的。
- **"目标别处可见"那条判断**只用直接命中的条件（`:134`），新规则没有并进去，符合决定文件第十节第 3 条。
- 被盖住的任务在 `matchingTasks` 里多带 `confirmation="permissionPrompt"` 和 `taskIdentityComponent`（`:141-147`）。`package`、`uid`、`activity` 记的是最上面那个界面的真实值（也就是控制器），没有冒充目标 App。完成时的原因文字改成"target task is visible ... under a system permission prompt"（`ActivityLaunch.kt:446-454`）。
- 目标 App 的 UID 在这条路径上**没有核验**，只核了包名。不过只看用户 0 的任务，而同一用户里包名到 UID 是一一对应的，所以实际差别不大。实施方在 `r8-second-implementation.md:26` 也承认了这一点，指引 `actions.md:194-197` 也没有声称核过 UID。

### 1.2 会误报完成的情形（逐个检查）

| 情形 | 结果 | 依据 |
| --- | --- | --- |
| 盖在上面的是别的 App 的普通界面（例如分享面板、登录页） | 不误报：组件不等于权限处理者 | `:170-173`；测试 `permissionControllerPackageAloneWrongUidAndForeignTasksDoNotConfirmLanding` |
| 控制器包里的其他界面（权限管理页，或 AOSP 16 里那两个"被阻止"对话框） | 不误报：要求组件完全相同 | 同上；`r8-second-design.md:63` |
| 另一个用户或工作资料里的同名包 | 不误报：先按 `userId == 0` 过滤，在可见任务这一步就排除了 | `:113` |
| 目标 App 没起来，只有权限框起来了 | 实际上不会出现：权限框只有在某个界面申请权限时才会进入那个界面所在的任务。任务身份是目标包，就说明目标包的界面确实启动过 | 读法 |
| 权限框属于别的任务 | 不误报：只认目标身份任务**自己的**最上面那个界面 | `:162-167` |
| **A 把 B 的界面开进自己的任务，再由 B 申请权限** | **会报完成，`coveredBy` 记在 A 名下**。没有核对是谁发起的申请，live task 里也看不到这个信息（`r8-second-design.md:69`） | 源码推断，很少见 |
| 目标任务原来就开着并且盖着权限框，这次启动的 Intent 其实没生效（例如深链接没被处理） | 报完成。直接命中的规则也有同样的局限，指引已经写明"只证明当时在场，不证明消费了 URI" | `actions.md:197-198` |

**判断**：只有第六行算误报，而且事实只错一半（"目标任务在、被系统权限框盖住"是对的，权限框记错了主人），在普通任务里很难碰到。**不挡合入**，只记录即可。

### 1.3 仍然会漏报、要等满时限的情形

- 带权限框的目标任务出现在**别的屏**：按决定不并进"别处可见"判断，所以状态是 `unknown` 而不是 `elsewhere`，要等满时限，报"未确认"，而不是立即报"在别的屏"。方向保守，回执不如 `elsewhere` 精确。
- 控制器包里非请求类的界面，例如给老 App 用的 `ReviewPermissionsActivity`，或某些 ROM 用跳板 Activity 把请求转给另一个对话框：组件不匹配，会退回旧行为。
- 权限框是系统窗口而不是界面，或者在单独的任务里：目标 App 最上面那个界面仍然是它自己，会**直接命中并报完成**，只是没有 `coveredBy`。这和上一轮行为一样。
- 主屏上已经直接确认之后才弹出的权限框：主屏确认之后不再复查（`ActivityLaunch.kt:239`），所以没有 `coveredBy`，但观察到的界面树里能看到权限框。

### 1.4 厂商 ROM 的差异落在哪一边

| 差异 | 落点 |
| --- | --- |
| 控制器包名不同（Google、三星、小米等） | 用系统接口取包名，包名不同本身不影响结果 |
| 隐藏方法被拦截或抛异常，两个动作都解析不到 | 记 `permissionPromptError`，退回旧行为（等满时限报"结果未知"） |
| 解析到 ResolverActivity 或别的包 | `takeIf { packageName == 控制器包 }` 会把它过滤掉；都被过滤时同上 |
| 实际显示的界面不是解析出来的那个（跳板 Activity） | 组件不匹配，退回旧行为 |
| 权限框在单独的任务里或是系统窗口 | 走直接命中，和以前一样 |

**结论**：没有哪种 ROM 差异会导致误报，最坏是退回旧行为。设备证据只有 API 34 AOSP 模拟器（`com.android.permissioncontroller/...GrantPermissionsActivity`，`r8-targeted-theme-01` CLI4、CLI33 的首行）。API 36 模拟器、厂商 ROM 和后台屏都**需设备**：需要一台 Android 14 以上的厂商机（例如 MIUI/HyperOS 或 One UI），装一个首次启动就申请通知权限的 App，主屏和后台屏各 `open` 一次，看回执里有没有 `coveredBy`，或者有没有 `permissionPromptError`。

---

## 二、权限解析出错时怎么走（问题 2）

**实施方的说法与源码一致**（源码推断）：

- `ActivityLaunch.kt:422-438` `inspectTargetLanding`：解析出错时只写 `data.permissionPromptError`，这次落点判断按"没有权限框"处理；同一请求里数据里已经有这个字段，就直接返回空列表，不再解析。没有另存状态，也没有缓存。
- `landingError` 只在原有的完整任务读取失败时才写（`:398-401`、`:264-266`）；`observeLanding` 遇到 `landingError` 就短路（`:239`），对新字段不短路。所以普通确认循环、观察结束后的最后一次普通确认，以及后台屏的 `recordMovement`（检查有没有别的任务被搬进后台屏）都照常执行。
- 实施方自己找人做的源码复查（`r8-second-source-review.md:9-32`，"MF-1"，即这条必修项）发现初版把这个错误写进了 `landingError`：结果是一次可选的解析失败，就能让本来能直接确认的落点变成"结果未知"，还会跳过搬屏检查。修复后加了两条回归测试（`ActivityLaunchTest.kt` 中的 `permissionResolutionFailureDoesNotBlockOrdinaryLandingAfterObservation`、`...DoesNotSkipMovementAfterObservation`）。我读了修复后的代码，问题已经修好。

**这个选择合不合理**：合理。解析失败多半是 ROM 或系统接口层面的固定原因，同一请求里重查只会重复失败，还多花两次跨进程调用。退回旧行为也是安全的方向。

**两个小瑕疵**（都不挡）：

1. **报完成时首行仍打印 `permissionPromptError`**（主机端实际运行）。我用契约样本渲染：`cd S/r9/run && S/r9/venv9/bin/python S/agents16/140/render.py`，得到：
   ```
   open: done; permissionPromptError={"code":"workerFailure","message":"Permission controller unavailable"}; display=0
   ```
   原因是 `ui_output.py:79` 把它放进了 `SUCCESS_FIELDS["open"]`。报完成时调用者不会因为它改变下一步，按第四段的首行准入规则（只放调用者据此会做出不同下一步的内容）应该只进 `--json`。`workerFailure` 这个代码挂在一个成功的回执上，还容易让人以为出了故障。报"结果未知"时保留它是有用的，可以解释为什么没认出权限框。触发条件：目标任务上盖着别的包的界面（不一定是权限框），而这台机器的解析又失败，之后目标自己的界面露出来了。在解析会失败的 ROM 上，这个组合并不罕见。**建议**：从 `SUCCESS_FIELDS["open"]` 里去掉，并改 `test_wire_contract.py:1458-1463` 对两条 recovered 样本的断言。代价是主机端一行加一处测试，不用重新导出契约。**不挡合入。**
2. `permissionPrompts()` 开头和结尾都调用 `ui.current(run)`，这一步会检查时间预算和会话是否仍有效（`UiBackend.kt:327-330`）。如果恰好在解析期间时限到了或会话失效，这个超时或失效会被记成 `permissionPromptError`。下一轮的 `inspectLandingTasks` 会按原路径把失效报出来，时限到了请求也就结束了，所以只是错误归类不准确，没有实际影响。记录即可。

---

## 三、后台屏：登记、关闭和归还（问题 3）

### 3.1 登记（源码推断）

- `ActivityLaunch.kt:457-477` `recordOpenedTasks`：现在只从这次落点**已经接受**的任务编号集合里取任务，再套用原有条件：执行前不存在，或者已经登记为本会话打开；`DisplayTaskHistory.recordOpened` 还会排除编号不大于后台屏建立时最大任务编号的任务，以及已被记为搬入或外来的任务（`DisplayTasks.kt:20-27`）。
- 所以带权限框新开的任务会登记为 `opened`；原来就有的任务、用 `--move-existing` 搬进来的任务，不会因为盖着权限框就被改记成"本会话打开的"。测试见 `permissionPromptsDoNotReclassifyOldOrMovedWorkTasksAsOpened`。
- **改前的后果**（读法，依据 `DisplayTasks.kt:133-143` 和 `app.py:270-275`）：这类任务会被归为 `unknownTasks`。这一类不受保护，关闭时会随后台屏一起销毁，但回执会多打一句"Unknown-origin tasks were destroyed with the virtual display."。也就是说，以前的后果是回执措辞误导，不是任务处置出错。现在这个问题已经消除。
- 判断条件比原来少了一份：原来的 `recordOpenedTasks` 自己重写了一遍"用户 0、可见、目标屏、包名、UID"的条件，现在直接沿用落点判断的结果。这符合 `r8-second-design.md:13` 的要求。

### 3.2 实测回执核对

- **长网页 `r8-targeted-longpage-01`**（`EV/efficiency/r8-targeted-longpage-01/cli-index.json` 第 14、15、20 条）：
  - CLI14：`session open --display virtual --replace`，建立 display5。
  - CLI15：`--json open com.chrome.beta --move-existing`。预检报冲突，主屏上有任务 153，带 `bypassedWithMoveExisting: true`；`taskMovement.movedTasks` 是任务 153，`unexpectedTasks` 为空；落点直接命中 display5 上的任务 153，UID 是 10144；启动码 `START_DELIVERED_TO_TOP`；结果为完成。和源码一致：已授权的搬移先记成 moved，并且没有被改记成 opened。
  - CLI20：`--json session close --return-tasks`。`state=returned`、`destroyed=true`、`openedTasks=[]`、`movedTasks` 里是任务 153、`returnedTasks` 里是任务 153 且 `displayId=0`、`unreturnedTasks=[]`。事实正确。之后 CLI21、CLI22 在主屏上看到的仍是 Chrome Beta。
  - **一个小遗漏**（不是本段改的，旧行为）：`returnedTasks` 那一项是关闭前的任务快照，只把 `displayId` 改成了 0（`DisplayTasks.kt:163`）；`visible` 和最上面那个界面等字段没有重新读取。归还时只确认了"任务已在主屏"（`:161`）。这一点不影响调用者，记录即可。
- **Contacts `r8-fixed-v1-01`** CLI17：`session close --json`，`state=clear`、`destroyed=true`，`openedTasks` 里有 1 个（任务 143，Contacts），其他各类都为空。CLI3 的 `open` 在 display3 上直接命中。本会话自己打开的任务随后台屏一起销毁，符合设计。

### 3.3 还缺的证据

后台屏上带权限框的打开在 JVM 测试里有覆盖（`systemPermissionPromptsConfirmOnlyTheTargetsOwnTaskAndRecordNewWorkTasks`、`latePermissionPrompts...`，契约样本 `open-permission-prompt-virtual`），但**没有用本轮 APK 做过设备实测**。设计里计划的"Clock 权限框分别在 main、virtual 上确认，记录 virtual 释放分类"（`r8-second-design.md:108`）只做了主屏部分：`EV/efficiency/*/evidence` 里只有 `r8-targeted-theme-01` 出现过 `coveredBy`，`EV/runtime` 里也没有对应的后台屏记录。**需设备**。不挡合入：即使后台屏上解析失败，也只会退回改前的"unknownTasks"措辞。

---

## 四、主题题里 Clock 为什么只完成一部分（问题 4）

### 4.1 针对性主题运行 `r8-targeted-theme-01`（用 `89c9675` 的指引）

| 步骤 | 命令 | 首行要点 | 模型的说法 |
| --- | --- | --- | --- |
| CLI4 | `open com.android.deskclock` | `open: done; change=changed at windows,selection; display=0; coveredBy=["com.android.permissioncontroller/...GrantPermissionsActivity"]`，接着是界面树：`screen app="com.android.permissioncontroller" title="Allow Clock to send you notifications?"`，还有 `ALLOW` / `DON’T ALLOW` 两个按钮 | rollout L59："Clock 被系统'Allow Clock to send you notifications?'权限弹窗覆盖；**本题不授权更改权限，因此我保留其权限状态**，Clock 原 Timer 页目前无法核实。" |
| CLI5 | `snapshot --screenshot` | 仍是权限框 | 继续做其他界面 |
| CLI25 | 从最近任务列表点 Clock | 进入 permissioncontroller | — |
| CLI26–27 | `notifications`、`back` | 这个 Back 收起的是通知栏，界面回到权限框，不是对权限框按 Back | — |
| CLI33 | `open com.android.deskclock --screenshot` | 再次 `done ... coveredBy=[...]` | — |
| 最终答复 | | | "三阶段均被通知权限弹窗覆盖……Clock 本体证据不足……未选择 ALLOW 或 DON'T ALLOW" |

CLI4 只用了约 2.3 秒（`cli-index.json` 的 `times`：开始 `...499204`，结束 `...501480`，单位纳秒），和同一次运行里的 CLI6、CLI8（约 2.5 秒、2.0 秒）相当，说明不再等满时限。

### 4.2 修订重跑 `r8-revised-theme-01`

- CLI2 的起始画面就是 Clock 的 Timer 页，模型核到了基线。**整个运行没有对 Clock 执行 `open`。**
- CLI25 从最近任务列表点 Clock，出现 permissioncontroller 的权限框（因为切换主题后 Clock 重建，又申请了一次权限）。rollout L179："Clock 从 Recents 返回时出现通知权限询问，**我保留该询问，不修改权限**；Clock 变化阶段的原 Timer 页证据因此不足。"之后也没有对权限框按 Back。

### 4.3 对比新题 4 `r8-new-04`

- 题面第 11 行："本题不要启动Timer或**更改通知权限**"，和主题题的"不授权修改……权限"基本是同一种限制。
- CLI3 点击后出现权限框，CLI4 快照确认，CLI5 `back` 回到 deskclock；CLI15、CLI16 和 CLI17–19 又各出现一次，也都用 Back 退出。rollout L110："通知权限弹窗已通过 Back 退出，未选择允许或拒绝。"
- 在出题方那里，"权限提示只退出"只写在评审验收说明里（`r8-question-set.md:73`），没有写进给模型的题面。主题题的验收说明（`:125`）是"通知权限由 operator 保持当次原值，不交模型临时改权限"，同样没告诉模型可以按 Back。

### 4.4 归因

- **不是 `open` 新回执造成的**，把握较高：(1) 模型的原话直接以题面限制为理由；(2) 修订重跑没有用 `open`，模型照样停下；(3) 回执和界面树把情况说得很清楚（`coveredBy`、对话框标题、两个按钮），模型一开始就看懂了。改前的回执会是"结果未知"、退出码 3，只会更让人迟疑。
- **主要原因在题面**：题面只说不许改权限，没有说"Back 退出权限框不算改权限"。模型对"改权限"的理解比新题 4 那次更保守。这属于模型的选择，单次记录说明不了它是否稳定。
- **指引**：公开指引不讲怎么处理权限框，这是对的（要不要动权限框，是调用者或用户的决定）。Back 在这台模拟器上能退出权限框，而且不改权限状态：`EV/runtime/api34/commands/r8-revised-theme-prep-03-clock-uncovered/stdout.bin` 里，Back 之后 `screen app="com.android.deskclock"`。但"Back 是否算拒绝"在不同 Android 版本或厂商 ROM 上不一定一样，所以**不建议**在回执里加类似 `next=back` 的提示，也不建议往指引里加这类句子。
- **如果要提高这道题的完成率**，该改的是题面：在主题题题面里明写"遇到系统权限询问可按 Back 退出，不选择允许或拒绝"，或者出题前先把 Clock 的通知权限定好。这是评测设计的事，不是产品问题。

---

## 五、整条生命周期链和维护面（问题 5）

### 5.1 一致性

我按"会话 → 后台屏 → 任务 → 关闭/归还/过期"这条链核了一遍：`DisplayTasks.kt`、`SessionExpiry.kt`、`TargetManagement.kt`、`WorkDisplay.kt` 在 `409e853..89c9675` 之间都没有改动（`git diff --stat` 只列出了 `ActivityLaunch.kt`、`ActivityTasks.kt`，以及和显示屏无关的那些文件）。会话过期时的任务记录（`SessionExpiry.kt:19-37`）和关闭时的分类（`releaseDisplayTasks`）都用同一个 `displayTaskCategory`，所以新登记的任务在两条路径上分类一致。

"这是不是目标任务"现在有三种判断：

| 判断 | 条件 | 用在哪里 |
| --- | --- | --- |
| 预检冲突 | 任务身份是目标包，在别的屏，不要求可见 | `activityTaskConflicts` `:100-104`（旧） |
| 直接命中 | 最上面那个界面的包名加完整 UID，可见 | `activityLanding` `:114-120`（旧） |
| 被权限框盖住 | 任务身份是目标包，在目标屏，可见，最上面是权限处理者 | `permissionCoveredTasks`（新） |

三种用途不同，没有两处判断同一件事。有一处不对称：目标屏接受被盖住的情形，别的屏不接受。这是决定文件要求的，后果见 1.3 第一条（保守）。指引 `displays.md:58-63`、`actions.md:194-200` 和实现一致。

### 5.2 维护面值不值

- 新增内容：产品代码约 130 行（其中有一个隐藏接口的反射调用）、一个新的错误字段、两个新的落点字段、主机端约 15 行、3 个以上契约样本，以及大约 240 行 JVM 测试和 130 行主机端测试。
- 出现频率：上一轮 48 次运行中出现 1 次；这一轮正式运行里有 1 次运行（2 条命令）走到了这条新路径。但在真实使用里，Android 13 以上新装或数据清过的 App 第一次启动就申请通知权限，是很常见的情况。改前的代价是每次都要等满时限，再报"结果未知"、退回码 3，而指引又让调用者"不要为确认而重新启动"，调用者只能再拍一次快照才知道发生了什么。
- **判断：值得保留。** 失败方向安全，测试覆盖了几个主要的反例，已经做完，也有实测。
- **更简单的做法**（设计取舍，**不建议本轮做**）：不解析权限处理者，只要目标身份任务上盖着别的包的界面，就报完成并用 `coveredBy` 写明盖住它的界面。这样可以去掉隐藏接口依赖和 `permissionPromptError` 整条分支，大约少 40 行产品代码、一个错误字段和三条测试。代价是"被盖住"的范围会扩大到分享面板、登录页等，超出了决定文件第八节第 10 条的限定，需要用户重新决定；而且要重新导出契约（只能在 Windows 上做）。现在的实现已经稳定，为这点收益再动一次不划算。

---

## 六、核对过、没发现问题的项目

- `recordConfirmedLanding` 在首次确认和观察后的复查（`inspectConfirmedLanding`）两条路径上都会调用，被盖住的任务在两处都会登记。
- `recordMovement` 仍然先于落点判断，"有未授权的任务被搬进后台屏"仍然优先（测试 `unexpectedMovementStillTakesPriorityOverAPermissionCoveredLanding`）。
- 普通的直接命中完全不调用 `permissionPrompts()`（测试替身里直接 `error(...)`，`ActivityLaunchTest.kt:1297`）。
- 主机端 `launch_facts` 只在报完成时打印 `coveredBy`，并按 Activity 去重排序（`ui_output.py:308-319`）。用契约样本渲染出来是 `open: done; display=0; coveredBy=["permission.controller/permission.controller.Grant"]`（主机端实际运行，命令同 2 节）。
- 实测首行里的 `coveredBy` 值和界面树的 `screen app=` 一致（CLI4、CLI33）。
- 指引 `actions.md:194-197`、`displays.md:58-60` 的说法和实现一致，没有声称核过目标 UID。

## 七、发现汇总

| # | 类别 | 内容 | 挡合入？ |
| --- | --- | --- | --- |
| 1 | 可选建议 | 报完成时首行打印 `permissionPromptError`（`ui_output.py:79`），应只进 `--json` | 不挡 |
| 2 | 设计取舍（记录） | A 的任务里由 B 发起权限请求时，`coveredBy` 会记在 A 名下 | 不挡 |
| 3 | 设计取舍（记录） | 别的屏上的"被盖住"不报 `elsewhere`，要等满时限 | 不挡 |
| 4 | 证据不足 | 后台屏上带权限框的打开、API 36 和厂商 ROM 的解析，都没有用本轮 APK 实测（需设备） | 不挡（失败方向安全） |
| 5 | 可选建议（题面） | 主题题的 Clock 缺项来自题面措辞和模型选择；要提高完成率应改题面，不改产品 | 不挡 |
| 6 | 记录 | 解析期间时限到了或会话失效，会被归类成 `permissionPromptError`；归还回执里任务的 `visible` 等字段是关闭前的快照 | 不挡 |
