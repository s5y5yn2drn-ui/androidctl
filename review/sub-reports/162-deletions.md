# 162：这一批删掉的六样东西——删干净了吗，损失说清楚了吗

评审对象：产品 `69ce1123`（删除主体在 `d309d5d`），docs `fa2f1309`（删除主体在 `84a447f`）。
下文设 `S=/tmp/claude-0/-home-user-androidctl/89958852-96e0-588b-9740-adf34ce1e474/scratchpad`；设备端路径省略前缀 `android/app/src/main/java/com/rainng/androidctl/`，主机端省略 `androidctl/src/androidctl/`。

## 1. 一句话结论

**没有合入前必须处理的问题。** 六样东西（第 10、11、12、14、15、16 条）两端源码、测试、契约、指引、docs 都删干净了，第十节第 7、8、10、11 条点名要保住的东西全部还在。
最要紧的两点都是"损失说得不够到位"，属于合入前建议：
- `type` 打不出的字（中文、`£`、带音标的字母）现在只回 `type: not sent; Keys unmappable`，回执和 `input.md` 都没把它和"改用 `fill` 或剪贴板组合"连起来（162-1）。
- 新写的剪贴板组合做法没说原剪贴板读不出（unavailable）或不是纯文本时怎么办，照做可能把用户原内容冲掉且无法写回（162-2）。

## 2. 核了什么、怎么核的

- 全仓搜残留：产品仓 `git grep`（关键词 borrow、paste、clipboardTransfer、clipboardUnconfirmed、observedControl、RebuiltControl、anyOf/any-of/any_of、matchedIndex、idle、extra/extras/EXTRA_STREAM/extraCount、--via/"via"、install/show-completion、returnTasks、PasteFixture 等），契约 JSON 单独搜；docs 仓同样搜。
- 自己写脚本（`$S/agents20/tmp-162/`）做了：设备端主代码、主机端主代码、两端测试的"只定义无人引用"扫描；原因码表新旧对比；`test_reason_codes.py` 的放行白名单是否还对应实际源码；把 `git archive HEAD` 展开到临时目录跑了 `test_reason_codes.py` 和"已删参数报未知"的用例（7 条全过）。
- 用 `$S/r9/venv9/bin/androidctl` 实跑了帮助和带已删参数的调用；用契约样本喂主机端 `result_line` 看 `type` 三种回执首行。
- 读了 `runtime/api34/commands/r9-s05-017..026`、`058..068` 的 `command.json`/`stdout.bin`，并解析 `verification/r9-s05-lifecycle-01/evidence/{main,virtual}-paste-{before,after}.json` 里的输入框文字。
- 16 次正式运行（`efficiency/r9-*`）和上一轮 22 次（`$S/r9/.../efficiency/r8-*`）的 `cli-index.json`、`child.stdout`、`native.rollout.jsonl` 里搜已删参数和剪贴板命令。

## 3. 发现

### 确定缺陷

没有。下面两条是"指引没把损失讲到位"，源码行为本身没错，所以归在可选建议里但标了"合入前建议"的优先级。

### 设计取舍

**162-3 `session close --return-tasks` 的报错会推荐 `--discard-tasks`（顺带看到，属第 13 条，交给负责第 13 条的助手对照）。**
实跑原文：`session close: not sent; No such option: --return-tasks (Possible options: --discard-tasks); inspect accepted syntax with: androidctl session close --help; code=arguments`。
这个提示是命令行框架按拼写相近自动给的。一个按旧习惯写 `--return-tasks` 的模型（本意是"把任务送回主屏"）会被引向意思相反、会销毁任务的选项。现在归还已是默认，正确做法是"去掉这个参数"。
两边代价：加一个专门报"归还已是默认，去掉此参数"的隐藏选项，违背"均不保兼容入口"（docs `development.md:61`），也多一处要维护的代码；不加，风险是低概率、高后果。当前指引里已经没有 `--return-tasks`，按指引走的模型不会碰到。
倾向：可以不加；若加，只改这一个参数的报错文字即可。`type --via` 推荐的是 `--device, --in`，`wait --idle` 推荐 `--id, --in, --role`，都无害。

