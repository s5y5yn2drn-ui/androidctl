# 子评审 139："结果未知"时附带的事实，以及之后调用者怎么走

范围：提交 `a82a245` 中 `UiEffect.kt` 新增的两条事实（开关重建后的 `observedControl`、填写后焦点迁移的 `focusedInput`），`UiActions.kt` 的三处接线，主机端 `ui_output.py` 的 `observed_target_facts`，契约样本和相关测试；指引 `SKILL.md` 的 UNKNOWN 一节、`reference.md` 的对应处、`actions.md:161-165`；20 次普通运行里全部退出码 3 的命令。版本 `89c9675`（这几个文件在 `a82a245` 之后只改过 `ui_output.py` 的首行清理部分，事实逻辑没动）。

## 结论（先看这里）

1. **没有挡合入的问题。** 两条事实的匹配规则都偏保守：拿不准就不写，没有找到会"附上错事实"的普通触发路径。密码框不写；值和请求不完全相等（包括浏览器补全多出一段）不写；两个焦点输入框不写；有相关窗口没读全不写。这几条都在源码里核对过，第十节第 2 条的要求做到了。
2. **实测：20 次普通运行里退出码 3 的命令正好 13 条**（实施方的数字对）。13 条全部其实已经生效，调用者每条都只多花 1 条命令就走回正轨，没有一次重做、没有换输入方式、没有误判。
3. **`focusedInput`（Chrome 新标签页 `fill --submit`）效果明确**：8 次全部附上了事实，8 次都对（焦点框里就是所填的值），调用者 8 次都直接照 `next=ime` 做了一步，然后到达正确页面。上一轮 7 次同类情形里有 5 次先多拍一份 `snapshot` 再 `ime`，平均从 1.71 条降到 1.0 条。
4. **`observedControl`（主题开关）命中率低**：4 次 `check`/`uncheck` 只有 1 次附上了事实（附的是对的），另 3 次动作后根本没拿到可用的界面树，按规则不写。附上的那次调用者读懂了，但因为题目本来要截图，仍然拍了一份 `snapshot --screenshot`，所以没有省下命令。**"只附事实、不改报完成"这个选择现在看仍然对**，但理由变了：真正的瓶颈不是"报什么结论"，而是动作后经常拿不到重建后的树；改报完成在实测里一条命令也省不下来，却要承担误报风险。
5. **五步指引**和评审方英文初稿只差一处括号改写，意思相同。实测里没有违反任何一步的情况。
6. **维护面**：设备端主代码约 +137 行，设备端测试约 +290 行，主机端主代码约 +14 行，主机端测试约 +45 行，契约样本约 +150 行；跨端新增两个对象 `data.effect.observedControl{ref,windowId,checked}` 和 `data.effect.focusedInput{ref,windowId,action?}`。规模和收益相称；`observedControl` 一半的代码只换来 1/4 的命中，值得记一笔，但不建议现在删或扩。

---

## 一、匹配规则逐条核对（问题 1）

依据种类：源码推断，`android/app/src/main/java/com/rainng/androidctl/UiEffect.kt`（`89c9675`）。

### 1.1 共同的门槛

`UiEffect.apply`（`:8-34`）：只有动作后的观察序号比动作前新、且 `ObservedChange.sourceProblem`（`ObservedChange.kt:40-48`，比较连接和目标屏）为空时才尝试附事实；`addObservedTarget`（`:36-51`）再要求整条结果是 `UNKNOWN`、观察里有节点。也就是说：事实只会出现在"结果未知"上，不会出现在完成或失败上；不会改 `result`、`verification`、各步骤的 `sent`。

### 1.2 开关：`observedControl`（`:53-104`）

- 只在 `check`/`uncheck` 且 `verification == "unobservable"` 时尝试（`:45-48`）。原对象必须可勾选，且身份"已知"：包名、资源编号、位置、类名都读得到，包名和资源编号非空，名字和所在行都读全，名字或行标签至少一个非空（`controlIdentityKnown`，`:76-86`）。
- 相关窗口：动作后观察里属于原包（或包名未知）的所有窗口都必须是 `full`；只要有一个包名未知或没读全就放弃（`:58-59`）。
- 候选：可见、可勾选，包名、资源编号、位置（bounds 精确相等）、角色、完整名字、行标签和行链都与原对象相同；**某个字段读不到时不排除它**，即读不全的节点仍算竞争者（`:88-104`）。必须恰好一个候选（`:65`），并且这个候选自身身份也要"已知"，有可用引用，`checked` 是 true/false/mixed（`:66-71`）。
- 用的原对象：点行的路径（`UiActions.kt:600-611`）传的是 `freshControl`，即行里那个开关，不是被点的行。实测中 `uncheck e141527227` 点的是行，事实报的是开关 `e141527262`，与之后的快照一致（见第三节）。

