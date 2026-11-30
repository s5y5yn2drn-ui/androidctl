# 169：第十轮第一稿事实核对

核对对象：`/home/user/androidctl/review/androidctl-r10-candidate-review-69ce112.md`（下称"第一稿"）。依据都回到第一手材料：产品仓 `69ce112`（`$S/r10/prod`）、docs 仓 `fa2f130`、两轮运行原件（`cli-index.json`、`native-metrics.json`、`native.rollout.jsonl`、`child.stdout`、快照文件）、`runtime/` 下的针对性记录、决定文件原文。脚本都在 `$S/agents20/tmp-169/`，用 `python3 -I` 跑。`$S` = `/tmp/claude-0/-home-user-androidctl/89958852-96e0-588b-9740-adf34ce1e474/scratchpad`。

## 1. 一句话结论

**第一稿的事实基本可靠，没有会改变结论的错误。** §1.2 和附录三的数字我从原件重算后每一格都对得上；十缺-3、十缺-4 的触发路径读源码成立；主机测试实跑确实是 2,137 项通过、21 项跳过。要改的有：

- **一处引用错**：§1.1 五和问-6 A 写"按决定文件第七节第 3 条走：拆提交、推私有分支、做真机"。第七节第 3 条原文是"第十轮之后怎么收不预先约定"，拆提交那几件事是**第 4 条**（169-1）。
- **一处口径说法不对**：§2.5 说补读 110 和 113 的差别是"命令归类的细节"。我逐条查了，差的 3 条正好是长网页题题面要求的 3 次 `snapshot --cached --raw`。按上一轮口径（不算 `--cached`），这一轮是 32/352 = 9.1%，不是 35/352（169-2）。
- **几处转述比原件说得满**：铁路第 26 条之后接的是 `wait`，不是补读；主题题两次结果未知之后接的是 `recents` 和 `open`，不是"先读"；Maps 事后 01:22:49 那次读取地点卡已经完整，但 `Can't connect` 提示**还在**，到 01:24:09 才没了；上一轮"4 次里 2 次报已变化"有 1 次来自装了 3 秒试验补丁的试验运行（169-3 到 169-6）。
- 另外有几处小数字和交叉引用要顺手改（见第 3 节表格）。

## 2. 核了什么、怎么核的

- **数字**：自己写脚本读两轮 38 个运行目录。命令数是 `cli-index.json` 的条数；"非零"是 `childExit != 0`；"结果未知"是 `childExit == 3`；未缓存 token = `turn_token_usage` 里 `input_tokens − cached_input_tokens + output_tokens`；耗时取 `wall_seconds`。补读的数法：退出码 0 的改界面命令（不含 snapshot、screenshot、status、help、wait、find、apps、session），下一条正好是 `snapshot`。首行长度：取 `child.stdout` 第一行，把 `snapshotPath="…"`、`imagePath="…"` 换成占位，再取中位数（这是 163 的口径，我用自己的脚本重做了一遍）。题目对应关系：从两轮的 rollout 里找到题面的"业务："段，逐字比较（上一轮没有 `prompt.md`，题面在 rollout 第一次读题命令的输出里）。代码行数：用 `git show <版本>:<文件>` 按目录加总。
- **源码**：第一稿 §1.1、§2、§3、§4 里所有带 `文件:行号` 的地方，我都在 `69ce112` 上打开核了行号和内容；十缺-3、十缺-4 自己顺着调用链读了一遍，并和 `89c9675` 对照。
- **原始记录**：Maps 路线题 7 条命令和 `runtime/api361-u35/` 下的就绪读取、日志；天气题第 9 到 13 条和对应快照；六道网页题的进站命令和 7 次补发；Feeder 菜单；默认归还三处记录和剪贴板记录；主题题、铁路题、GOV.UK、Feeder 的非零命令；16 次运行各读了哪些指引文件。
- **实跑**：在 `$S/r10/run` 跑了全部主机测试，跑了 `fill --help` 和 `session close --return-tasks`。
- **决定文件**：读了全文，核了第一稿每一处"第几节第几条"。

## 3. 核对表

### 3.1 不准确或错误的（重点）

