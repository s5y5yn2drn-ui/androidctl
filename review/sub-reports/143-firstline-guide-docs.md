# 第九轮子评审 143：第四段（首行清理、主机端、指引、docs）

范围：产品 `124ace1`（18 个文件）、`89c9675`（`actions.md` 四行）、docs `df1b149`（5 个文件），以及 `409e853..89c9675` 之间主机端 `ui_output.py`、`ui_commands.py`、`app.py`、`ui_client.py` 的全部改动。版本均为 `89c9675`；路径前缀：设备端 `android/app/src/main/java/com/rainng/androidctl/`，主机端 `androidctl/src/androidctl/`，指引 `skills/androidctl/`。脚本和中间结果在 `S/agents16/143/`（`fl.py`、`fl2.py`、`show.py`、`after.py`、`probe/`，以及 `fl_r8*.txt`、`fl_r9*.txt`）。

## 结论（先看这里）

1. **这一段没有挡合入的问题。** 第二节第 7 条（首行清理）逐项照做了，链路删得干净，该留的"根节点读不到之后再读一次"留着；第三节第 1、2 条六处逐项落实；125 号报告 §4.2、4.3 的删减清单 19 项全部做了。
2. **首行实测确实变短了。** 口径同上一轮（只算动作回执和结果未知，去掉路径）：中位数 140 → 100 字符；只看固定四题是 141 → 76。但九成位数基本没动（278 → 269），"结果未知"那几行仍然在 650 字符上下（中位数 675 → 650）。也就是说，这次清掉的是常见行里的噪声，长行没碰。
3. **确定缺陷（小，不挡）：** 缺-13 的修法只做了一半。四处 `--any-of` 报错现在都写"inspect examples with androidctl wait --help"，可 `wait --help` 里根本没有示例，也没列条件字段名（主机端实际运行）。调用者照着去看帮助，什么也找不到。
4. **设计取舍（不挡）：** 选-6 把 `scroll-until` 找到目标时首行加回来的内容超出了准入规则。每次都带一个固定不变的说明串 `"scope":"last original container subtree"`，还回显调用者自己传的 `direction`、`container`，外加多余的 `stop=found`。这类回执首行中位数因此从 144 涨到 271 字符。建议只保留 `completedSteps`、`complete`、`unknown`。
5. **证据有限（不挡）：** "同一批里某条命令退出码不是 0 就停下后面的""不换输入方式"这两条规则，20 次正式运行里每一次的题面都直接写给了执行模型，所以这些运行说明不了指引里这两句起没起作用。`89c9675` 新加的 Files 四行，在正式运行里一次也没用上：Files 重跑那次点击确实报了 `failed`，但调用者没读 `actions.md`，靠重新打开 App 恢复。
6. **净增行数**和实施方报的数一致：本轮产品 +2292/−485（净 +1807）。主机端主代码只净增 10 行，指引净减约 2.2 KB，这两块开始收敛；设备端主代码 +301、测试 +922，仍在长，主要来自第二段。

---

## 1. 首行清理是否照决定做了（第二节第 7 条）

| 决定要求 | 现状 | 依据 |
| --- | --- | --- |
| 删 `rootUnavailableObserved`、`rootRecoveredWithinRequest` 整条链 | 已删干净：设备端 `SettledSamples.observeRoots`、两个状态变量、`observe(..., budget)` 参数；主机端 `ui_output.py` 的 `observation_facts` 分支；契约样本 `root-unavailable`、`root-recovered`；`observations.md` 四行；docs `reference/ui.md` 的统计段。在源码、测试、契约、指引、docs 里 grep 都没有残留。 | 源码推断：`git show 124ace1`；grep 无结果 |
| 不要连带删掉"根节点读不到之后再读一次"（第十节第 1 条） | 保留。`UiPostAction.kt:191-205` 的 `observeAfterRootLoss` 还在，调用点在 `:128`，只去掉了只给统计用的 `budget` 参数。 | 源码推断 |
| `baselineAgeMs` 移出首行（两处来源） | 两处都移走了：`predicate_summary` 一律删掉这个字段（`ui_output.py:20`），`change_summary` 不再拼它，`show_baseline_age` 名单也删了（第八节第 11 条）。JSON 里还有：契约 `contract/wire-contract.json:155` 等处仍有 `baselineAgeMs`，生产者在 `UiObservation.kt:48`。 | 源码推断 |
| "预计下次采样超过观察期限"移出首行 | `dispatch_facts` 里的 `sampling_problem` 分支删了；设备端仍在 JSON 写 `samplingStopped`（`UiPostAction.kt:167`）。 | 源码推断 |
| `snapshotBytes`/`snapshotLines` 只留在超限摘要 | 首行不再打印；`ui_client.render_observation` 里生成这两个事实的代码删了；超限摘要仍按 `({body_bytes} bytes, {body_lines} lines)` 打印（`ui_client.py:912-917`）。附带一个变化：这两个字段在 `--json` 里也没有了。决定原文是"只在超限摘要里保留"，所以这符合字面。 | 源码推断 |
| "结果未知"首行里的几个"某某未知"子句合成一句 | 窗口、选择、内容、原目标四类 unknown 解释合成 `change comparison is incomplete`（`ui_output.py:513-521`）。没有比较基准时，改写 `no comparison baseline`（缺-7）。 | 源码推断；主机端实际运行（`probe/probe.py`） |