**会不会附上错的事实，逐个推演：**

| 情形 | 结果 | 依据 |
| --- | --- | --- |
| 重建后同一位置换成了另一个开关 | 不会误配，除非资源编号、位置、角色、名字、行标签、行链全部相同 | `possibleControl` 逐项比较；当前候选必须行和名字都读全，所以名字和行标签比较总是生效 |
| 长列表里有两个完全同名同标签的开关（选-4 那类） | 两个都可见时唯一性失败，不写；只有在重建同时列表恰好滚动、使另一个同名开关落到同一像素位置、行链也相同时才会误配 | 设计意见：极端情形，不值得加机制 |
| 旧窗口还在、新窗口已出现 | 旧窗口通常 `rootUnavailable`，不是 `full`，整体放弃 | `:59` |
| 新窗口刚建好、开关还显示布局默认值、尚未绑定真实设置 | 会报一个过时的状态。若默认值恰好等于请求值，调用者会按指引第 2 步当成已完成 | **需设备**。Settings 的开关一般在绑定时同步设置状态，概率低；实测 1 次附事实，与后续快照一致 |
| 动作根本没生效、开关还是旧状态 | 报的是旧状态，调用者看到"不是我要的"，走第 4 步，重发一次幂等的 `check` | 不危险 |

结论：没有确定缺陷。唯一的剩余风险是"新窗口刚建好时状态还没绑定"，需设备才能确认，且方向上只有"默认值正好等于请求值"才危险。**不挡合入**，只记录。

### 1.3 输入框：`focusedInput`（`:106-158`）

- 门槛：`fill` 这一步是 `UNKNOWN`、已发出（`sent=true`）、核对为"不可观察"（`:113-119`）。核对结果是"值不一致"（`differs`）时不写，所以浏览器补全导致值不一致的那种情形在原框上就已经排除。原框是密码框不写（`:120`）。
- 范围：只看原窗口（同一 `windowId`），这个窗口必须 `full` 且属于原包（`:136-137`）。
- 先找唯一焦点框，再比较值：在原包（或包名未知）的节点里找"可见、可编辑、有焦点、在原窗口"的节点，必须恰好一个（`:138-142`）。设计文档 `r8-second-design.md:53` 特意写明"不能先按请求值筛选，否则两个焦点框中只有一个值相同也会伪称唯一"，源码确实是先 `singleOrNull` 再比较值。
- 新框不能是原框（`sameAddress`），包名必须已知且等于原包，有可用引用，不是密码框（`:143-144`）。
- 值必须精确相等：复用 `UiVerification.evaluate(FILL, ..., afterAcceptedTextWrite = true)`（`:145-146`），比较只把"`↵` 加换行"归一（`UiVerification.kt:73-76`），不做前缀、子串、去空白或网址归一。**补全多出一段 → 不相等 → 不写**，符合第十节第 2 条。

**逐个推演：**

| 情形 | 结果 |
| --- | --- |
| 两个输入框都有焦点 | 不写（唯一性失败）。"焦点历史"不参与，只看当前 `focused` |
| 浏览器内联补全了网址 | 不写（值不精确相等）。调用者落到第 4 步，见 1.5 |
| 密码框（原框或新框） | 不写 |
| 新焦点框里本来就有同样的文字（不是这次填进去的） | 会写，且会给 `next=ime`。但框里确实是请求值，提交它正是调用者要的，后果等价。读法：可接受 |
| `fill "" --submit`（清空后提交） | 动作后若有一个显示提示文字的空焦点框，会被当作"值为空、匹配"，并给出 `next=ime`。这个框可能不是原来那个。实测没有出现；`fill "" --submit` 本身少见。**可选建议**：值为空时不写 `focusedInput`（一行条件） |

结论：没有确定缺陷。**不挡合入。**

