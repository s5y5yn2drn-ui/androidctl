# 161：关闭后台屏默认归还（close / replace / takeover）与失败一致性

## 1. 一句话结论

**没有合入前必须处理的问题。** 裁决第 13 条和第九节第 4 条在设备端、主机端、指引和 docs 里都做到了。三处入口共用同一段释放逻辑，归还在租约失效**之前**做，失败时保留会话和屏。三次真机正路径的原始记录与回执一致。最要紧的两点都属于合入后：
(1) 归还是"按组件重新启动 App"，不是按任务编号搬动，所以有"多压一页／带到别的任务"的代价。指引已经写明，但真机只验证过单页、singleTop 或 singleTask 的任务（161-4）；
(2) 部分失败时，回执里的 `unreturnedTasks`（没归还成的任务）里会混进"启动已发出、只是没确认"的任务。这时主屏前台可能已经变了，回执的原因却写 "were not returned"（161-1）。

## 2. 核了什么、怎么核的

- 逐行读了当前（`69ce112`）的 `DisplayTasks.kt`、`Sessions.kt`、`SessionExpiry.kt`、`TargetManagement.kt`、`ActivityLaunch.kt`（440-500 行）、`ActivityTasks.kt`、`DisplayTarget.kt`、`AutomationCleanup.kt`、`UiBackend.kt`（48-57、600-680 行）、主机端 `app.py`（55-63、205-300、870-948 行），以及 `git show 539d883` 的全部源码差量。
- 读了 JVM 测试 `DisplayTasksTest.kt` 全部用例，`SessionsTest.kt` 只看了用例名。跑了主机测试 `test_display.py` 和 `test_connection_lifecycle.py`：67 个全部通过。
- 实际运行了 `session close/open/takeover --help`。把真机回执原文喂给当前的 `render_summary`（主机端把回执转成文字的函数），看文字输出。
- 原始记录：`runtime/api34/commands/r9-s05-041..056`、`069`、`070`；`r9-longpage-verify-002/003`；正式运行 `r9-fixed-v1-01` 和 `r9-longpage-01` 的全部 CLI 记录和题面。
- 残留检查：在 prod 和 docs 两个仓里 grep 了 `return-tasks`、`returnTasks`、`externalTasks`、四类旧名、`blocked`、`recordOpened`。

## 3. 三个入口的顺序（读源码确认）

先说两个词。**租约**：会话对设备的占用。**预检**：真正关屏之前的那段检查和归还。

公共部分在 `Sessions.kt`。
- `prepareClose`（177-195 行）和 `prepareChange`（112-144 行）先在锁内做准入，并登记一个 UI 占用。这个占用会挡住到期（`expire` 要求占用表为空，335 行），也会挡住并发的 takeover 和 UI 命令（`requireIdle`，159、185 行）。
- 然后在锁外跑预检（`finishPreflight`，197-217 行）。预检跑完回到锁内，核对当前会话仍是原来那个（`current === held`），之后才 `invalidateLease`（让租约失效）。
- 租约失效时调用 `clearLeaseUi`，也就是 `UiBackend.clear`（602-614 行）。它把销屏排进 UI 执行线程。

各入口：
- **close**：准入 → 预检里 `release(held)`（`TargetManagement.kt:40-44`、`24-37`）：先查任务（`DisplayTasks.kt:84-93`），再分组（94-99），再逐个归还（102、137-156）→ 回到锁内，让租约失效，销屏排队 → `closeSession` 在执行线程里重试清理并出回执（230-265）→ 用 `attachTaskDisposition` 把清理状态写进 `destroyed` 字段（296-308）。
- **replace 和 takeover**：准入 → 预检按这个顺序走（`TargetManagement.kt:94-100`）：预检新屏（`stream.preflight`）→ 给新租约记初始任务水位（`initializeTaskHistory`）→ `release(held)` 查询并归还旧屏任务 → 让旧租约失效、旧屏销毁排队 → 执行线程里 `changeTarget` 建新屏并发布（131-160）。
- 所以三处都是"**先归还、后失效、再销屏**"。JVM 用例 `closeReplaceAndTakeoverReturnTasksBeforeInvalidatingTheCurrentLease` 在归还回调里断言了原租约仍是当前的（`DisplayTasksTest.kt:218-274`）。

## 4. 发现

### 确定缺陷

