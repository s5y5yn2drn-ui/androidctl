# 168：专门反驳第一稿——找漏掉的"合入前必须处理"

## 1. 一句话结论

**没有找到合入前必须处理的问题。** 第一稿"没有合入阻断项"的结论，我按任务给的五个方向逐条去推翻，都没推翻。只有三处要补正：

- 第一稿推荐的收口提交 B 里，十缺-4 那处改动碰到的路径比"几行"宽。改法不对会把"读取卡住"误报成"目标没就绪"（168-1）。
- 十缺-3 的后果估轻了一点：首页的 UNKNOWN 步骤明确叫调用者照 `next=ime` 做，`ime` 本身又不核值。不过发生概率仍然很低，判"合入前建议"站得住（168-2）。
- 主机端有一处空值会让程序崩溃。现在的设备端代码走不到它，只是可选的加固（168-3）。

## 2. 核了什么、怎么核的

- 源码（`69ce112`，逐行读过）：
  - `FillSequence.kt` 全文；把 `89c9675` 版 `UiActions.kt` 里旧的 `FillSequence`、`awaitValue`、`awaitInputFocus`、`awaitFocusedFill`、`sendAction`、`setRange`、`rowCheck` 导出来逐步对照（旧文件存在 `agents20/tmp-168/`）。
  - `FocusedInput.kt`、`UiPolling.kt`、`UiBudget.kt`、`UiPostAction.kt`、`UiEffect.kt`、`UiActions.kt` 全文，`UiSnapshot.kt:40-130`、`UiRefRepair.kt` 全文、`UiSelection.kt` 全文。
  - `Sessions.kt`、`TargetManagement.kt`、`DisplayTasks.kt` 全文；`UiCondition.kt`、`ActivityLaunch.kt`、`Sessions.kt`、`SessionExpiry.kt` 的 `89c9675..HEAD` 差量。
  - `git show 4136edd` 里每一处把系统时钟换成预算时钟的地方。
  - 主机端 `ui_output.py`、`ui_commands.py`、`app.py`、`protocol.py`、`coordinator.py`、`ui_client.py`、`job_commands.py`、`input_keys.py`、`pointer_plan.py` 的差量；指引的差量和 `SKILL.md` 全文。
- 原始记录：
  - Maps 路线题 `efficiency/r9-fixed-c1-01` 的 7 条回执逐条读过，与上一轮 `r9/ev/.../r8-fixed-c1-01` 的前 6 条逐条对照。
  - GOV.UK `r9-new-06` 全部 27 条首行（含两次自动补发）；天气题第 8 到 13 条；Feeder 新题 `r9-new-04` 的题面和答复。
- 实跑（`python3 -I`，脚本在 `agents20/tmp-168/`）：
  - 主机端 `launch_facts` 喂空的 `handler`。
  - `session close --return-tasks`、`type --via keys`、`wait --idle` 三条命令的报错。

## 3. 发现

### 确定缺陷

**168-1　收口提交 B 里十缺-4 的改法有误伤风险（如果选 B：合入前必须写对；不选 B 就没有这个问题）**

- 位置：十缺-4 要改的是 `UiActions.kt:664-693` 的 `awaitAction`。这个函数被所有带引用的动作共用：
  - 普通 `click`、`focus`、`check`、`scroll`、`ime`，经 `performAction`（`:209`）；
  - `fill` 的聚焦一步（`FillSequence.kt:135`）；
  - 行内勾选（`UiActions.kt:404`）；
  - `select` 的聚焦（`UiSelection.kt:68`）。
  这不是"一处几行"能概括的影响面。
- 风险：预算到点时抛出的 `timeout` 有几个来源。可能是轮询等待；也可能是 `readOriginal` 里节点读取本身卡住，`FreshNodes` 一直读到截止（`UiActions.kt:656`）。如果改法是"捕获 timeout，改报 `notReady` 加上一轮的原因"，那么 App 无响应、读取卡死的情况就会被报成"目标没就绪：没有输入焦点"。调用者会去点输入框，而不是先查 App 是否卡住。
- 退出码不受影响：not sent 一律是 2（`protocol.py:69-81`）。原因码类别会从 retry 变成 alternative（`contract/reason-codes.json:74`、`:130`）。
- 解决标准，二选一：
  - 保留 `code=timeout`，只在至少完成过一次读取、且那次读取给出了"没就绪"原因时，把这个原因附在后面；
  - 或者只在 `awaitNextCheck` 的轮询等待里截止时才改码。
  另外补一条测试：节点读取本身超时，回执仍报 `timeout`。

**168-2　十缺-3 的后果比第一稿写的确定一些（维持"合入前建议"，不升级）**

- 事实（源码确认）：
  - 补发被撤销时，`FillSequence.kt:303-309` 记下提交失败，然后返回找到候选时那份被截断的观察。
  - `UiEffect.kt:62-69` 在这份观察上重新找到同一个候选，提交一步又是 `sent=false`，于是给出 `action=ime`。
  - 主机端打出 `next=ime REF`（`ui_output.py` 的 `observed_target_facts`）。