### 1.4 `next=ime` 什么时候给、会不会重复或漏提交（问题 2）

- 给出条件（`:122-129`）：原请求带 `--submit`；`submit` 这一步 `sent == false`；新焦点框满足 `UiAction.IME.ready`（可见、可用、广告了 IME 动作、有输入焦点，`UiAction.kt:53-66`）。没有请求提交时只报位置，不给下一步。
- 已执行前缀：主机端首行照旧逐步打印三步：`focus=done, sent=true; fill=UNKNOWN, ..., sent=true, verification="unobservable"; submit=not sent, reason="Submit has not been dispatched", sent=false`（实测见第三节）。哪几步发了、哪一步没发，写得清楚。
- 会不会重复提交：`submit.sent` 的含义由 `FillProgress` 维护（`FillProgress.kt:31-46`）：真正派发前调用 `started(SUBMIT)` 把 `sent` 置真，`record` 保留这个值；派发途中失败也按已发记（`fail`，`:48-54`）。所以只要提交可能已经发出，`sent` 就不会是 false，也就不会给 `next=ime`。`fill` 是 `UNKNOWN` 时 `submit()` 根本不会被调用（实测 8 次 `reason="Submit has not been dispatched"` 都是 `FillProgress` 的初始占位，`:25-26`）。照做不会重复提交。
- 会不会漏提交：只有在事实不写（补全、两个焦点框等）时调用者拿不到 `next=ime`，这时按第 4 步自己判断。不是"漏"，是回到普通"结果未知"。
- 一处小别扭：同一首行在 `next=ime REF` 之后还有固定尾句"Do not repeat automatically; first check the effect with read-only observations."（`ui_output.py:445`）。两句不矛盾（`ime` 不是重复），实测 8 次调用者都照 `next` 做了，**不需要改**；若以后整理首行，可以在有 `next` 时省掉尾句（可选建议）。

### 1.5 没有事实时的退路

补全、两个焦点框、树没读全时，调用者按第 4 步"先只读确认没发生，再重做一次"。对 Chrome 新标签页这种情形，"重做同一条 `fill`"会因为原框已经不可见而被拒，调用者只能自己对新框 `ime`。这是旧行为，本轮没有变坏；实测 20 次里没有出现。**证据不足**而非缺陷：补全这个负例实施方只用 JVM 样本验证了（`UiEffectTest.kt:190` 一组），设备上没有真实触发过。

---

## 二、主机端和测试

- 主机端：`ui_output.py:323-331` 的 `observed_target_facts` 只把设备给的事实打印出来：`observedControl={...}`；`requested text is in focused REF`；有 `action == "ime"` 时 `next=ime REF`。不推导、不改退出码。
- 契约样本 `check-observed-control`、`fill-focused-input` 两份，由 `WireContractTest.kt:1719` 的 `observedTargetResults` 生产，`test_wire_contract.py:1045-1061` 消费并断言退出码 3、核对仍为不可观察、`submit.sent=false`、首行有 `next=ime`。
- 设备端测试 `UiEffectTest.kt:94-289` 共 7 组，覆盖：开关唯一性和完整范围；输入框的部分样本、密码、补全、未发出的 `fill`；未请求提交时不给 `ime`；另一窗口没读全不阻挡；包名未知的竞争者仍阻挡。
- 主机端实际运行：`cd S/r9/run && S/r9/venv9/bin/python -m pytest androidctl/tests/test_result_output.py androidctl/tests/test_wire_contract.py -q -p no:cacheprovider -k "observed or focused or context_without_replacing"` → 16 passed。设备端测试这里无法运行。

---

## 三、实测：20 次普通运行里的全部退出码 3（问题 3）

依据：`EV/efficiency/<运行名>/cli-index.json` 的 `childExit`，`evidence/cli/<编号>/child.stdout` 的首行，`artifacts/*.txt` 的界面树（我用自己写的脚本 `S/agents16/139/x3.py`、`tl.py`、`fills.py` 抽取，结果在 `S/agents16/139/x3.txt`）。两次观察时间试验（`r8-loading-*`）已排除。CLI 编号是该运行里第几条 AndroidCtl 命令。