实测对照（同一脚本 `fl.py`，按出现次数计）：上一轮 38 次运行里，`snapshotBytes=` 出现 808 次，`Estimated next sample` 127 次，`baselineAgeMs=` 111 次，root 统计字段 23 次；本轮 20 次运行里这四样都是 0 次。

合并子句的副作用（主机端实际运行，`probe.py` 第 4 例）：原来"original target unknown: Original node could not be read"这类具体原因不再出现在首行，只剩 `change comparison is incomplete`。这类回执本来就是"结果未知"，五步的第 1 步要求先读附带的界面树，所以丢掉原因不会改变调用者的下一步。**判断：符合准入规则，不挡。**

## 2. 首行实测统计

口径：每条命令标准输出的第一行。去掉 `snapshotPath`/`imagePath` 等路径值后计字符数，另给原始长度。排除 `--json` 的输出（那是整份 JSON，不是首行）。上一轮的数据是 `S/r8/ev` 下的 38 次（`r7-(c1|c2|s1|v1)-candidate-*`、`r7-new-*`），本轮是 20 次普通正式运行（不含两次观察时间试验）。两轮题目组成不同，只能看大致方向。

| 口径 | 上一轮 n / 中位 / 九成位 | 本轮 n / 中位 / 九成位 |
| --- | --- | --- |
| 全部命令（去路径） | 830 / 124 / 273 | 660 / 90 / 262 |
| 全部命令（原始） | 830 / 305.5 / 543 | 660 / 260 / 507 |
| 动作回执和结果未知（去路径，第八轮报告的口径） | 609 / **140** / 278 | 468 / **100** / 269 |
| 同上，只看固定四题 | 216 / 141 / 278 | 44 / 76 / 193 |
| 同上，只看新题 | 393 / 136 / 276 | 279 / 92 / 263 |
| 按结果：`done` | 798 / 122 / 255 | 634 / 88 / 230 |
| 按结果：`UNKNOWN` | 13 / 675 / 875 | 13 / 650 / 650 |

按命令类型（本轮，去路径，中位/九成位）：click 66/183（上一轮 118/265），snapshot 32/149（70/187），fill 193/650（220/414），back 89/229，scroll 102/204，**scroll-until 271/289（上一轮 144/530）**，open 82/229，check 244/713，uncheck 264/520，ime 88/226。

前三段新加进首行的东西（本轮实测次数和长度）：

