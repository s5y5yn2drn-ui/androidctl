# 166：以调用者（大模型）的眼光通读指引

## 1. 一句话结论

**没有"合入前必须处理"的问题。** 这一批删掉的能力在指引里已经删干净，自动补发提交、默认归还、`--package` 半句这几处新写或改写的段落和源码一致，十六次正式运行用的也正是当前这套指引。最要紧的两点都是"合入前建议"，改动都只有一两个词：

- `fill --help` 里 `--submit` 的说明仍然是 "submit the same focused target once"，和自动补发提交冲突。尾修删掉了指引里同类的那句矛盾话，命令行帮助里这一句漏掉了（166-1）。
- 十六次运行里有 10 次模型只读了 `SKILL.md`。而首页对 `ime` 只写了"请求编辑器动作"，没写"目标必须已经获得焦点"。天气题 CLI10 正是对一个已经失去焦点的框发了 `ime`，白等了 5 秒，回执里也看不出原因（166-2）。

## 2. 核了什么、怎么核的

- 通读 `$S/r10/prod/skills/androidctl/` 全部 11 个文件。逐行读了 `git diff 89c9675..HEAD -- skills/ README.md contract/README.md AGENTS.md`。
- 用 `$S/r9/venv9/bin/androidctl` 导出约 60 个命令和子命令的 `--help`，把指引里出现的每个 `--参数` 和帮助输出比了一遍（脚本和结果在 `$S/agents20/tmp-166/`）。
- 首行（回执第一行）字段和主机端 `ui_output.py`、`app.py`、`ui_client.py` 的生成代码对照。自动补发提交和默认归还的条件，和设备端 `FillSequence.kt`、`FocusedInput.kt`、`DisplayTasks.kt`、`TargetManagement.kt` 对照。
- 正式运行用的指引：比较了 `context/formal-skill/`、`r9-final-materials-v2/skill/` 和 `summary.json` 里的哈希，再看题面里写的指引路径、模型实际读过的文件，以及尾修提交时间和运行开始时间的先后。
- 写脚本（`roll.py`）解析模型记录 `native.rollout.jsonl`，只取工具调用、输出和模型的文字。逐条读了 6 题：天气、铁路、GOV.UK、主题、Feeder（new-04）、长网页。另外统计了 16 题各读了哪些指引文件。
- 读了 S05 原始记录（剪贴板组合、默认归还三条路径、URL 加 `--package`）的 `command.json` 和 `stdout.bin`。

## 3. 发现

### 确定缺陷

**166-1 `fill --submit` 的帮助文字和自动补发提交矛盾**（合入前建议）
- 位置：`androidctl/src/androidctl/ui_commands.py:1205-1206`：`"After text verification or a positive password write receipt, submit the same focused target once."`。这句话来自很早的提交 `8972b3d`，这一批没有动它。
- 后果：`actions.md:161-171` 写明，原框读不出值时可以对另一个输入框补发输入法提交；真实运行里也出现了 7 次（天气 CLI4、GOV.UK、BOE、Met、铁路、长网页的回执都带 `submitTarget=`）。读 `--help` 的模型会以为提交只会发给原框，看到 `submitTarget=另一个REF` 时会困惑。尾修 `69ce112` 删的 "It never chooses another field/button." 就是同一类矛盾，只改了指引，帮助文字漏了。
- 会不会碰到：中等偏低。模型常看 `--help`（Feeder 题看过 `click --help`），但需要细读 `--submit` 那一行才会注意到。
- 解决标准：把帮助改成不说"同一个"。例如 `"...then submit once through the field's IME action (or one Enter); see actions.md for relocated fields."`，或者干脆只写 `"submit once"`。

**166-2 首页没写 `ime` 要求目标已经获得焦点**（合入前建议。这句不是这一批改的，但正式运行碰到了）
- 位置：`SKILL.md:62-63`："`key` sends one key/chord to an already-focused field; `ime FIELD_REF` requests its exposed editor action."。"已获焦点"这个前提只挂在 `key` 上；`ime` 的这个要求只写在 `input.md:15`。
- 证据：`r9-web-weather-01` 的模型只读了 `SKILL.md`。CLI9 点了 Search 按钮，回执是 `change=changed at content,e560992165:focused`，焦点移到了按钮上。CLI10 接着 `ime e560992164`，结果是 `ime: not sent; Request budget exhausted; code=timeout; ... timing=before-action`（证据目录 `evidence/cli/1795998758614109700-.../child.stdout`），整整 5 秒。回执里没有"目标未获输入焦点"这样的原因，模型只能自己猜。
- 归因：一半是指引（首页漏了前提），一半是模型（没有看出焦点已经移走）。回执缺原因见 166-9。
- 解决标准：首页改一个词：`` `ime FIELD_REF` requests the focused field's exposed editor action ``。