| # | 运行 | CLI | 命令 | 附的事实 | 事实对不对 | 调用者下一步 | 多花 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | new-06 | 5 | `fill <新标签页框> https://www.gov.uk/calculate-your-holiday-entitlement --submit` | 值在焦点框 e141539331；`next=ime` | 对：该框 `id=url_bar focused`，值等于请求网址；`ime` 后标题为 GOV.UK 目标页 | CLI6 `ime e141539331` | 1 |
| 2 | new-07 | 5 | `fill ... bankofengland ... --submit` | 同上，e141548670 | 对；到达 Inflation calculator 页 | CLI6 `ime` | 1 |
| 3 | new-08 | 6 | `fill ... metmuseum.org/art/collection --submit` | 同上，e141564263 | 对；到达 The Met Collection | CLI7 `ime` | 1 |
| 4 | new-09 | 7 | `fill ... weather.metoffice.gov.uk --submit` | 同上，e141552284 | 对；到达 Met Office | CLI8 `ime` | 1 |
| 5 | new-10 | 9 | `fill ... nationalrail.co.uk/live-trains/ --submit` | 同上，e141559119 | 对；到达 Live Trains Board | CLI10 `ime` | 1 |
| 6 | new-10 | 13 | `fill <车站框> London Victoria`（不提交） | 无：本地读取预算用完，没有动作后快照，回执带的是动作前缓存树 | — | CLI14 `snapshot`：值已是 "London Victoria"，出现补全项；CLI15 点补全项 | 1 |
| 7 | revised-date | 4 | `fill ... "History of computing hardware Wikipedia" --submit` | 值在焦点框 e141534955；`next=ime` | 对；`ime` 后到 Google 搜索结果页（题意是搜索） | CLI5 `ime` | 1 |
| 8 | targeted-longpage | 5 | `fill ... en.wikipedia.org/wiki/History_of_computing_hardware --submit` | 同上，e141541389 | 对；到达维基百科页 | CLI6 `ime` | 1 |
| 9 | targeted-web-entry | 5 | `fill ... gov.uk/calculate-your-holiday-entitlement --submit` | 同上，e141529076 | 对；到达 GOV.UK 页 | CLI6 `ime` | 1 |
| 10 | targeted-theme | 16 | `check <深色主题开关> --screenshot` | 无：动作后的树是 `partial`，应用窗口几乎为空 | — | CLI17 `snapshot --screenshot`：`checked="true"` | 1（截图题面本来就要） |
| 11 | targeted-theme | 29 | `uncheck <深色主题行>` | `observedControl={"ref":"e141527262","windowId":296,"checked":"false"}` | 对：回执树和 CLI30 快照里该开关都是 `checked="false" stateDescription="OFF"` | CLI30 `snapshot --screenshot` | 1（同上） |
| 12 | revised-theme | 16 | `check <深色主题开关>` | 无：`scopeUnknown`，目标屏上还没有应用窗口 | — | CLI17 `snapshot --screenshot`：`checked="true"` | 1（同上） |
| 13 | revised-theme | 29 | `uncheck <深色主题开关>` | 无：窗口 308 `rootUnavailable` | — | CLI30 `snapshot --screenshot`：`checked="false"` | 1（同上） |

汇总：

- 13 条全部其实已生效（上一轮新十题 13 次里 11 次生效）。
- 没有一次重做同一条命令，没有换输入方式，没有不可逆动作。调用者的中间说明也对得上：`r8-targeted-theme-01/native.rollout.jsonl` 第 204 行写"恢复命令也因主题重建窗口返回 UNKNOWN，但附带的新窗口实际状态为 checked=false；我将保存恢复图并核对页面内容"；`r8-revised-theme-01` 第 122、241 行写"随后只读观察已确认……没有重放切换"。
- 第 6 条（铁路）回执里的树是动作前的缓存（`snapshotCached=true snapshotBeforeAction=true`，首行有 `timing=before-action` 和 `snapshotError="No post-action snapshot within the budget"`）。调用者正确地把它当成"没有树"，拍了新快照。读法：首行已经说清，指引第 1 步"missing"覆盖了这种情形，不需要改。

**和上一轮比**（依据：`S/r8/ev/.../efficiency/r7-*` 用同一脚本抽取，结果在 `S/agents16/139/x3_r7.txt`）：