| 内容 | 次数 | 长度（字符） | 是否改变下一步 |
| --- | --- | --- | --- |
| `requested text is in focused REF` + `next=ime REF`（取-2） | 各 8 次 | 约 40 + 20 | 是。8 次里调用者都在下一条命令执行了 `ime REF`（`after.py` 输出；例如 `r8-new-06` 第 5→6 条命令）。实测有效。 |
| `observedControl={...}`（取-1） | 1 次 | 69 | 是（`r8-targeted-theme-01` 第 29 条命令，uncheck 结果未知，附了 `checked:"false"`，之后调用者没有重做） |
| `coveredBy=[...]`（缺-1） | 2 次 | 118 | 是，说明 App 被权限框盖住 |
| `no comparison baseline`（缺-7） | 8 次 | 22 | 是，告诉调用者变化标记不可用 |
| `change comparison is incomplete` | 5 次 | 31 | 弱，但它是由原来四个子句合成的 |
| scroll-until 找到目标：`"scope":"last original container subtree"` | 25/25 次 | 41 | **否**，固定说明串 |
| 同上：`direction=` | 25/25 | 16 | **否**，回显调用者自己传的参数 |
| 同上：`container={"ref","windowId"}` | 25/25 | 45 | 基本否，`ref` 是调用者自己传的 |
| 同上：`stop=found` | 25/25 | 10 | 否，`done` 加 `match=` 已经表达了 |
| 同上：`completedSteps=N`、`complete`、`unknown` | 25/25 | 约 16 + 30 | 是。这正是选-6 要的"停在哪、找没找全" |

**准入规则守得怎么样：** 删的部分守住了，前三段加的回执事实（`next=ime`、`observedControl`、`coveredBy`）都会改变下一步，实测也确实被用上了。没守住的是选-6 那一处：scroll-until 回执的中位数从 144 涨到 271 字符，其中约 110 字符是固定串和回显（见 §5 取-A）。实施方第四段说明里写"完成步数、方向、容器……不变"，说明它把这些当成既有内容沿用了，没有按准入规则重新判断。

现在首行里我认为仍不该在的东西（都不在这一批的清单里，只记录）：
- "结果未知"的 check/uncheck/fill：顶层原因和 `verificationError=` 是同一句话，打了两遍。例如 `r8-revised-theme-01` 第 16 条命令：`Current window root is unavailable` 出现两次；fill 那一步的 `reason=` 和 `verificationError=` 也是同一句。
- 同类回执括号里的解释 `local target verification=unobservable takes precedence over whole-page comparison`（约 75 字符），后面紧接着又有 `verification="unobservable"`。
- fill 的 `submit=not sent, reason="Submit has not been dispatched", sent=false`：三个字段说的是同一件事。
- 图片四项 `imageSize/imageMime/imageSourceSize/imageMappingKnown` 共约 100 字符，出现 78 次。第八节第 11 条明确说这一批不动，所以照记录。

这几样合起来，就是"结果未知"首行仍有约 650 字符的原因。这正是调用者最需要读清楚的那几行（`next=ime` 出现在约第 250 个字符处）。

## 3. 主机端代码质量

**结构**（`S/agents16/143/funcs.py`，用 ast 统计）：`ui_output.py` 从 24 个函数、734 行，变成 25 个函数、748 行。最长的 `result_line` 从 113 行降到 104 行，`change_summary` 从 73 行降到 70 行，第三长的变成 `reason_facts`（34 行）。新加的 `observed_target_facts` 只有 10 行。整体持平略好：最长的两个函数短了，文件长了 14 行。不是变坏。