**162-4 删除把成本转给调用者的程度（逐项一句话）。**
- 借用粘贴：维护负担确实大减（`BorrowedPaste.kt` 407 行、测试 548 行、契约 9 份样本、2 个原因码）；调用者在"光标处插入打不出的字"时从 1 条命令变成 5～6 条（读剪贴板、写剪贴板、可能先看一眼焦点和 paste 广告、`action REF --action-name paste`、读回字段、写回或清空），并自己承担恢复。38 次正式运行里没有一次需要它（见第 5 节），所以实际转移的成本很小。
- `observedControl`：调用者以后只能自己看新观察判断开关状态，没有运行用到它，成本可以忽略。
- `wait --any-of`/`--idle`：调用者要"等 A 或 B"只能分开等或改用 `snapshot`；38 次运行里没人用过。
- `open --extra`：失去带附加数据启动和 `ACTION_SEND` 分享文件的能力，这是真正丢掉的能力，没有替代；38 次运行里没人用过。
- 原因码"下一步"列、补全选项：调用者看不见，纯减负。

### 证据不足

**162-5 组合做法只实走过"原剪贴板为空"这一种。**
`r9-s05-018`、`060` 两次 `clipboard get` 都是 `returnedClip=false`、`emptyBasis.accepted=true`，收尾都是 `clipboard clear`（`023`、`065`），再 `get` 仍是已准入的空（`024`、`066`）。指引里"`clipboard set` 写回原文"这一支、原内容是 HTML/URI/多项时的情形没有实走。实施方自己在 `r9-runtime-preparation.md:196`、交付页 `r9-candidate.md:24`、`:69` 写明了这个边界，没有夸大。
最小补验：原剪贴板先 `clipboard set` 一段中文 → 走一遍组合 → 用 `clipboard set` 写回 → `clipboard get` 核原文。通过说明指引原样可用；不通过要在指引里加限制。

### 可选建议

**162-1 把"打不出的字"和替代做法连起来（合入前建议）。**
- 现状：`type` 的帮助只有 "Insert text through keys."；打不出时首行是 `type: not sent; Keys unmappable; dispatchStarted=false; keys={...}; textLength=2`（用契约样本 `type-unmappable` 喂主机端 `result_line` 实得）。`skills/androidctl/input.md:53` 只说 "An unmappable string is wholly not sent"；组合做法在 `input.md:7-11`，开头是 "For plain-text clipboard insertion"，读起来像一个可选功能，没写"什么时候需要它"。
- 原来有 `--via paste` 时，模型知道打不出就换通道；删掉后这条线索没有了。`fill` 能整字段写入任意 Unicode（`input.md:3`），所以真正要用组合的只有"要在已有内容中间插入打不出的字"这一种。
- 建议：在 `input.md:7` 那句前加半句，大意"`type` 报 unmappable 时：整字段替换用 `fill`；必须插入时才用下面的剪贴板组合"。这仍在用户允许新写的那一处句子里。可选再在 `type --help` 里加 "unmappable text: use fill or clipboard + action paste"。
- 概率：中文任务里调用者想在已有文本中插入的情形不常见，但一旦碰到，模型目前只能自己从两段不相邻的话里拼出做法。

**162-2 组合做法补一句"原剪贴板读不出或不是纯文本时"（合入前建议）。**
- `input.md:7-11` 只写了两种收尾："write the original text back" 或 "`clipboard clear` if it was empty"。
- 没写的两种：`clipboard get` 报 unavailable（`clipboard.md:17-18` 写了 "Unavailable is not empty"，但组合那段没引用）；原内容含 HTML/URI/Intent 或多项（`clipboard set` 只能写纯文本，`clipboard.md` "Set explicitly replaces with plain text"）。被删的借用粘贴遇到这两种会直接拒绝（旧 `input.md` "URI/Intent originals reject before borrowing… unavailable is not empty"），现在没有这层保护，指引也没提醒。
- 后果：照做会覆盖用户剪贴板，事后写不回原样。
- 建议：加一句"原剪贴板读不出、或不是单项纯文本时，写入会丢掉原内容且无法原样写回；先问用户"。

**162-6 小的遗留（合入后）。**
- `ClipboardAccess.kt:99` `prepareSet` 里"复制原 ClipData 的 description extras"这一支，原来是给借写和恢复原剪贴板用的；现在唯一调用者 `prepareWrite`（`:67-68`）传的是 `ClipData.newPlainText(null, ...)`，extras 恒为空，这一支实际上不会生效。无害，可以顺手简化。
- `UiPostAction.kt:235-239` `usesCurrentBaseline` 里 `type` 那一支这次被改过（去掉 `via == "keys"` 条件），两端没有任何测试直接守"`type` 用当前样本作基线"（全测试目录搜不到 `usesCurrentBaseline`，`systemAction = true` 只在 `PostActionFactsTest.kt:389` 直接传值）。改法本身正确（见第 5 节），只是以后再动这行没有测试拦。上一轮基线也没有这条测试，不是这次引入的缺口。
- `skills/androidctl/SKILL.md:92` "idle or a complete sample alone is insufficient" 是旧句（基线 `89c9675` 同一行），`wait --idle` 删掉后这里的 "idle" 只剩泛指"页面看似静止"，不算错，可以改成 "a stable or complete sample"。