### 设计取舍

**166-3 删掉的能力只删不补，替代做法只给了剪贴板这一条**
- 剪贴板组合（`input.md:7-11`）写清了先读、写、粘贴、读回、写回或清空，"由调用者自己恢复"也写了。我读源码确认了 `action REF --action-name paste` 可用：`UiSemantics.kt:41` 把 PASTE 命名为 `paste`，它不在 `NodeActions.kt:11` 的带参动作集合里，按名字可以匹配。我读原始记录确认 S05 里主屏 021、后台屏 063 两次都是 `result=done`，读回是完整的中文字符串。
- 没有说**什么时候**该用这条组合。`input.md:52-54` 只说 `type` 遇到无法映射的文字（中文就是）会整条不发，`SKILL.md:130` 又说结果未知后"不要换输入方式重试同一改动"。模型从 `type` 被拒走到剪贴板，要自己把两处连起来。
- `wait --any-of`、`wait --idle`、`open --extra` 在指引里没有替代说明（"等两个条件之一""等界面静止""带附加数据"）。这符合裁决：第二节第 14 条明说 `--extra` 只删句子，第 12 条也没要求写替代。
- 代价：只删不补，指引更短；但碰到这几类需求的调用者没有现成路子。补上就要新写句子，而按约定新句子需要真实记录。
- 倾向：合入后在 `input.md:53` 后补半句，例如 "For text that cannot be mapped (such as Chinese), use fill, or the clipboard steps above for insertion; not after an UNKNOWN input."。其余几项维持只删。

**166-4 新改写的"补发提交"一段过于限定**
- 位置：`actions.md:161-185`，共 25 行，是这一批行数增加最多的地方（`actions.md` 从 222 行变成 235 行）。例子："This compares samples and does not prove the field was absent immediately before this write."；"A target that disappears after submission remains a historical reference, not a promise that the REF is still usable."；"Focus confirmation also permits its first read within the request budget after focus and before submit. Relocation reuses that observation; only a new submit dispatch starts its own final observation within the remaining request budget."。
- 我读源码确认这段和 `FocusedInput.kt:6-79`、`FillSequence.kt:66-73`、`:277-311` 逐条相符，没有写错。但调用者真正需要的只有三件事：完成时看 `submitTarget=REF`；结果未知时看有没有 `next=ime REF`；补发不是保证。其余是资格细节。
- 倾向：合入后压缩成 4-5 行，资格细节留在 docs。

**166-5 SKILL.md 承担了几乎全部指引**
- 16 题里 10 题只读了 `SKILL.md`：c1、c2、s1、new-03、new-05、new-06、theme、met、rail、weather。读过 `actions.md` 的 5 题，`displays.md` 2 题，`input.md` 1 题，`observations.md`、`clipboard.md` 0 题。
- 后果：专题文件里的前提（例如 166-2）对多数运行等于不存在。反过来，首页每加一句都在给所有运行加成本。
- 倾向：只把"会让命令白跑或误判"的前提放上首页（`ime` 要焦点就是这一类），其余继续放专题。不需要现在调整结构。

### 证据不足

**166-6 "只发了聚焦就结果未知"之后，指引没有给出合规的下一步**
- 天气题 CLI12：`fill: UNKNOWN; ... focus=UNKNOWN, reason="Original identity, name or row changed; run snapshot", sent=true; fill=not sent ...; submit=not sent`。
- 按首页 UNKNOWN 的第 4 步，要"只读确认什么都没发生"才能重试一次。可这里聚焦确实发生了，严格照读，调用者只剩"停下报告"一条路。模型实际的做法是改点候选项（CLI13），没有重试，题目完成了（`first-final.json` 末段："一次 fill 仅完成聚焦并返回 UNKNOWN、未发送填充；已依返回观察继续，未重复不确定操作"）。
- 缺的证据：其他模型面对这种只有前缀步骤被发出的结果未知时，会不会卡住或误判。可以补的最小验证：同类场景跑 2-3 次，看模型是重试 `fill`、改走别的路，还是停下。
- 两种结果的含义：如果模型普遍卡住，就在 `actions.md:145-147` 加半句（只有 focus 已发、fill 未发时，看新观察确认目标后可以重新 `fill`）。如果模型普遍能绕开，就不用改。