**逐处核对：**
- `reason_facts`（`ui_output.py:211-244`，缺-10）：先把顶层原因末尾的步骤摘要 `focus=...; fill=...; submit=...` 剥掉，再判断要不要打印原因。设备端摘要由 `FillProgress.kt:125` 用各步的 `command` 拼成，submit 那一步的 command 就是 `submit`（`FillProgress.kt:10,26`），和主机端的 `FILL_STEPS` 名字一致，剥离可靠。我用 `probe.py` 跑了"失败，错误信息等于某步原因"和"失败，顶层原因与步骤原因不同"两种情形，都没有重复，也没有漏信息。没有发现缺陷。
- 测试解析函数 `parse_result_line`（`androidctl/tests/ui_test_support.py:12-64`）：遇到重名字段，以及 `device`/`session` 派生的 `*Source` 重名，都会抛 `ValueError`；有专门测试 `test_result_line_parser_rejects_duplicate_fields`。满足缺-10 的要求。有一个局限：它只查顶层字段，查不到某一步内部重复的 `reason`，也查不到没有 `=` 的自由文本句重复。上面说的 `reason`/`verificationError` 重复，正是这类检查覆盖不到的。
- `change_summary`：没有基准、同时又是 unsettled 时，首行显示 `change=unsettled (no comparison baseline)`（`probe.py` 第 1、2 例）。状态词仍然是 `unsettled`。缺-7 只允许改主机端措辞，这样写是在边界内的。
- `launch_facts`/`observed_target_facts`：`field["ref"]`、`task["activity"]` 直接下标取值，设备端生产者保证带这些键（`UiEffect.kt:72,122`、`ActivityTasks.kt:144`）。契约测试覆盖了。
- `app.py:1080`：在用法提示后去掉句末句号，修好了"`.;`"。和上一轮对比（主机端实际运行）：`r8/venv8/bin/androidctl type` 输出 `Missing argument '[REF] TEXT'.; inspect ...`；`r9/venv9/bin/androidctl type` 输出 `Missing argument '[REF] TEXT'; inspect ...`。`snapshot --depth`、`wait --timeout`、`snapshot --depth x`、未知命令也都正常。
- **缺-13 第二处（确定缺陷，见 §5 缺-A）：** `wait --any-of x`、`--any-of '[]'`、`--text a --idle`、`--any-of ... --idle` 四种错误现在都不再带 JSON 示例，也没有 `\"` 了（主机端实际运行）。但它们都指向 `androidctl wait --help`，而这份帮助对 `--any-of` 只写了"JSON array of alternative conditions, evaluated on each sample."，没有示例，也没有 `text/app/selector/gone/idle/screenChange` 这些字段名。完整示例只在 `observations.md:163`。
- 次要的格式问题：`ui_output.py:192` 的 `"Observation: unavailable; run snapshot."` 后面再接 `; snapshotError=...`，又出现了 "`.;`"。20 次运行里出现 1 次（`r8-revised-files-01` 第 12 条命令）。这不在缺-13 的范围里。

**跑过的测试**（主机端实际运行）：`cd S/r9/run && S/r9/venv9/bin/python -m pytest androidctl/tests/test_result_output.py test_ui_arguments.py test_ui_execution.py test_ui_reading_delivery.py test_wire_contract.py test_ui_receipts.py -q -p no:cacheprovider`，结果 804 passed、4 skipped，用时 34 秒。

**测试覆盖的一个旧空白（可选）：** `observeAfterRootLoss` 在上一轮和这一轮都没有直接测试。旧测试 `aCheckedTargetsFinal...RecordsRecovery` 也只是手动调用两次 `SettledSamples.observe`。实施方自己找的复查（`r8-fourth-source-docs-review.md` O1）也指出了这一点，处理办法只是改了测试名。这不是退步。

## 4. 指引

**体积**（只算 `skills/androidctl/*.md`）：基线 `7d5be70` 约 81.5 KB；上一轮 `409e853` 78,305 字节；`124ace1` 75,927 字节（和实施方报的一致）；本轮 `89c9675` 76,136 字节。本轮净 −2,169 字节。首页 `SKILL.md` 从 135 行（7,031 字节）变成 146 行（7,306 字节）：删了一些，又加了五步（净 +7 行）和三句新句。各文件的变化：connection −1,018，observations −1,092，actions −163，images −149，displays −107，input +85，SKILL +275 字节。

**第三节第 1、2 条逐项核对**（`git diff 409e853 HEAD -- skills/androidctl/SKILL.md`）：

| 条目 | 结果 |
| --- | --- |
| 五步 UNKNOWN | 已做。和决定文件的英文初稿逐句一致，只把第 3 步的"for example … that now holds"改成"such as … now holding"（`SKILL.md:118-132`）。 |
| `open --url` | 已加 `Use open --url URL to open a URL.`（`:57`）；`open --help` 确实有 `--url`（主机端实际运行）。 |
| 删两处指向显示专题的半句 | 已做，范围符合第八节第 13 条：`:33` 的前半句保留，`:139` 里通向 connection 的链接保留。 |
| "同一批里某条命令退出码不是 0 就停下后面的" | 已做（`:39-40`）；README `:13-14` 同步了；没有加"只连发互不依赖的命令"（第八节第 15 条）。 |
| `find --all` 的措辞 | 已改成"For snapshot/REF views, `--all` includes reported hidden/offscreen nodes; for find, it removes the 20-match limit."。和源码一致：`ui_view.py:367-368` 里只要是搜索就显示屏外节点；`:904-905` 只有 `--all` 才去掉 20 条上限。 |
| 先建副本再编辑 | 已加（`:64-65`）。 |