**162-7 docs 两处讲第 13 条旧行为的残句（顺带看到，属第 13 条）。**
- `$S/r10/docs/reference/connection.md:70`："status 和任务保护拒绝回执给剩余秒数"——拒绝这一步已删，产品 `displays.md` 已改成 "Failed release receipts give remaining idle seconds…"。
- `$S/r10/docs/testing/cases.md:34`："任务四分类及用户选择 return/discard"——已并成两组、`--return-tasks` 已删。
- 交负责第 13 条的助手确认。

## 4. 实施方说法与事实不一致的地方

没有发现。逐条对过的说法：
- `r9-first-implementation.md:14`、`:28` 说三份 `type` 样本删了 `via`、九份 `open` 请求删了 extras、`screen-change-directory-without-scope` 改成单个 `screenChange`、删了 `pasteResults` 九份和 `waitResults` 七份——契约分节计数新旧对比为 `waitResults` 16→9、`pasteResults` 9→无、`actionResults` 少了 `check-observed-control`，样本请求现为 `{"args":{"screenChange":true},"command":"wait"}`，属实。
- `r9-runtime-preparation.md:196-203` 说两屏组合粘贴回执 `done`、`effect=unknown`（"Original target identity changed or is incomplete"），文字靠新节点读回证实，只覆盖空剪贴板——我解析原始快照：主屏粘贴后新节点 `e230490437` 文字为 `R9剪贴板主屏-20261130`（原节点 `e230490224`，同 `sourceId -4294967243`），后台屏新节点 `e230491109` 为 `R9剪贴板后台-20261130`，属实。
- `r9-cumulative-source-review.md:17` 列的"保留项"逐条核过，属实（见第 5 节）。

## 5. 核过没问题的