| 编号 | 第一稿的说法（位置） | 结果 | 第一手依据 | 建议怎么改 |
| --- | --- | --- | --- | --- |
| 169-1 | "按第九轮决定文件**第七节第 3 条**往下走：拆提交、推私有分支、做真机"（§1.1 五；问-6 A 同） | **错误** | `androidctl-r9-decisions.md:132` 第 3 条："第十轮之后怎么收不预先约定，到时用户看着定"。拆提交、推私有分支、做真机是 `:133` **第 4 条** | 两处都改成"第七节第 4 条" |
| 169-2 | "上一轮数的 110，这一轮按同一口径重数 113，差 3 条是命令归类的细节"（§2.5）；§1.2 补读占比 113/679 vs 35/352 | **不准确** | 我数出 113/679 和 35/352，和第一稿一样。但多出来的 3 条正好是 `r8-targeted-longpage-01` 第 11、15、18 条之后的 `snapshot --cached --raw`；这一轮 `r9-longpage-01` 第 9、13、15 条之后也有同样 3 次。去掉 `--cached`：上一轮 110/679 = 16.2%（正好是上一轮的数），这一轮 32/352 = 9.1%。`--cached` 不重读设备，题面要求读的 | §2.5 改成"差的 3 条是长网页题题面要求的 `snapshot --cached --raw`"。§1.2 两种都行，但要写明口径；建议用不算 `--cached` 的 110 → 32（16.2% → 9.1%），和上一轮的报告对得上 |
| 169-3 | "满足全部前提的点击有 4 次……4 次都报'未稳定'，正文都是旧的，**模型都补读了**"（§3.2） | **不准确** | GitHub 第 5、铁路第 15、Met 第 15 条之后都是 `snapshot`；**铁路第 26 条之后是 `wait --contains "Live Trains Details" --timeout 20s`**（第 27 条，20.1 秒后失败），不是补读。160 自己的第 48 行也写了"铁路第 26 条换成了 `wait`"；它第 67 行说"都是补读"是因为它把 `wait` 也算补读，和第一稿 §0 的定义不同 | 改成"3 次接着补读，1 次（铁路第 26 条）改用 `wait`，等满 20 秒失败" |
| 169-4 | "上一轮同条件 4 次里有 2 次报'已变化'"（§3.2） | **基本属实，少一个限定** | 两次是 `r8-loading-c2-01` 第 3 条和 `r8-new-10` 第 19 条，首行都是 `change=changed`（我核了）。但 `r8-loading-c2-01` 是 3 秒试验补丁的运行，不在候选里 | 加半句"其中 1 次来自 3 秒试验运行"，或改成"上一轮普通运行同条件 3 次里 1 次" |
| 169-5 | 主题题"两次结果未知……模型两次都没有重发，**先读再继续**"（§3.5） | **不准确** | `r9-theme-01` 第 12 条之后是第 13 条 `recents`；第 27 条之后是第 28 条 `open com.android.deskclock --screenshot`。都不是只读命令。164 第 126-127 行写的是"recents，用新窗口的树核结果""open Clock，后续核实恢复" | 改成"两次都没有重发，靠下一条命令带回的界面核了结果" |
| 169-6 | "事后 5 分钟内地点卡恢复完整、**提示消失**"（§3.5 表） | **基本属实，细节有误差** | `verification/r9-formal-c1-prep-01/.androidctl/snapshots/000007-20261130T012249…` 第 6 行仍是 `toast text=["Can't connect","Maps"]`，同时地点卡已有 Tickets、Call、`columns=10`；到 `r9-new02-prep-01/000001-20261130T012409…` 才没有 toast | 改成"约 2 分钟后地点卡恢复完整，约 3 分钟后提示消失"。这反而更支持"连接问题持续了一段时间" |
| 169-7 | "之后 **50 多秒**一直是 'Finding best route...'"（§3.5 表） | **略有夸大** | 第 3 条 `fill` 在运行开始后约 11.6 秒发出，约 13.6 秒结束；第 4、5、6 条的快照（01:19:55、01:20:04、01:20:40）都是 "Finding best route..."；第 7 条 `back` 在约 70 秒。从提交完到最后一次读到约 50 秒，"一直看到"的跨度是 45 秒 | 改成"约 50 秒" |
| 169-8 | "契约样本（约 1,200 行）"（§1.2 段末） | **不准确** | `git diff --numstat 89c9675..HEAD`：`contract/wire-contract.json` 净 −1,068，`contract/` 下其余 −5。产品 −808（设备端 −606，主机端 −202）、测试 −909、指引 −29 都对。总数 −2,815 | 改成"约 1,100 行"（167-11 的"约 1,200"本身也偏大） |
| 169-9 | "全部运行里结果未知的占比 13/679"；"两轮 1,031 条命令里见到 1 次"；"两轮 67 条 `fill`"；"两轮 38 个运行目录"（§1.2、十缺-4、§1.1 四、§2.1） | **口径不统一** | 上一轮 22 个目录共 709 条命令；679 不算 2 次试验（`r8-loading-c1/c2`，30 条）。1,031 = 679 + 352，也不算试验。但 67 条 `fill` = 42 + 25，算了试验里的 4 条（不算是 63）；38 个目录也算了试验。§0 又把"上一轮的运行"定义成"20 次普通运行加 2 次试验" | 统一成一种。最省事：§1.2 写"上一轮 20 次普通运行"；"67 条 `fill`"改成"63 条"，或注明含试验。结论都不变（试验里没有结果未知，也没有预算耗尽、名字变化拒绝） |
| 169-10 | "§2.4 合入后整理第 5 条：指引里补发那一段压缩到四五行；首页补几个半句（**十选-1**）" | **交叉引用不全** | §4.4：压缩补发那一段是**十选-2**；首页半句是十选-1。另外问-1 A、问-4 把十选-1 的半句推荐进收口提交，§2.4 又列在合入后 | 改成"（十选-1、十选-2）"，并注明"十选-1 里收口提交没收的部分" |
| 169-11 | "要给 `FillSequence` 开一个口子，约 50 行产品代码加**四组**测试（`167` 的估计）"（问-2 B） | **转述走样（小）** | 167 第 40 行原话是"大约 50 行生产代码加**几组**测试"。167 里的"四组"（第 110 行）指现有的四组测试夹具，不是估计 | 改成"几组测试" |
| 169-12 | "这一轮要回答的是第九轮决定文件**第七节第 2 条**定下的问题：这一批改动加上整个候选的行为链"（开头第 7 行） | **不准确（小）** | 第七节第 2 条只说"再做一次完整评审（第十轮）"（`:131`）。范围"全部改动加整个候选的行为链"在**第九节第 9 条**（`:188`） | 改成"第七节第 2 条、第九节第 9 条" |
| 169-13 | §1.1 一"**没有发现合入前必须处理的问题**"；同时十缺-1 写"**做真机之前必须改**" | **内部表述不一致** | 决定文件第七节第 4 条和 docs `development.md:49-50`：真机检查在合入之前做。所以"做真机之前必须改"就是"合入前必须改"。十缺-1 只改 docs、不改产品 | §1.1 一改成"产品没有合入前必须处理的问题；docs 真机清单有两句必须在做真机前改掉（十缺-1）"。问-1 C 的代价也要写明它和十缺-1 的"必须"冲突 |
| 169-14 | §1.1 二"没做全的只有一处：第二节第 1 条的测试" | **大体属实，可补一句** | 第 9 条点名的 `successfulPrefix`、`omitted`（基线 `PointerGesture.kt:313`、`:324`）都改成从 0 数了（`git diff` 核过）。但同一对象里的 `number` 仍从 1 数（`PointerGesture.kt:198` `attempted + 1`）。第一稿附录一和十缺-10 已经写了这一点 | 可以不改；想更一致就在 §1.1 二加"另有第 9 条一处残留（十缺-10）" |
| 169-15 | "Maps 路线……`fill` 重写可以排除（走的是普通提交……）（`164`、`158`）"（§3.5） | **转述比 158 满** | 158 第 85 行写的是：这次走的是普通路径（这一点从记录确认）；但只有文字回执，走的是输入法动作还是回车"只是源码推断"，"原始记录不能区分是 App、网络还是'提交了没选中候选地点'导致的"。164 的结论更强 | 结论可以保留，依据改成以 164 为主，并加半句"提交走的是输入法动作还是回车，没有 `--json` 记录（158）" |