**125 号报告的删减清单**：§4.2 八项、§4.3 十一项，全部做了，按第八节第 15 条的更正处理。`--json`/`--raw`/`--no-print` 从首页删掉后，`observations.md:20,45-60` 仍有说明；`connection.md` 的"设备诊断"整段删掉，docs 里本来就没有，也没有新增，符合第八节第 15 条。我核对了删掉的内容里对调用者有用的一句"Preserve verified deliverables outside automatic cache reclamation"：`images.md:98-100` 里有同样的意思，没有丢。

**新增句子对应的真实记录（护栏第二条）：** 实施方在 `r8-guide-plan.md` 和 `r8-fourth-implementation.md` 里逐句列了出处：五步和连发对应 `r7-new-07`、`r7-new-07-retry1`、`r7-new-02`；`open --url` 对应 7 次 Chrome 新标签页；长网页对应文章日期题两次；先建副本对应表格题两次；Files 四行对应设备走查 406、459、475（`r8-files-guidance-review.md`）。专题里其余新句子都是同步这一批的行为改动，不算新规则。**都有出处。** 有两点要说明：
- 这一轮 8 次网页填址，调用者仍然在 Chrome 新标签页里用 `fill URL --submit`，因为题面要求"只新建本题 tab"（例如 `PKG/.../efficiency/r8-new-06/prompt.md`），所以 `open --url` 这句没有被检验到。真正让这 8 次顺利完成的是 `next=ime`（实测 8/8）。
- 20 次运行里，除了 GitHub 固定题，题面都写了"同一批有多条命令时，任一条非零就停止该批后续……不换输入方式掩盖未知结果"（GitHub 那题题面也有同义句，`r8-fixed-c2-01/prompt.md:13`）。所以这两条规则在本轮的遵守情况不能算作指引的效果（见 §5 证-A）。实施方在第四段说明里写过"不把指引改写说成已验证有效"，这一点是如实的。

**逐句对源码（15 句，涉及这一轮的改动）：**

| # | 句子（位置） | 核对 |
| --- | --- | --- |
| 1 | `find --all` 两种作用（SKILL `:70-71`） | 一致（见上） |
| 2 | `open --url URL`（SKILL `:57`） | 一致 |
| 3 | 五步第 3 步"result names a next step, such as `ime REF`"（SKILL `:124`） | 一致：首行是 `next=ime REF`（`ui_output.py:330-331`） |
| 4 | 超过 64 KiB 打印摘要和路径，否则全文打印（SKILL `:94-97`，README `:28-30`） | 一致（`ui_client.py:912-917`） |
| 5 | `no comparison baseline` 不声称页面还在变（observations `:132-134`） | 一致；有 loading 时改报 transitioning（`ui_output.py:473-479`） |
| 6 | 窗口集合没变时用普通观察截止（observations `:146-148`） | 一致（`UiPostAction.kt:40-79` 的 `PostActionWindow.sameWindowIdentity`/`collectionUntil`） |
| 7 | 没有 App 窗口时两份相同的完整样本可以结束（observations `:148-149`） | 和第三段实现的说明一致；细节需设备 |
| 8 | gone/idle 两次撞同一个限制就停，`collectionCutoff` 区分来源（observations `:193-196`） | 一致（`UiCondition.kt:463-469`，`conditions.all { stopsOnRepeatedLimits }`）。全由 gone/idle 组成的 any-of 也会停，"Other conditions continue"这句没写这一点，但不算错 |
| 9 | 重建控件的 `observedControl`、新焦点框只是附加观察，原 UNKNOWN 不变（actions `:162-165`） | 一致（`UiEffect.kt:43-51`：只有 UNKNOWN 才附加，不改 result） |
| 10 | `next=ime` 要调用者自己执行，不会自动提交（actions `:165-166`） | 一致（`UiEffect.kt:123-128`） |
| 11 | 权限框盖住目标 App 自己的前台任务时报完成，回执写明覆盖者（actions `:194-197`，displays `:58-60`） | 一致（主机端 `coveredBy`，`ui_output.py:311-319`） |
| 12 | 输入文字可能留在剪贴板：恢复待定、失败、未知，以及粘贴本身失败或未知时（input `:62-64`） | 和设备端一致：`BorrowedPaste.kt:353` 现在包括 pending。粘贴本身失败或未知时，回执不带提醒，只有指引写了，这正是缺-11 定的"后一种改指引" |
| 13 | 作废提示全设备只送一次，可能被别的会话先取走（connection `:116-117`） | 一致（`WorkerConnection.kt:205-207`，全局标志取一次就清掉） |
| 14 | 文本 `callerSession`，JSON `callerState`（connection `:101-102`，displays `:22`） | 一致（`app.py:180-181`） |
| 15 | `daemonVersion` 大小写（connection `:133`） | 和原因码一致 |