- **全仓残留**：产品仓主代码、指引、`README.md`、`AGENTS.md`、`contract/README.md`、两份契约 JSON 里，已删能力的关键词只剩三类合法出现：`test_cli_arguments.py:932-951` 和 `test_display.py:141`、`:329` 这些"已删参数必须报未知"的反向测试；`paste` 作为节点动作名（`UiSemantics.kt:41`、`node_facts.py:52`、`input.md:8`、`observations.md:80`）；`idle` 作为会话租约和守护进程空闲（`app.py:867-875` 的 `session open --idle` 等），与 `wait --idle` 无关。
- **死代码扫描**：设备端主代码 2169 个名字里只被定义一次的只有平台回调覆盖方法和一个早就存在的数据类字段 `SelectionIdentity.rowLabel`；主机端只有 typer 命令函数（装饰器注册）和 `REPLY_JSON_BYTES` 类常量；两端测试没有孤儿辅助函数或夹具（`PasteFixture`、`RebuiltControlFixture` 已删，`prepareBorrow`/`prepareRestore`/`PreparedClipboard` 已删）。
- **第十节第 7 条**：设备端读 `via` 的 4 处都改了：`KeyPlan.kt:56-58` 只校验 `value` 是字符串；`UiRun.kt` 那行 `selected.put("via", ...)` 删了；`SystemActions.kt:102` 只写 `textLength`；`UiPostAction.kt:235-239` 改成 `run.command == "type"`。原来合法的 `type` 只有 keys 和 paste 两种，paste 删后 `type` 全走原 keys 的"当前样本作基线"，观察基线不变。主机端 `ui_client.py:69-70` 只发 `textLength`，首行 `via=` 删掉、`textLength=` 在未完成时照印（`ui_output.py` 实跑 `type-pending` 首行带 `textLength=2`）。
- **第十节第 8 条**：`SettledSamples.stableWithoutBaseline`（`UiPostAction.kt:310`）还在，被动作后观察 `:128` 使用，`UiOutcomeTest.kt:578-600` 守着；`UiSemantics.loading` 仍被动作后观察、发布、快照使用；`UiCondition.kt:22-31` 现在只认 text/app/gone/screenChange/selector，`stopsOnRepeatedLimits` 只剩 `gone`，与 `observations.md` "Unmet gone waits stop…" 一致；`--screen-change` 的那份目录变化样本改写而非删除（`WireContractTest.kt:989`，`test_wire_contract.py:278`、`:1102`）。
- **第十节第 10 条**：`ActivityIntent.kt:8-58` 不再有 extras、`EXTRA_STREAM`、`ClipData` 特例；`grantRead` 保留（`:15`、`:23`、`:46-48`），主机端 `--grant-read-uri-permission` 在 `open --help` 里；"中文不进首行"断言换到 `--data` 上（`test_wire_contract.py:1347`、`:1355`，契约里 `content://contacts/Task 😀中文`）。
- **隐藏剪贴板空值准入**：`ClipboardAccess.kt:109` `emptyBasis` 保留，实走记录里 `get`/`clear` 都带当次 `emptyBasis.accepted=true`。
- **显式 `action REF --action-name paste`**：`UiSemantics.kt:41` 的动作名、`UiActions.kt:109` `advertisedAction` 路径都在；实走两屏都 `done`、`platform.accepted=true`、`callback=true`，字段里确实有了中文。
- **原因码**：150→147，删掉的正是 `clipboardTransfer`、`clipboardUnconfirmed`、`externalTasks`（后者在第五段删，随第 13 条），没有新增，其余类别不变；源码里这三个字符串已无任何出现。`test_reason_codes.py:168-190` 守的是"源码里构造的码 = 表里登记的码"（双向）和"类别属于 10 种之一"；白名单 `KOTLIN_FORWARDED`/`PYTHON_FORWARDED` 每一条在当前源码里都还对应实际表达式，没有过期条目。测试在 HEAD 上跑通。
- **`next=` 从哪来**：主机端只有 `ui_output.py:351` 一处 `next=ime REF`，来自设备端 `focusedInput` 事实，与原因码表无关；全仓没有代码读 `reason-codes.json`（只有登记测试读它）。删"下一步"列不影响任何输出。
- **补全选项**：`app.py:68` `add_completion=False`；`--install-completion`、`--show-completion` 实跑都报 `No such option`，退出码 2。
- **主机端实跑**：`type --help` 不再有 `--via`；`wait --help` 不再有 `--any-of`、`--idle`；`open --help` 不再有 `--extra`；`session close --help` 只剩 `--discard-tasks` 并写明默认归还；`clipboard --help` 是 get/set/clear；带已删参数的调用全部 `not sent … code=arguments`、退出码 2，并给出 `inspect accepted syntax with: androidctl <命令> --help`，在连设备之前就拒绝。
- **正式运行**：16 次 `r9-*` 的 `cli-index.json`/`intent.json` 里没有任何已删参数，也没有 `No such option`；只有 `r9-web-boe-01` 和 `r9-fixed-v1-01` 的模型记录里出现剪贴板字样，都是在读指引文字，没有实际调用。16 次里 `type` 调用 0 次，`fill` 26 次。上一轮 22 次 `r8-*` 里用过的已删能力只有 `type … --via keys`（`r8-new-03`，ASCII 文字，现在去掉参数即可）和 `session close --return-tasks`（`r8-targeted-longpage-01`，现在是默认）；没有用过 paste、any-of、idle、extra。没有哪一题因删除而多花命令或失败。
- **docs 仓**：`84a447f` 删了 `architecture.md`、`reference/README.md`（"完成但退出码非 0"的例子换成图片交付失败）、`reference/ui.md`（借贴一节、any-of/idle、extras、`ACTION_SEND`）、`testing/cases.md` 的对应句子；`development.md:61`、`:66` 的历史表把这批删除列为"删除入口，均不保兼容入口"，`:127` 改成"维护码与类别"。除 162-7 两处第 13 条残句外，没有描述已删能力的现行句子，也没有写候选做不到的保证。
- `AGENTS.md:49`、`contract/README.md:6-13` 已去掉"下一步"说法，只保留"类别"。

## 6. 没核到的

- 设备端 JVM 测试和 Android lint 没法在这里跑，设备端结论只来自源码阅读和实施方的原始运行记录。
- 没有在设备上验证"原剪贴板非空纯文本 / HTML / 多项"时组合做法的写回（见 162-5）。
- 没逐条核 `d309d5d` 里每个被删测试是不是"只测被删能力"；只核了保留项的测试还在（`stableWithoutBaseline`、`focusedInput`、剪贴板准入、`--screen-change` 样本）。
- 第 13 条（默认归还）本身不在本报告范围，162-3、162-7 只是顺带看到的。