### 3.2 核过属实的（合并列出）

**§1.2 对照表和附录三（实测，我自己重算）**

- 同题 10 组的配对：上一轮 `r8-fixed-c1/c2/s1/v1`、`r8-revised-theme-01`、`r8-new-07/08/09/10`、`r8-targeted-longpage-01`，分别对这一轮 `r9-fixed-c1/c2/s1/v1`、`r9-theme-01`、`r9-web-boe/met/weather/rail`、`r9-longpage-01`。"业务："段 9 组逐字相同；长网页只差任务号（153 → 209）和 `session close --return-tasks` → `session close`。`r8-targeted-theme-01` 的业务段和 `r9-theme-01` 也逐字相同（第一稿选了 revised 那次，164 里注明了，可以接受）。
- 附录三每一格都和原件一致：命令 279 → 244，非零 13 → 9，结果未知 8 → 3，未缓存 token 569,370 → 569,544，耗时 3,005.3 → 2,310.5 秒（少 23.1%）。去掉 Maps 是 261 → 237。完成 9 → 9 我没有自己判，只核了它与 164 一致。
- 全体：这一轮 352 条；退出码 0 有 341，1 有 4，2 有 4，3 有 3。上一轮普通运行 679 条、结果未知 13 条（1.91%），这一轮 3/352（0.85%）。
- 首行中位数（不计路径）：结果未知 648 → 420（13 条 → 3 条）；`scroll-until` 找到 269 → 116（25 条 → 9 条）。不去路径时是 817 → 768、448 → 289。最长的非 `--json` 首行是 `r9-longpage-01` 的 `open com.chrome.beta --move-existing --screenshot`，1,337 字符。
- 产品代码行数：设备端 20,395 → 19,789；主机端 11,990 → 11,788；设备端测试 19,492 → 18,792；主机端测试 28,262 → 28,053。原因码 150 → 147。`UiActions.kt` 1,167 → 748 行。
- 网页进站：上一轮 8 次地址栏 `fill --submit`（`r8-new-06/07/08/09/10`、`r8-revised-date-01`、`r8-targeted-longpage-01`、`r8-targeted-web-entry-01`）全部退出码 3，进站是 snapshot、click、click、snapshot、fill、ime 共 6 条（`r8-new-07` 第 1-6 条等）。这一轮 longpage、new-06、boe、met、rail、weather 进站都是 snapshot、click、click、fill 共 4 条；带 `submitTarget=` 的回执共 7 条（new-06 第 14 条是第二次），都是 `submit=done`、退出码 0，墙钟 2.66 到 3.99 秒。BoE 第 4 条首行和第一稿引的一致。
- 25 条 `fill` 里 7 条走了补发：属实。
- "16 题里 10 题只读了 `SKILL.md`"：按 rollout 里工具调用参数提到的指引文件数，只提到 `SKILL.md` 的是 c1、c2、s1、new-03、new-05、new-06、theme、met、rail、weather，正好 10 题。
- 16 次的题面都写了产品身份 `69ce112380f9…`；16 次都是 `gpt-6.1-sol / medium`。