- 第一稿没提的两点：
  - 首页 `SKILL.md:125-126` 的 UNKNOWN 第 3 步写着"If the result names a next step, such as `ime REF` … do that step"。也就是说，一旦碰到这条路径，调用者几乎一定会照做，不是"可能"照做。
  - `ime` 走普通动作路径（`UiActions.kt:209`、`:225`），派发前只核身份和输入焦点，不核值。撤销的原因恰恰常常是"值不再相等"（`FocusedInput.kt:54-56`）或"身份变了"（`readOriginal` 里的 `requireOriginalIdentity`）。
- 概率：要先满足补发的全部资格，再在随后几十毫秒的重读里被撤销。十六次运行 7 次补发里一次都没有（实测）。所以仍然是"低概率、后果有限"，第一稿的级别站得住。
- 对 B 的提醒：`focusedInput` 这条判断同时服务于设计上的主路径，也就是"没找到候选，报 UNKNOWN 加 `next=ime`"，上一轮 8 次都走这条。修法只能在"提交一步带了错误"或"候选已撤销"时去掉 `action`，不能碰主路径。主路径的提交一步没有 `error`（`FillSequence.kt:290` 直接返回观察）。建议同时补一条测试，守住主路径的 `next=ime`。

**168-3　主机端 `launch_facts` 遇到空的 `handler` 会崩溃（合入后，可选）**

- 位置：`ui_output.py:322`（`launch_facts` 里读 `result.data.get("handler", {}).get("component")` 的那一行）。字段存在但值为 JSON null 时，`get` 返回 `None`，接着 `.get` 抛 `AttributeError`。
- 实跑：构造 `open` 报完成、请求只带 URL、`handler` 为空的结果，输出 `AttributeError 'NoneType' object has no attribute 'get'`（脚本 `agents20/tmp-168/t1.py`）。
- 走不走得到：设备端 `ActivityLaunch.kt:211` 在解析不到处理者时写 `null`，但紧接着的 `concreteActivity` 会把这种情况引向未发出（`:212-214`、`:555`）。所以报完成时 `handler` 一定不是空。现在的设备端走不到这条路径。
- 解决标准：改成 `(result.data.get("handler") or {})`。

### 设计取舍

**168-4　`session close --return-tasks` 的报错推荐 `--discard-tasks`（同意第一稿十取-5 的"可以不管"，补一条依据）**

- 实跑：报错是 `No such option: --return-tasks (Possible options: --discard-tasks)`，退出码 2。
- 照这个提示走，会把本该归还的任务销毁，这一步不可逆。
- 补的依据：`--return-tasks` 在已发布的 `v0.3.0` 里不存在。`git show v0.3.0:androidctl/src/androidctl/app.py` 里没有这个参数，它是 0.3.0 之后才加、这一批又删掉的。所以调用者不可能从已发布的版本里学到这个写法，发生概率接近零。

### 证据不足

没有新增。

### 可选建议

- 168-5：如果做收口提交 B，B 的差量里应当写明两处改动各自影响哪些命令，并各补一条"别的路径不变"的测试（见 168-1、168-2）。

## 4. 实施方说法与事实不一致的地方

没有新发现。第一稿 §2.3 列的几处我没有重复核。

## 5. 核过没问题的（按任务方向）

**方向一：跨专题组合**

- **自动补发 × 同标题降级 × 缓存界面**：
  - 补发成功后，`FillSequence.kt:309` 不返回寻找候选时那份观察。`finish` 以"现在"为起点重新观察（`:115`），基准仍是命令开始时那份界面（`:50`），原目标是原输入框（`:120`）。
  - 输入框没有链接地址，同标题降级不会作用于它（`UiPostAction.kt:375`）。
  - 回执里的 `submitTarget` 只在提交已发、且目标和写入对象不是同一个引用时才打（主机端 `observed_target_facts`）。
  - 下一次 `find` 是否先重读，由 `UiSnapshot.kt:117-124` 按最终的 `settle` 决定，与是否补发无关。
  - 补发之后原引用和 `submitTarget` 都可能失效。再用它们时会先重读、核身份，失败就修复或拒绝（`UiRefRepair.kt:15-42`），不会发到已经消失的节点。
  - GOV.UK 第 4、14 条两次补发的实际首行都是 `change=loading …; submitTarget=…; submit=done`，下一条都是补读（实测）。
- **默认归还 × 到期 × 重连 × 接管**：
  - 归还在会话预约（`resources`）里进行。`expire()` 只在 `resources` 为空时生效（`Sessions.kt:333-341`），所以归还进行到一半时会话不会到期。
  - 设备端本地释放或撤销可以在中途结束会话。每一步之前的 `current()` 会发现（`TargetManagement.kt:27-31`），回执改写成"原会话在处理任务时结束"（`:325-328`）。
  - 设备端重启：后台屏带 `DESTROY_CONTENT_ON_REMOVAL`（`WorkDisplay.kt:72`），内容随屏销毁，与这一批之前相同。
  - 接管时归还的是被接管会话的任务；部分失败时，回执给的是被接管会话的目标和剩余秒数（`:316-322`）。
  - 归还之后，主屏最前面是最后归还的那个 App，指引写了。