**166-7 默认归还和 `--discard-tasks` 的"意图"由谁定，指引没说**
- `SKILL.md:30`、`displays.md:94` 只说 "only when destroying the remaining tasks is intended"。旧版要求"先问用户"，这一批随着默认归还一起删掉了。
- `--discard-tasks` 会销毁用户搬来、但没归还成功的任务，所以"意图"该由用户定还是由模型自己判断，会影响后果。这一批没有任何运行用到 `--discard-tasks`，看不出模型会怎么理解。
- 倾向：合入后改成 "only when the user wants those tasks destroyed"。

### 可选建议

**166-8 几处残句和小不一致**（合入后）
- `SKILL.md:92` "idle or a complete sample alone is insufficient"、`observations.md:199` "...readiness, gone or idle"：`wait --idle` 删了以后，这里的 "idle" 已经不对应任何命令。删掉 "idle or" 即可。
- `displays.md:48` "help diagnose blocks and decide return/discard"：归还现在是默认行为，不再是要做的决定。`displays.md:94-95` "return cannot bypass it" 读起来像还有一个归还参数。
- `displays.md:91-92` "Any return failure reports failed, lists returned/unreturned tasks." 前半句缺主语。
- `SKILL.md:81-82` 说 scroll-until "returns the observed matching refs"，但这一批起，文本首行已经不列引用，引用只在 `--json` 的 `data.predicate.refs` 和正文里（`ui_output.py:186-193`，GOV.UK 题的回执是 `match={"complete":true,"unknown":0}; completedSteps=5`）。`actions.md:85-87` 写对了，首页这句可以改成 "and its body/JSON hold the matching refs"。
- `actions.md:69` 说路由不同时才显示"请求方向→实际动作"，但 `ui_output.py:768-785` 在两者相同时也显示（主题题回执：`route=page-left→page-left`）。这是旧行为，不是这一批引入的。
- `session open/takeover --help` 没写默认归还，只有 `session close --help` 写了。
- `observations.md:132-134`、`:141-143` 只解释了 "page may still be transitioning" 和 `data.change`，没有逐个解释 `change=` 的取值。代码里取值有 changed、unchanged、unknown、unsettled、loading 五种（`ui_output.py:479-507`）。不过回执自己带括号说明，真实运行里模型遇到 unsettled 或 loading 都补读了（GitHub 题五次，铁路、GOV.UK 也有），所以不急。

**166-9 `ime` 等焦点超时后丢了"未就绪"的原因**（不是指引问题，交给负责预算的评审核）
- 天气题 CLI10 的回执只有 "Request budget exhausted"。`UiActions.kt:663-691` 的 `awaitAction` 循环本来会记下 "not ready for ime: ..." 这样的原因；但如果 `readOriginal` 或 `awaitNextCheck` 里的 `budget.check()`（`UiBudget.kt:116-121`）先抛出超时，这个原因就丢了。这只是我从源码推出的路径，没有逐跳记录，也没核是不是这一批的时钟统一（`4136edd`）引入的。上一轮 20 次运行里没有同类回执可以对照。

## 4. 实施方说法与事实不一致的地方

没有发现不一致。核了这几条：

- "十六次正式运行全部使用最终 69ce1123 的 11 份公开指引；没有最后一句未实测的新指引"（`VERSIONS.md:6`）。我读记录确认属实：
  - `context/formal-skill/` 和 `r9-final-materials-v2/skill/` 的 11 份文件，哈希都和 `summary.json` 一致。
  - 除 `SKILL.md` 外，10 份和仓里当前文件逐字节相同。`SKILL.md` 只差在 CRLF 换行，去掉 `\r` 后逐字相同。
  - 16 份题面都指向 `r9-final-materials-v2/skill/SKILL.md`。
  - 读过 `actions.md` 的 5 题，记录里都有新的补发段落，都没有被删的那句 "never chooses another"。
  - 尾修提交时间是 2026-11-29T22:57Z，最早的运行（主题题）开始于 23:23Z。
- 尾修 `69ce112` 只删了 `actions.md:151` 的 "It never chooses another field/button."（`git show 69ce112 -- skills/`）。删得对：那句和同页 161 行起允许换框提交的规则直接矛盾。代价是顺带丢了"不会改去点按钮"这层意思，影响很小。但同类矛盾还留在 `fill --help` 里（166-1），累计源码 review 说"同页不再同时声称"，只覆盖了指引页。
- `r9-contract-inventory.md:163` 说剪贴板组合的验证用的是"原剪贴板为空"的情形。我读 S05 018、023 的原始记录确认属实（`emptyBasis.accepted=true`）。所以"写回原来的非空文本"这一路没有真机验证过。指引写法是"由调用者写回或清空"，不算夸大。

## 5. 核过没问题的