**原始记录（实测）**

- Maps 路线：第 1 条 `snapshot` 的输出里已有 `toast text=["Can't connect","Maps"]`。交窗前最后一次就绪读取 `000006-20261130T011820…` 地点卡按钮行 `columns=2`，只有 Directions，没有 Tickets、Call。第 4 条快照里起点是 National Gallery、终点是 The British Museum，步行模式已选。日志 `r9-c1-verify-002…/stdout.bin:2107` 有 `Forcing reevaluation for UID 10167`（UID 10167 就是 Maps，见同文件 `:443`），时间在第 5 条 `wait` 期间。上一轮同题第 3 条也是 `fill … --submit`，提交后约 4 到 6 秒，第 4 条的输出里已有 `28 min`。
- 天气题：第 10 条首行 `ime: not sent; Request budget exhausted; code=timeout; cached; dispatchStarted=false; timing=before-action`，用时 4.85 秒；之前那份快照里这个框没有 `focused`。第 12 条首行和 164 引的一致，含 `reason="Original identity, name or row changed; run snapshot"`、`fill=not sent`。第 12 条附带的快照里框名变成 `Search for a place 5 suggested locations listed below. …`，带 `focused`。
- 两轮 `fill` 里因为身份或名字变了被拒的只有天气第 12 条这 1 次。两轮只有天气第 10 条是"等就绪等到预算用完、报未发出"；另外两处出现同样文字的（`r9-web-rail-01` 第 27 条是 `wait` 失败，`r8-new-01` 第 41 条是一个完成回执里的 `windowsError`）不是同一条路径。
- Feeder 阅读页菜单：`r9-new-04` 里那条命令的输出依次是 Share、Mark as unread、Stop saving article、Read aloud、Close menu。
- 默认归还三处：`runtime/api34/commands/r9-s05-045`（关闭）、`-050`（`--replace`）、`-055`（接管）都报 `state=returned`，任务 195；之后的 `-046`、`-051`、`-056` 里任务 #195 Contacts 都在 Display #0 最前面，`topResumedActivity` 是 Contacts。
- 剪贴板组合只在原剪贴板为空时走过：`r9-s05-018` 和 `-024` 都是 `Null treated as empty`。
- 两次引用被拒：Feeder（`r9-new-04` 第 6 条）、GOV.UK（`r9-new-06` 第 13 条）都是 `not sent … code=stale … timing=ref-repair`。
- 铁路第 21 条 `back` 报 `change=changed`；Met 第 6 条 `fill --submit` 报 `change=changed`。补读用时 0.74 到 1.14 秒，和"0.7 到 1.1 秒"一致。
- 铁路第 27 条 `wait` 失败、第 28 条 `scroll … up` 被拒，并给出可用方向 forward、down、page-down。