没有发现和产品行为不一致的句子。

**`89c9675` 的 Files 四行（`actions.md:220-222`）：** 措辞是准确的。限定条件是"AX click reports `failed` and the app exits"，先查效果，确认没生效且可以安全重复，才显式用 `--touch`。它写的是结果词 `failed`，而五步第 4 步管的是 UNKNOWN，两者在字面上不冲突。被过度套用的风险低：第一，`failed` 和 UNKNOWN 是两个不同的结果词；第二，紧挨着的上文写了"Bounds do not guarantee a hit"。但它的效果没有被证明过：Files 重跑那次（`r8-revised-files-01` 第 12 条命令）点击报了 `failed`，观察显示根节点一直读不出来，调用者没读 `actions.md`（按会话记录粗略统计，20 次里只有 4 次提到这个文件），而是重新打开 App、改用普通点击完成了任务。所以这四行在专题里，基本触达不到会遇到它的调用者。**不挡；**是否放到首页，要等出现第二次同类记录再说。

## 5. 发现清单

### 确定缺陷

**缺-A：`--any-of` 报错指向的帮助里没有示例。**
- 位置：`ui_commands.py:338`、`:346-347`、`:680`、`:694`（报错文字）；`:646-650`（`--any-of` 的帮助只有一句）。
- 触发条件：任何一种 `--any-of` 参数错误，或者在 `--any-of` 之外又给了单条件参数。
- 可观察的错误：报错写"inspect examples with androidctl wait --help"，帮助里却没有示例，也没有字段名（主机端实际运行 `androidctl wait --help`）。调用者要么自己猜字段名，要么去翻 `observations.md:163`。
- 建议：在 `wait --help` 的 `--any-of` 帮助或说明尾注里放一个示例，例如 `[{"text":"Ready"},{"idle":true}]`，并列出六个条件字段名。帮助文字不经过首行转义，所以不会再出现 `\"`。另一个办法是把报错改成指向 `observations.md` 的等待一节。
- 代价：约 3 到 5 行，加一条断言帮助里含示例的测试。
- 验证：运行 `androidctl wait --help` 和 `androidctl wait --any-of x` 看输出。
- **不挡合入**（只有参数出错时才遇到，而且退出码 2 时调用者会自己去查；不会导致做错操作）。这属于缺-13 没做完，在封闭清单的范围之内，建议整理提交时顺手修掉。

**缺-B（格式问题）："`run snapshot.; `"。** `ui_output.py:192`，结果是 failed、UNKNOWN 或没拿到观察、同时又带 `snapshotError` 时出现。本轮出现 1 次。去掉句号即可。**不挡。**

### 设计取舍

**取-A：scroll-until 找到目标时，首行加回来的内容超出了准入规则。**
- 位置：`ui_output.py:166-177`（`"scope": "last original container subtree"`）、`:338-352`（找到时打印声明字段以及 `direction`、`container`）。
- 影响：25 条命令全部带上约 110 字符的固定串和回显，这类回执的中位数从 144 涨到 271 字符。调用者真正用得上的只有 `completedSteps`，以及 `match` 里的 `complete`/`unknown`。
- 建议 A：保持现状。B：首行只保留 `completedSteps`、`complete`、`unknown`，`stop`、`direction`、`container`、`scope` 只放进 `--json`（约 10 行代码加测试改动）。C：记录下来，下一批再处理。**推荐 B**（读法：这是选-6 新加的输出，不是旧行为，收回它不违反"首行不动其他同类字段"的约定）。如果用户不想再开改动，就选 C。
- **不挡合入。**

**取-B："结果未知"首行仍长（约 650 字符）。** 重复的 `reason`/`verificationError`、"takes precedence"那句解释、submit 的三个字段说同一件事，这些在 §2 列过。它们不在这一批的清单里，按第一节第 3 条只记录。下一批首行清理的首选对象就是这几处，预计能把"结果未知"首行压到 400 字符以内。**不挡。**