**161-1 回执把"启动已发出、确认没成"的任务也算作"没归还"（合入后）**
- 位置：`DisplayTasks.kt:137-153`。`startOnMain` 返回成功码以后，如果下一步 `current()` 超时、确认查询失败，或者查到的不是原任务，这个任务都会进 `unreturnedTasks`，原因统一写 "Some tasks were not returned"（103 行）。
- 后果：任务其实可能已经到了主屏前台；多任务时也可能是同一 App 的另一个任务被带到了前台。调用者看到"没归还"，可能告诉用户 App 还在后台屏，实际上主屏前台已经变了。这一条目里也不带启动码，看不出启动是否已经发出。
- 概率：低。要么请求时间刚好在启动之后耗尽，要么确认查询失败，要么同一个 App 有多个任务。
- 后果有多重：重试 close 会重新查任务，已经离开后台屏的任务不会再被处理，所以不会造成更大的错。
- 解决标准：在 `unreturnedTasks` 的条目上区分"启动被拒"和"启动已发出、未确认"（例如带上 `launchCode` 或 `startSent`）。原因文字改成 "not returned or not confirmed"。指引第 91 行同步改。

**161-2 replace 和 takeover 成功时，文字输出整段倒出任务 JSON，和 close 不一致（合入后）**
- 位置：`app.py:226-233`。紧凑摘要只在 `session close` 且结果为 done 时用；`session open --replace` 和 `session takeover` 成功时，`taskDisposition=` 后面是原样 JSON。我把真机回执 `r9-s05-055` 喂给当前代码确认了：每个任务约 700 字节，归还前后各列一次。
- 这个分支在改动前就有。但原来有任务时默认会被拒绝，现在默认就走归还，所以这个分支从少见变成了常见。
- 解决标准：三个入口共用 `task_disposition_summary`。

### 设计取舍

**161-3 归还方式是"按组件重新启动"，不是"按任务编号搬动"**
- 源码 `DisplayTasks.kt:159-171`：从 `baseIntentComponent`、`origActivity`、`realActivity`、`baseActivity` 里取第一个非空的，用 `FLAG_ACTIVITY_NEW_TASK` 加 `setLaunchDisplayId(0)` 重新启动；之后按原 taskId 和 userId 确认它在 display 0 上（145 行）。不重试（同文件 193 行的测试守着这一点）。
- 代价有四个，指引 `displays.md:88-91` 都写了：
  - 新 Intent 和原任务根 Intent 不同（原来是 MAIN/LAUNCHER，现在只有组件），对 standard 启动模式的根活动可能多压一页；
  - 同一个 App 有多个任务时，可能把别的任务带到前台，于是确认失败；
  - 未导出的入口启动不了；
  - 失败后每次重试都会再启动一次，副作用会重复。这种情况下真正的出路只有 `--discard-tasks`（不归还，直接销屏），或者让用户自己处理。
- 好处：复用原有的启动通道，不引入新的隐藏接口。
- 我的倾向：本批保持不动。合入后可以调查 `startActivityFromRecents(taskId, options)` 这类按编号恢复的接口，先确认壳权限（shell 身份）是否持有相应权限。若可行，能同时去掉"压页"和"搬错任务"两个代价。这一点我没核，只是线索。

**161-4 真机只验证过"单页、启动模式为 singleTop 或 singleTask"的任务（见下面"证据不足"）**

**161-5 到期记录里沿用 `rescueTasks` 这个名字**
- `SessionExpiry.kt:27-31` 已经从四类改成两组，带 `source` 字段（测试 `DisplayTasksTest.kt:308-344` 守着）。
- 问题是：到期时这些任务是随屏销毁的，没有被救回。组名 rescue 字面意思是"要救回的"，和"默认归还"放在一起，容易被读成"已经救回了"。错误文字里没有一句"not returned"。
- 指引 `displays.md:98-103` 写了到期不归还。首页 `SKILL.md:31` 只说 "destroy it"，"it" 指的是屏。
- 代价：用户手动搬进来的任务（例如带原有 5 个标签页的 Chrome）在 30 分钟空闲到期后随屏消失，调用者可能误报"已归还"。
- 倾向：在到期描述里加半句 "rescue tasks were destroyed without return"，或在 SKILL 那一行加"包括搬来的任务"。成本很低，合入前后都可以做。

### 证据不足