- **命令和参数**：指引里出现的所有 `--参数`，帮助输出里都有（只有 `adb forward --list/--no-rebind/--remove` 不在，它们是 adb 自己的参数）。`reference.md:13-21` 的命令表和命令行的子命令一一对应。`--via`、`--return-tasks`、`--extra`、`--any-of`、`--idle`（wait）、`observedControl` 在指引、README 和主机端源码里都没有残留（`app.py:870` 的 `--idle` 是 session 的空闲时限，不是被删的那个）。
- **借用粘贴删干净了**：`input.md`、`clipboard.md`、`displays.md`、`reference.md` 都没有残句。README 改成 `type REF "TEXT"` 后是准确的。
- **自动补发提交**：
  - 读源码确认，指引写的资格条件和 `FocusedInput.kt:6-79` 一致：同窗口同包、唯一可见且可编辑的焦点框、有可用 REF、非密码、值完全相等且不为空、fill 开始时的样本里值不同或确定不在、能接受输入法动作。只走输入法动作，不按回车。
  - 指引没有说成保证（`actions.md:168-170`）。
  - 完成时有 `submitTarget=`（`ui_output.py:353-361`），调用者知道提交发到了哪个框。不满足条件时回到"结果未知"加 `next=ime`，有下一步。
  - 真实运行 7 次补发都报了完成，模型随后都补读或继续正常操作，没有人因此走弯路。
- **默认归还**：
  - `SKILL.md:28-31` 和 `displays.md:70-104` 写明关闭、替换、接管三处都归还到主屏前台，到期、工作进程退出、设备端释放直接销毁不归还。
  - 读源码确认和 `DisplayTasks.kt:80-104`、`:138-155` 一致：归还失败报 failed 并保留屏和会话；查询失败报 not sent，要 `--discard-tasks` 才能直接销毁。
  - 主机端回执会提示下一步（`app.py:247-256`）。
  - 读原始记录确认 S05 045、050、055 三条路径都是 `state=returned`、`destroyed=true`；长网页题的模型照指引默认关闭，回执确认任务 209 回到了 display0。
- **`open --url ... --package`**：S05 035 是 done，并且新开了一个标签页。首页那半句和帮助文字一致。
- **`data.change`**：`observations.md:141-143` 和 `ui_client.py:181-182`、`ui_output.py:497-520` 一致。
- **scroll-until 找到时的首行**：`actions.md:85-87` 和 `ui_output.py:186-193` 一致。
- **AGENTS.md**：`task android:contract:export` 确实存在（`android/Taskfile.yml:21-31`，在 Windows 和 POSIX 下各有命令），导出路径对。原因码登记那句改成只登记码，和现在的 `reason-codes.json` 一致（147 行，只有 code 和 category 两列）。
- **contract/README.md**：删掉"下一步"一列后，描述和文件结构一致。
- **整体篇幅**：总行数从 1,367 行减到 1,337 行，词数从 10,802 减到 10,546。否定和限定词（not/never/cannot/only/unless/without 等）从 361 个减到 340 个，占比 3.3% 对 3.2%，基本没变。`input.md` 从 98 行减到 65 行，清楚多了；`actions.md` 反而多了 13 行（166-4）。上一轮说的"否定句和例外太多"，这一轮没有明显改善，也没有变坏。
- **几次真实运行的走弯路，都不是指引造成的**：
  - 铁路 CLI28：模型拿旧观察里的方向发 `scroll up`，被拒，回执给出可用方向，模型补读后继续。首页 `SKILL.md:73` 已写"按 scroll 事实选方向"，是模型的问题。
  - GOV.UK CLI13、Feeder CLI6：Back 之后用了旧引用，被拒并附上新树（`timing=ref-repair`），模型按 `SKILL.md:87-88` 处理了。Feeder 的模型还读了 `actions.md`，改用 `action --action-label 'Save article'` 成功。是模型的问题，指引够用。
  - 主题 CLI12、27：两次 check/uncheck 结果未知，模型按首页 UNKNOWN 第 1、2 步读返回的树，没有重复操作，处理正确。
  - Feeder 跳出到外部浏览器：模型点了 App 自己的 "Open in Web view"，是 App 行为加模型选择。

## 6. 没核到的

- docs 仓（`$S/r10/docs`）只看了 `reference/ui.md:67-69` 的补发说明，没有通读。
- 其余 10 题的模型记录只做了"读了哪些指引"的统计，没有逐条读。
- 166-9 的超时路径没有设备记录，只是从源码推断。
- 剪贴板组合在"原剪贴板非空，或者是富文本、URI"这些情形下的写回，没有任何记录。
- 帮助文字（如 166-1 那句）有没有测试守着，没有核。