| 类别 | 上一轮（r7-new 及重跑） | 本轮 |
| --- | --- | --- |
| Chrome 新标签页 `fill --submit` | 7 次；5 次先 `snapshot` 再 `ime`（2 条），2 次直接 `ime`（1 条）；平均 1.71 条 | 8 次，全部直接 `ime`；平均 1.0 条 |
| 主题 `check`/`uncheck` | 3 次；之后 1 条 `snapshot` 或先 `recents` | 4 次；之后都是 1 条 `snapshot --screenshot` |
| 其他 | `fill '009731'` 焦点未就绪 2 次、`open` 1 次 | 铁路 `fill` 1 次 |

恢复成本在 Chrome 那类上降了约 0.7 条每次，而且省掉了调用者自己推断"字是不是跑到另一个框里了"那一步。主题那类没有变化。上一轮调用者在两类上也都没有走错，所以本轮的改进是"省一步、少推断"，不是"把错的走法改对"。成本数字只作参考，不能据此说因果成立（每题各 1 次）。

---

## 四、主题题：只附事实，还是改报完成（问题 4）

**实测事实**：4 次里只有 1 次拿到了可用的重建后界面树（其余 3 次：树为 `partial`、目标屏还没有应用窗口、窗口根读不到）。拿到的那 1 次，事实是对的，调用者读懂了，仍然拍了快照，因为题面要求每个阶段截图。

**评估**：

- 改报完成：在这 4 次里，能改报完成的只有那 1 次，而那 1 次调用者因为题目要截图，本来就要拍快照，省 0 条命令。代价是：若重建后读到的不是同一个开关、或状态尚未绑定（1.2 表第 4 行），会把"结果未知"误报成"完成"，调用者自己发现不了。
- 只附事实（现状）：实测没有多做、没有做错。

所以上一轮评审方最后推荐的"只附事实"**现在看仍然对**，而且有了更直接的理由：改报完成的收益在实测里接近零。

**真正的瓶颈**是动作后经常拿不到重建后的树（3/4）。这属于**设计取舍**，不是缺陷：

- 位置：动作后的观察收集（`UiPostAction.kt`），决定文件第八节第 8 条明确"`check`/`uncheck` 仍不在放宽首次读取的范围里"。
- 可选做法：A 维持现状；B 对 `check`/`uncheck`、在核对为"根读不到"时，于已有观察时间内多等一次"目标包出现一个 `full` 窗口"再结束；C 并入观察时间试验（第五节第 5 条）一起由用户定。
- 好处：B 能把 `observedControl` 的命中率提上去，调用者在不需要截图的任务里可以省一条快照。代价：改动落在刚改过的动作后收集逻辑上，要重新跑主题题；可能让本就 `UNKNOWN` 的命令再慢一两秒。
- 推荐：A，只记录。理由：调用者现在每次只多花 1 条只读命令、没有走错；为提高这一条事实的命中率去动收集逻辑，收益小于风险。**不挡合入。**

---

## 五、五步指引（问题 5）

依据：`skills/androidctl/SKILL.md:118-132`（`89c9675`，与 `124ace1` 相同）对比决定文件第三节末尾的初稿，`diff` 结果只有第 3 步一处：初稿"(for example `ime REF` on the field that now holds your text)"，现稿"such as `ime REF` on the field now holding your text"。意思相同。第 4 步指向的 `reference.md#unknown-and-resource-release` 锚点存在（`reference.md:69`），那一节开头就是"Follow the homepage UNKNOWN rules"，没有第二套规则。`actions.md:161-165` 补了一句：`observedControl` 和新焦点框里的文字是附加观察，原 `UNKNOWN` 和各步骤结果不变，`next=ime REF` 要显式执行、提交没有自动发出。这与源码一致。

实测里没有违反任何一步：

- 第 1/2 步：主题 4 次都用只读快照确认了状态再继续；铁路那次把缓存树当成"没有树"，拍了快照。
- 第 3 步：8 次 `next=ime` 全部照做。
- 第 4 步"不换输入方式重试"：没有出现重试，也没有用 `type`、按键或坐标点击去补同一个改动。
- 第 5 步：本轮没有不可逆动作返回 `UNKNOWN`，无法检验。**证据不足**（不是问题，只是没有被测到）。

有一点可以说明：第 2 步只说"如果它（树）显示了你要的状态"，没点名首行的 `observedControl`。实测调用者从首行读懂了，`actions.md` 也有说明，**不需要加句子**。