**161-4 "归还后 App 停在原处"没有在多页的 standard 任务上验证过**
- 真机三次归还的都是 Contacts task195：`r9-s05-043` 里 `launchMode=1`，`046/051/056` 里 `sz=1`。另外两次是 Chrome task193 和 task209，ChromeTabbedActivity 是 singleTask，`070` 和 `longpage-verify-002` 里 `sz=1`。
- 这几次都碰不到"多压一页"。按我对 AOSP 启动逻辑的理解，根 Intent 不同、根活动是 standard 时会在顶上再加一个实例。这一点没有本地源码可以核，只是推断。
- 最小验证：在 virtual 上 `open --move-existing` 一个停在二级页的 standard 根 App（例如设置里的子页，或 Contacts 的详情页，前提是它的任务栈大于 1）→ `session close` → 用 `dumpsys activity activities` 看该任务的 `sz` 和顶部活动。
  - 如果 `sz` 不变：指引第 88 行可以弱化。
  - 如果 `sz` 加一：说明指引写对了，可以考虑 161-3 的替代接口。

**161-6 故障分支只有 JVM 测试，没有真机复现**
- JVM 覆盖：查询失败、部分归还（区分已确认部分和未尝试部分）、启动被拒或返回码 1、查询与归还过程中设备端 release 或 revoke（`DisplayTasksTest.kt:132-191`、`193-216`、`276-306`、`346-379`）。我读过这些用例，断言与源码一致。
- 没覆盖的是 `TargetManagement.execute` 的外层 catch（49-61 行）。它负责：预检里归还成功后，`budget.check()` 超时或 `sessionChanged` 时出 FAILED 还是 NOT_SENT，以及回执里 `destroyed` 和 `target` 怎么填。JVM 测试里没有用 virtual 目标走这条接线的用例：grep 结果显示 `DisplayTargetTest` 里没有 `taskDisposition`。
- 我读源码推演的结果是对的：有已归还的任务就出 FAILED，没有就出 NOT_SENT；会话已结束时原因改写为 "original session ended"。
- 缺口不算要紧，原因有两个：这些分支的事实来自同一组函数，而且最坏情况是回执偏保守（报 FAILED，实际上已经归还）。值得在合入后的真机验证里补一条：让 `unexported` 入口或二号同包任务造成部分失败，核回执、保屏和重试行为。

### 可选建议

- **161-7**：`--discard-tasks` 的帮助文字（`app.py:60-61`）是 "Allow destruction of the old virtual display and its tasks"。在默认归还以后，这句话读起来像"不带它就不销屏"。建议改成 "Skip returning moved/foreign tasks and destroy them with the old virtual display, even when task inspection fails"。另外 `session open --help` 和 `session takeover --help` 的正文没提默认归还，只有 close 提了。
- **161-8**：takeover 会把**被接管会话**搬来的任务带到主屏最前面（裁决第九节第 4 条特别提醒过）。`displays.md:74` 和 `SKILL.md:28` 只把 takeover 列进了会归还的命令，没点明"会把原会话的任务带到你的主屏前台"。可以加半句。
- **161-9**：close 成功的首行原因是 "Session ended; UI cleanup confirmed"，摘要里有 `returnedTasks=1`，但没写"主屏前台已变"。longpage 那次模型照样读懂了，所以不改也行。

## 5. 失败分支逐个核（读源码确认，没有真机复现）