**取-C：docs 有两处过时，但都是小处。** 一处是 `development.md` 第 3 步写"不再安排交回后的外部完整评审"，可这一轮用户已经请评审方来评了。另一处是 `testing/cases.md` 那句已经改成"合入前用 0.4.0 执行"，但小节标题仍叫"发布前真机检查"（`development.md` 用这个锚点链接过来）。建议整理时各改一句。**不挡。**

### 证据不足

**证-A：连发停止和"不换输入方式"这两句指引的效果，本轮测不出来。** 题面里已经写了同样的规则（20/20）。题面以后应该去掉这两句，否则下一轮也测不出来。**不挡。**

**证-B：Files 四行没有在正式运行里被用到。** 见 §4。依据是设备走查记录，结论（"显式 touch 可以避开该 App 的 AX 点击路径"）没有超出那几次走查能支持的范围。但"能帮到调用者"这一点没有证据。**不挡。**

### 核对过、没有问题的
- root 统计链全部删除，补读的那段保留（§1）。
- `baselineAgeMs`、采样超限提示、`snapshotBytes`/`snapshotLines` 都按决定移出了首行，JSON 和超限摘要里该在的还在（§1）。
- 缺-10 的去重和测试解析函数报重名（§3）；缺-13 的"`.;`"（§3）。
- 缺-7 措辞只写"没有比较基准"，没有写"已稳定"（第十节第 5 条）。
- 缺-11、缺-12、缺-15 指引那一半（§4 表中第 12、13、14、15 句；`README.md:27-30`）。
- 第三节第 1、2 条六项，以及 125 号报告清单 19 项（§4）。
- docs 5 个文件都是改已有句子或删句，没有新增段落；"是发布条件，不是合入条件"那句已改为"由用户在私有分支自动检查后、合入前用 0.4.0 执行除覆盖安装以外的各项，0.5.0 覆盖安装检查留到发布前"，只改了这一句（`git -C S/r9/docs show df1b149`）。`reference/ui.md:65,67,108,115,126,130,150,152,158` 的同步内容和对应源码一致（抽查了权限框、`absentWindow`、评估截止、剪贴板四处）。

## 6. 净增行数（第八节第 5 条的口径，`git diff --shortstat`）

| 范围 | 上一轮 `f401deb→409e853` | 本轮 `409e853→89c9675` | 累计 `7d5be70→89c9675` |
| --- | --- | --- | --- |
| 设备端主代码 | +697/−210（净 +487） | +395/−94（**净 +301**） | +12901/−1820（净 +11081） |
| 设备端测试 | +1100/−169（+931） | +1012/−90（**+922**） | +15521/−637（+14884） |
| 主机端主代码 | +727/−316（+411） | +89/−79（**+10**） | +5247/−1265（+3982） |
| 主机端测试 | +2181/−605（+1576） | +316/−77（**+239**） | +12407/−920（+11487） |
| 契约 | +304/−21 | +397/−43（+354） | +8150/−627 |
| 指引（行／字节） | +79 行／+6,044 B（125 号报告） | −21 行／**−2,169 B** | +113 行／约 −5.4 KB |

全产品本轮 49 个文件，+2292/−485，净 +1807，和实施方 `deliverables/r8-candidate.md:18` 报的数完全一致。第四段单独看是 +215/−379（各分项和实施方报的一致：设备端主代码 −23，主机端主代码 −40，指引从 78,390 字节变成 75,927 字节）。docs 本轮 +20/−22，和实施方报的一致。

分段来源：设备端主代码的 +301 里，第二段占 +234（重建控件、新焦点框、权限框），第三段占 +75，第一段占 +15，第四段占 −23。

**是在收敛还是继续变大：** 主机端主代码（+411 → +10）和指引（+6 KB → −2.2 KB）已经明显收敛。设备端主代码增速下降（+487 → +301），但还在长；测试持平（+931 → +922）。设备端的增长都来自用户点名的封闭清单（第二段三项），不是范围外扩张。下一批如果要继续收敛，应该先做首行的取-A、取-B，以及设备端已经冻结的四块之外的删减，而不是再加回执事实。