- **删掉 `--via` 后 `type` 的观察基线**：`usesCurrentBaseline` 仍含 `type`（`UiPostAction.kt:235-239`）；`type` 带引用走 `keyOnTarget` 的收尾（`UiActions.kt:238-259`），没变。
- **删掉 `wait --idle`、`--any-of` 后的 `UiCondition.kt`**：差量逐行读过。
  - `--screen-change` 的基准从"多条件取第一个"变成单条件直接取（`UiWait.published`），等价。
  - `--gone` 的"窗口缺席"和"两次撞同一限制就停"都还在。
  - 删掉的 `missing()` 原来只喂 idle 的采样器，删掉不影响别的条件。
- **统一预算时钟（`4136edd`）**：
  - `UiBudget` 默认时钟仍是 `SystemClock::elapsedRealtime`（`UiBudget.kt:18`），单位是毫秒、从开机算起。逐处替换都是同一时钟、同一起点。
  - `ActionReply`、`CollectionNodes` 的截止值仍在创建时取 `budget.deadline`。
  - `registerAutomation` 的剩余时间改用 `budget.remaining()`，它会把负值截成 0，后面紧跟 `<= 0` 的判断，所以行为相同。
  - 没有发现"局部截止"和"整条截止"互换的地方。`observationDeadline` 就是原来的 `minOf(until, start+ms)`。
- **`fill` 重写（`3382121`）与旧流程逐步对照**：
  - 普通 `fill`、`fill --submit`、密码框、值已相等这几条路径，在 `performSteps`、`focus`、`fill`、`submit`、`finish` 上逐步相同。`FillProgress` 逐行相同，只多了 `verifiedFill` 参数，普通路径传空。
  - 只有两处有意的差异：
    - `awaitInputFocus` 改用 `pollOriginal`，第一次读用整条命令的截止（裁决第二节第 1 条）；
    - 不带 `--submit` 时不会进入补发（`FillSequence.kt:69`）；带 `--submit` 时，只有在写入后的核对结果是"读不到"、且值不为空时才进入补发（`:70-74`）。
  - `awaitValue` 改成 `pollOriginal` 后，"第一次读用整条截止、之后用局部截止、读不到就立即返回"的语义不变。
  - 其余动作收尾都交给 `finishAction`，逐处对过：传给观察的"原来的目标"、起点、`checkedIdentityEnded`、`args` 与旧代码一致，包括 `setRange` 不传 `args`、`rowCheck` 传空目标。

**方向二：回执说谎**

- 在补发、默认归还、首行合并几条改过的路径上，没有找到"发了报没发"或"没发报发了"：
  - `sent` 只在平台派发回调里置真（`invokePlatform` 的 `started`）；
  - 补发时，`fill` 一步改成"已在新输入框核对"，是在派发开始的那一刻才记下的（`FillSequence.kt:261-264`）。
- 首行在 UNKNOWN 时省掉提交一步的 `sent=false` 和默认原因（`ui_output.py` 的 `step_facts`），但仍写 `submit=not sent`，不失真。
- 主机端"未发出、结果未知"的合并（`request_failure`）与原来的三个分支等价，连接耗时也保住了（`coordinator.py:195-196`）。

**方向三：第一稿判"合入后"或"环境、题面"的条目**

- Maps 路线题归为"环境"站得住，"提交方式在新版 Maps 上不触发路线"可以排除：
  - 上一轮 `r8-fixed-c1-01` 用的是逐字相同的 `fill … --submit`，不选联想项。提交后的路线页同样先显示原样文字"National Gallery, Trafalgar Square, London"和 "Finding best route..."。随后起点被解析成 "The National Gallery"，几秒内出了路线。
  - 这一轮起点始终停在原样文字，没有被解析。第 1 条命令（只读）就已经有 `toast "Can't connect"`，地点卡只剩 Directions 一项（上一轮有 Tickets、Call、Directory）。
  - 能说明"提交已被 App 接受"的是：路线页已经打开、出现了步行标签、窗格标题里有起点和终点。
- Feeder 新题判"题面"：题面同时禁止"向外分享"和"打开外部浏览器"。系统分享面板里的"复制链接"算不算分享有争议，但不是工具的责任。
- 十缺-3、十缺-4、十缺-5、十缺-8、十取-5、十取-6，我没有找到应当升级为挡合入的依据。十缺-5 是裁决要求的测试没补，第一稿已经把它作为问-2 交给用户定，处理得当。

**方向四：收口提交 B 本身** 见 168-1、168-2。

## 6. 没核到的

- 设备端 JVM 测试没有运行（没有 Android 构建环境）。
- `UiDelivery.kt`、`TreeCollector.kt` 只看了这一批的差量。
- 十六次运行里，Maps 和 GOV.UK 之外的回执，我只抽看了天气题第 8 到 13 条。
- 隐藏接口清单的 AOSP 版本标注没有核。
- docs 仓只用 grep 查了删掉的东西有没有残留。