| 分支 | 会话和屏 | 已归还的任务 | 回执 | 重试会怎样 |
|---|---|---|---|---|
| (a) 查询失败，不带 discard | 保留（异常在失效之前抛出，`DisplayTasks.kt:84-93`） | 无 | NOT_SENT，state=inspectionFailed，带 inspectionError，有剩余空闲秒数（`TargetManagement.kt:316-320`）；主机端提示用 `--discard-tasks`（`app.py:252-256`） | 同样失败，直到用 discard |
| (a') 查询失败，带 discard | 照常销毁 | 无 | state=discard，带 inspectionError | — |
| (b) 部分失败 | 保留 | 已确认的那部分在主屏 display0，回执的 `returnedTasks` 里列出 | FAILED，state=partial，列出 returned、当前失败的任务和 notAttempted（未尝试）的任务 | 重新查询，只处理还在后台屏上的；同一原因会再次失败（见 161-3） |
| (c) 归还途中设备端 release 或 revoke | 屏被这次 release 或 revoke 销毁 | 已确认的那部分在主屏 | FAILED，target=null，原因改写为 "original session ended…"，`destroyed` 取实际清理状态（`TargetManagement.kt:322-328`；测试 `:346-379`） | 没有会话了 |
| (c') 并发 takeover 或到期 | 被 UI 占用挡住：takeover 返回 busy，到期不会触发（`Sessions.kt:159`、`335`） | — | — | — |
| (d) 归还成功，销屏失败 | 会话已结束，屏未确认销毁 | 在主屏 | close：done 加 uiCleanup，退出码 3，`destroyed=false`。replace/takeover：建新屏前 `requireCleanUi` 失败，FAILED，target=null | 按指引重试 close 清理；用户需要用 Stop |
| (e) 带 discard | 照常查询并分组，不归还，直接销毁 | 无 | state=discard | — |
| replace/takeover 建新屏失败 | 旧会话已结束，新会话没发布 | 在主屏 | FAILED，target=null，带 taskDisposition | 调用者手里**没有会话**（指引 `displays.md:34-35` 写明"不恢复"）；归还失败时调用者手里仍是**旧**会话 |

## 6. 正式运行（读原始记录确认）

- `r9-fixed-v1-01`：模型在 virtual 上新开 Contacts（task199，不是搬来的）。close 回执原文：`state=clear, destroyed=true, rescueTasks=[], disposableTasks=[199…]`，没有触发归还。这与实施方 `r9-results.md:35` 的写法一致。
- `r9-longpage-01`：`open com.chrome.beta --move-existing` 把 task209 搬到 VD3。close 回执为 `state=returned, destroyed=true, source=moved`，returned 是 209 到 displayId 0，unreturned 和 disposable 都为空。随后模型在主屏 open 和 snapshot 时看到 Chrome 的文章页。`r9-longpage-verify-002` 里 display0 的最上层是 #209，`sz=1`；`verify-003` 显示只剩一个物理屏。这些与 `r9-results.md:178` 一致。
- 模型的动作都是题面要求的（题面明确授权了归还）。没看到因为默认归还而多做或少做的事。

## 7. 实施方说法与事实不一致的地方

没有发现。`r9-fifth-implementation.md:27` 自己承认查询失败和部分归还只有受控测试，没有真机复现，这与原始记录相符。"三个入口都把 Contacts 带到主屏前台"在 `r9-s05-045/046`、`050/051`、`055/056` 里逐一核到了。

## 8. 核过没问题的

- 两端删掉了 `--return-tasks`、`returnTasks`、`CHECK/blocked`、`externalTasks`（包括 `reason-codes.json`）、`opened` 账本、`recordOpenedTasks` 及它的调用点和两行移除。prod 和 docs 里只剩一条拒绝旧参数的测试（`test_display.py:136-141`），以及 docs `development.md:61` 的"删除入口"记录。`movedTasks` 只出现在 open 的 `taskMovement` 里，那是另一个字段。
- `--help` 实际输出：三个命令都只剩 `--discard-tasks`，close 正文说明了默认归还。
- 两组分类和 `source` 字段：`DisplayTasks.kt:107-127`；userId≠0 的任务归入 disposable，指引第 80 行已说明。
- 维甲-7 相关：删掉 `activityLaunchFlags` 以后，`activityMoveExisting` 的参数校验仍然保留（`ActivityIntent.kt:31`、`ActivityLaunch.kt:351`）；`WorkerConnection` 的 `changed()` 已经移到锁外。
- 开屏时"有冲突就拒绝，除非 `--move-existing`"、意外搬入报 `unexpectedTaskMove`、权限框落点判断，这三处都没动（`ActivityLaunch.kt:440-500`）。
- 契约样例里有 `rescueTasks`、`partial`、`inspectionFailed`（`wire-contract.json:5642-5897`）。
- docs `reference/ui.md:152-160` 和 `connection.md:72` 已经改成两组和默认归还。

## 9. 没核到的

- 没核 AOSP 源码，所以"不同 Intent 会压页""按编号恢复的接口加壳权限"两点只是推断。
- 没核 UI 执行线程是否为单线程。我假设 `ui.clear` 排进去的销屏一定在 `changeTarget` 之前执行；真机 `050` 和 `055` 的 `destroyed=true` 是旁证。
- 没核 WorkDisplay 的 `stream.preflight()` 会不会在 release 失败时留下资源。
- `SessionsTest.kt` 和 `test_connection_lifecycle.py` 只看了用例名，并跑通了测试，没有逐条读断言。