**源码（我在 `69ce112` 上打开核对）**

- `FillSequence.kt:50` 是 `private val before = ui.snapshots.cached()`；`FocusedInput.kt:59-79` 是 `inputChangedSinceSample`；`FillSequence.kt:199-223` 写入后用 `submitIdentity`（写入后读到的身份）放行提交；`FillSequence.kt:295-309` 是补发前最后一次重读和撤销；`UiEffect.kt:47-71` 是 `focusedInput`，在 `:64-69` 只看提交有没有发出，不看有没有报错。
- **十缺-3 成立。** 最后一次重读撤销时（`FillSequence.kt:298` 抛错，或 `:299` 焦点核对失败），`progress.fail(SUBMIT)` 记下错误，`sent` 仍是 false；`:309` 把 settle 的观察交出去。整条结果因为写入一步是 UNKNOWN 而为 UNKNOWN。`finishAction`（`UiActions.kt:459`）把 `run.observation` 交给 `UiEffect.apply`，这是 settle 里最后一份样本（`UiRun.kt:46-48` 只在采样时更新；重读用的 `readOriginal` 不更新它），也就是当初找到候选框的那一份。`matchingFocusedInput` 在那份样本上还是成立，提交没发、`IME.ready` 成立，于是写 `action=ime`。主机端 `ui_output.py:348-351` 打印 `next=ime REF`；指引 `actions.md:178` 说"看到 `next=ime REF` 就照做"。第一稿说的后果路径成立。
- **十缺-4 成立，基线相同。** `ime` 走 `performAction` → `awaitAction`（`UiActions.kt:664-692`）；`fill` 等焦点走 `awaitInputFocus`（`:695-713`，经 `pollOriginal`）。两者每一轮都调用 `readOriginal`，里面的 `run.budget.check(until)`（`:643`、`:646`）在预算用完时抛 `timeout "Request budget exhausted"`（`UiBudget.kt:117-121`），不会走到最后带原因的 `notReady`。`IME.notReadyReason` 的原因是 "target is not input-focused"（`UiAction.kt:65`）。`89c9675` 的 `readOriginal`（`:1027`、`:1030`）、`awaitAction`（`:1055` 起）、`awaitInputFocus`（`:1078-1094`）是同样的写法。
- F2 那一步的核对：`UiVerification.kt:22-33`，身份含地址、窗口、角色、名字、行；`afterValueWrite` 时只放过名字（`:31`）。
- 其余行号都对得上：`ui_commands.py:1205-1206`（`--submit` 帮助）；`app.py:60-61`（`--discard-tasks` 帮助）；`app.py:226-233`（只有 `session close` 用紧凑摘要）；`DisplayTasks.kt:137-153`（启动发出但没确认也进"没归还"）；`Sessions.kt:197-217`（`finishPreflight`：先归还再让会话占用失效）；`TargetManagement.kt:24-44`；`UiSnapshotTest.kt:55`（直接传已经算好的观察）；`FocusedInputFixture.kt:40-59`（手工复刻调用顺序）；测试目录里没有任何文件引用 `FillSequence`；`PointerGesture.kt:198`（`attempted + 1`）、`:234`；`ui_output.py:452-463`、`:713-785`；`input.md:7-11`、`:53`；`actions.md:161-171`（"does not prove the field was absent"）、`:161-185`（25 行）；`SKILL.md:28-30`、`:62-63`、`:81-82`、`:92`；`observations.md:199`。
- docs：`testing/cases.md:34`（"任务四分类及用户选择 return/discard"）、`reference/connection.md:70`（"任务保护拒绝回执给剩余秒数"）、`reference/jobs-files.md:102`（`HostTransfer`、`TransferIo`、`FileTarget` 三个类名在产品里搜不到；`ShellJob`、`TransferHandle`、`NativeFiles` 都在）、`development.md:42-51`（"本批交付与版本时点"）。产品仓追加 8 个提交、docs 追加 6 个提交，属实。
- `AGENTS.md:58` 写的是 "Windows, Linux or macOS"，十证-7 的说法属实。