---

## 六、维护面（问题 6）

依据：`git show --numstat a82a245`，并按样本名和函数名分出与本专题相关的部分（同一提交还包含 `open` 遇权限框，那部分不计）。

| 部分 | 行数（约） | 内容 |
| --- | --- | --- |
| 设备端主代码 | +137 | `UiEffect.kt` +128（`addObservedTarget`、`observedControl`、`controlIdentityKnown`、`possibleControl`、`focusedInput`、`currentFocusedInput`、`visibleFocusedInput`）；`UiActions.kt` +9/-1（三处多传 `run.args`） |
| 设备端测试 | +290 | `UiEffectTest.kt` +278；`WireContractTest.kt` 里 `observedTargetResults` 约 +15 |
| 主机端主代码 | +14 | `ui_output.py` 的 `observed_target_facts` 和一处调用 |
| 主机端测试 | +45 | `test_result_output.py` +25；`test_wire_contract.py` 约 +20 |
| 契约样本 | +150 | `check-observed-control`、`fill-focused-input` 两份 |
| 指引 | 约 4 行 | `actions.md:161-165` |

新增跨端字段：`data.effect.observedControl`（`ref`、`windowId`、`checked`），`data.effect.focusedInput`（`ref`、`windowId`、可选 `action="ime"`）。没有新增原因码，没有改码表，符合第八节第 8 条。

**有没有更简单的做法拿到同样效果：**

- `focusedInput`：主机端拿不到结构化节点，只能在设备端做；规则已经复用 `UiVerification` 和 `UiAction.IME.ready`，没有另起一套比较。约 50 行主代码换来 8/8 的一步恢复，**相称**。
- `observedControl`：约 50 行主代码加一半测试，本轮命中 1/4、实测省 0 条命令。更简单的替代是"不做这条事实，靠调用者拍快照"，效果在本轮实测里完全相同。但删掉它也是一次改动，且在不需要截图的任务里它能省一条命令。**设计取舍**，推荐维持、不扩展；若以后为了瘦身要删一块，它是候选之一。**不挡合入。**

---

## 七、核对过、没有问题的

- 事实只在 `UNKNOWN` 上出现，不改 `result`、`verification`、`sent`、退出码（`UiEffect.kt:36-51`；契约断言 `test_wire_contract.py:1045-1061`）。
- `fill` 的"先找唯一焦点框再比值"顺序正确（`UiEffect.kt:142-146`）。
- `next=ime` 只在请求了提交、提交确未发出、新框可执行 IME 时给出；"可能已发"的提交不会被当成未发（`FillProgress.kt:31-54`）。
- 补全、密码、两个焦点框、范围没读全时都不写（源码和 `UiEffectTest.kt:190`、`:258`、`:275`）。
- 首行三步各打印一次，没有重复（缺-10 已修，实测首行可见）。
- 13 条退出码 3 的实测：数字、事实正确性、调用者走法都核对过原始记录。

## 八、发现清单

| 编号 | 类别 | 内容 | 该不该挡合入 |
| --- | --- | --- | --- |
| 139-1 | 设计取舍 | `observedControl` 命中 1/4，瓶颈是动作后拿不到重建后的树；改报完成实测省 0 条命令。推荐维持"只附事实"，不扩收集逻辑（第四节） | 不挡 |
| 139-2 | 可选建议 | `fill "" --submit` 时，任意一个显示提示文字的空焦点框都会被当作匹配并给出 `next=ime`。值为空时不写 `focusedInput`，一行条件；验证加一条 JVM 样本 | 不挡 |
| 139-3 | 证据不足（需设备） | 新窗口刚建好、开关尚未绑定真实状态时可能报过时状态；实测 1 次附事实是对的 | 不挡 |
| 139-4 | 证据不足 | 浏览器补全、两个焦点框这两个负例只有 JVM 样本，设备上没出现过；没有事实时的退路是旧行为 | 不挡 |
| 139-5 | 可选建议 | 有 `next=` 时首行尾句"Do not repeat automatically..."可以省掉；实测没有造成误解，优先级低 | 不挡 |
| 139-6 | 核对无误 | 五步指引与初稿意思相同；实测 13 条全部按步骤走，没有重做、没有换输入方式 | — |