**实跑**

- `pytest androidctl/tests tools -q -o addopts="" -p no:cacheprovider`：`2137 passed, 21 skipped in 137.25s`，退出码 0。
- `androidctl fill --help` 里 `--submit` 原文是 "After text verification or a positive password write receipt, submit the same focused target once."
- `androidctl session close --return-tasks` 原文是 `session close: not sent; No such option: --return-tasks (Possible options: --discard-tasks); inspect accepted syntax with: androidctl session close --help; code=arguments`，退出码 2。

**决定文件的引用（除 169-1、169-12 外都对）**

- 第二节第 1 条要求两个调用点各补一条测试（`:40`）；第十节第 1 条的提示是"用 `fill` 开始时留下的那份界面来比"（`:203`）；第十节第 2 条说"要换成带假平台的夹具"（`:205`）；第六节第 3 条要求按六类分失败（`:120`）；第七节第 1 条要求交回带失败分类（`:130`）；第一节第 6 条默认 1.5 秒（`:28`）；第六节第 6 条要数降级多出的补读（`:123`）；第 9 条点名的是手势的两处计数（`:48`）；维甲-12 含"Windows 和 Linux 都能跑"的导出命令（`:83`）。附录一与 §4 互相一致。

**内部一致性**

- §1.3 的六个推荐和 §6 一致（B、A、A、A、A、A）。
- 附录一和 §4 的编号、结论一致；附录二与 §3.5 一致。
- 同一数字在不同位置一致：352/341/4/4/3、279 → 244、8 → 3、7 次补发、2.6 到 4.0 秒、67 条 `fill` 里 1 次、1,337 字符、650 项（实施方记录）。

## 4. 实施方说法与事实不一致的地方

这次任务是核第一稿，不是核实施方。我顺带碰到、且与第一稿 §2.3 一致的一处：实施方说 Maps 路线"未确认可修环境条件"（`EVIDENCE_GUIDE.md:40`），而它自己留下的就绪读取 `000006` 地点卡只有 2 列，第 1 条命令就有 `Can't connect`，同一份日志有 Maps 触发的网络重新评估，之后又恢复。第一稿的批评有原件支持。

## 5. 核过没问题的（覆盖面）

§1.1 的全部数字；§1.2 除"约 1,200 行"外的每一行；附录三每一格；§2.2 F1 的七个条件和 158 一致、`FillSequence.kt:50`、`FocusedInput.kt:59-79`、`actions.md:161-171`；§2.2 F2 的天气第 12 条和 `FillSequence.kt:199-223`；§3.1 的进站、补发次数、耗时和首行原文；§3.3 三处默认归还记录和源码行号；§3.4 原因码、报错原文；§3.5 Maps、Feeder、铁路、天气的原件；§4.1 十缺-1 到十缺-10 的全部位置；十缺-3、十缺-4 的机理；§4.4 十选-1、十选-3 的位置；主机测试数。

## 6. 没核到的

- "上一轮的运行"里每题"完成／部分"的判定，我只核了它和 164 一致，没有自己读答复。
- §2.2"Chrome 页面采一棵树实测 61 到 103 毫秒""缓存样本实测十几秒是常态"：来自 158 引的 `diag-017`、`diag-022`，我没有打开。
- §4.5 的"103 份样本、15 份首行变了""76 份真实 JSON 回执"：163 的口径我没有重做（契约里各类结果样本加起来是 107 份，可能是分组口径不同，没追）。
- 十证-3"把真实设备回执喂给当前代码能打出 `handler=`"：没有重做。
- 十缺-8 (a)"每个任务约 700 字节、前后各一遍"：只核了源码分支（`app.py:226-233`），没有按真实回执量字节。
- "8 个提交和实施方冻结的目录树逐文件一致""5 处复用冻结结果合理"（165 的结论）：没有重做。
- 证据包"5,025 份文件"：磁盘上展开后是 5,246 份（含外层 A 包的说明、源码副本等），实施方 `VALIDATION.md:5` 写的逻辑证据数是 5,025，两者口径不同，第一稿的说法与实施方一致，我没有再逐份核哈希。
- 设备端 650 项测试的结果：只有实施方记录。
