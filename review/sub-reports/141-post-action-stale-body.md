# 子评审 141：第三段（同窗口动作后的采样截止）与"点击后带回旧页面"（缺-2）的后果链

评审对象：产品 `89c9675`（第三段提交 `0de1582`），证据 `S/r9/ev/.../42-r4-decisions/efficiency/`（下称 `EV`）。上一轮对照证据 `S/r8/ev/.../efficiency/`（下称 `EV7`，运行名 `r7-*`）。
本文 "CLI n" 指该运行 `cli-index.json` 里的第 n 条命令（从 1 数起）。我的抽取脚本和中间结果在 `S/agents16/141/`（`tl2.py` 时间线、`stale.py`/`rate.py` 旧正文检测、`tl-*.txt` 各运行时间线）。

## 结论（先看这里）

1. **第三段可以合入，没有挡合入的问题。** "窗口身份不变"按窗口 ID 集合（加连接、目标屏、作用域、默认操作窗口）比较，网页同窗口导航正落在"不放宽"一边。20 次普通运行里没有一条网页导航动作因此拿不到动作后的界面树。长网页（Wikipedia）上同窗口点击从上一轮的 3.8–5.1 秒降到 2.0–2.9 秒，取-5 要的效果在实测里看得到。
2. **实施方复查的两条必修项（MF-1 partial 身份入口、MF-2 后续窗口切换）按源码确实关闭了。** 缺-4（无应用窗口时两份相同样本即结束）只在"应用窗口在两份纯系统样本之后才出现"时会提前结束，我想不出普通任务里的这种情形，需设备确认，不挡合入。
3. **缺-2 的成因比上一轮的说法更具体。** 旧正文加 `changed` 的 3 次（普通 2 次、试验 1 次）全部是网页应用在页面内跳转（GitHub、National Rail 都是这种页面）：浏览器不显示加载条，旧页面上又有零星变化（地址栏、焦点、面包屑、看不见的字段），于是两份相同样本一到就判 `changed` 并提前结束采样。约 100 行的"导航分类规则"只处理"除了被点的节点什么都没变"，管不到这种情形。观察时间试验只在有加载指示时延长，本来就碰不到这种情形，所以"等试验再定"这个前提从一开始就不成立。
4. **后果链：** 回执树会被设备端装成"当前观察"。之后 (a) 用旧树的编号点击：旧节点还在就点它；旧节点已失效就走找回，可能点到新页面上同名同角色的控件（回执第 2、3 行会写 `Requested/Resolved`）；(b) `find` 读的是缓存的旧树，因为 `changed` 不触发"下次 find 先补读"，零命中时才补读一次；(c) `wait` 每次都重新读设备，不受影响；(d) 据旧正文作答的风险只在旧页面恰好有像答案的内容时才有。
5. **实测里调用者每次都没被骗。** 上一轮 5 次、这一轮 3 次"`changed`+旧正文"，下一条命令都是 `snapshot`；这一轮另有 29 次旧正文回执本来就标了 `unsettled/loading`，也都补读了，或者只对浏览器外壳控件操作。没有一次据旧正文继续操作或作答。实际起作用的指引是 `SKILL.md:86` 的"页面跳转时补一条 snapshot"，不是"changed 不证明页面就绪"那句。
6. **给主评审的判断：缺-2 不挡合入。** 推荐选项 A：产品不改，交付材料里把限制写具体（"网页内跳转时，标了 changed 的回执可能还是上一页；先看回执的 screen title"）。备选 B 约 10 行（点的是带 `targetUrl` 的链接、窗口标题没变时把 `changed` 降成 `unsettled`），它能顺带让下一次 `find` 先补读，但又往那块规则里加了一条，还漏掉单选框触发的跳转。不推荐延长观察时间，也不推荐新加指引句。

---

## 一、第三段本身

### A1. "窗口身份不变"的准确含义（源码推断，`89c9675`）

判定在 `UiPostAction.kt:62-76` 的 `PostActionWindow.sameWindowIdentity`。每次采样枚举窗口之后、读节点之前，由 `UiBackend.prepareCollection`（`UiBackend.kt:448-478`）调用 `observeWindows`。只有 `open`、`click`、`long-click`、`action`、带 REF 的 `key`、`fill --submit` 这几种命令会做这个判定（`waitsForFirstTree`，`UiPostAction.kt:232-237`）。比较对象是派发前那份观察的窗口事实：`UiBackend.beginDispatch`（`UiBackend.kt:358-380`）在首次派发前，从当前观察里复制 `connection/target/selectionScope/windows` 存进 `UiRun.beforeWindowIdentity`，partial 的观察也算。下面几项全部相同，才算"不变"：

- 连接代次和目标屏相同（`ObservedChange.sourceProblem`）；
- 选择作用域相同（`UiScope.same`）；
- 目标屏上**全部窗口的 ID 集合**相同，输入法、状态栏、Toast 都算在内；
- 作用域为空时，"默认操作窗口"集合也要相同（`UiScope.operatingWindow`：排除输入法，主屏看 `active`，其他屏看 `focused`）。作用域不为空时（显式 `--window`、`--package` 等）只比 ID 集合。

窗口标题、边界、页面内容都不参与比较。几种具体情形：

| 情形 | 落在哪边 | 说明 |
| --- | --- | --- |
| Chrome 里点链接（整页导航或页面内跳转） | 不变 → 不放宽 | 窗口 ID 不变，只有标题变 |
| 弹出输入法 | 变了 → 可放宽 | 输入法窗口 ID 进了集合 |
| 同包内切换 Activity | 通常变了 | 新 Activity 是新窗口（需设备确认 ID 不复用） |
| 同一 Activity 内切换 Fragment 或 Compose 页面 | 不变 | 和网页同理 |
| Chrome 自定义标签页 | 变了 | 是新 Activity 窗口 |
| 弹出菜单、对话框（实测 Chrome "Popup Window"） | 变了 | 新窗口 |
| 显式 `--window W`，W 还在，别处冒出一个 Toast | 变了 → 可放宽 | 比的是全屏 ID 集合，不只看 W。方向安全，最多多等 |
| 派发前从没有观察，或连接已重建 | 按"变了"处理 | 保留原来的放宽资格 |

"放宽"具体指两件事（`UiPostAction.kt:43-51`、`:78-79`）：还没有可用树时，单次采集可以用到命令时限（仍受单次 3 秒上限约束）；过了观察期还可以再开始一次采样，只限首次尝试或画面上还没有应用窗口时。窗口不变时这两件都取消，采集截止回到"动作开始 + 1500 毫秒"。判定**每份样本都重算**（`observeWindows` 在 `firstTree` 下每次都赋值），所以先不变、后来变了的情形会重新得到放宽资格（这就是 MF-2）。

依据：源码推断。表中涉及 Activity 窗口 ID 的两行需设备。

### A2. 同窗口导航有没有因此变差（实测）

**能不能拿到动作后的树。** 我用首行扫了全部 22 次运行，找"动作后没有树"的回执（首行带 `timing=before-action` 或 `Observation: unavailable`）。网页导航动作里**一条都没有**。出现的几条是 Files 崩溃、Collabora 读取超时、主题题里的通知栏开关和两次 REF 已不在当前观察里的拒绝，都和第三段无关。`api34` 上的网页题拿到的都是可用树，长页上是 partial，上一轮也是 partial。决定文件第二节第 5 条预留的"同窗口跳转因此拿不到首份树就偏离"没有触发。

**回执正文是新页还是旧页、后面跟没跟 snapshot。** 检测方法（`stale.py`）：Chrome 里的导航类动作（`click`、`long-click`、`back`、`ime`、`open`、`action`、`fill --submit`），如果下一条是 `snapshot` 且两者的 `screen title` 不同，就判这条回执是旧页。这个方法会漏掉标题不随跳转变化的页面，也查不了下一条不是 snapshot 的情形，后者我逐条人工看了。

| 组 | 导航回执 | 下一条是 snapshot | 其中回执是旧页 | 按首行分 |
| --- | ---: | ---: | ---: | --- |
| 本轮普通 19 次中的网页回执（`rate.py`） | 113 | 53（47%） | 31 | changed 22 条，后跟 snapshot 3 条，其中旧页 2 条；loading 18 条，后跟 17 条，旧页 17 条；unsettled 73 条，后跟 33 条，旧页 12 条 |
| 本轮固定 GitHub（`r8-fixed-c2-01`） | 7 | 3 | 1 | 旧页那条标的是 `unsettled` |
| 上一轮 GitHub 候选 5 次（`r7-c2-candidate-*`） | 12 | 8（67%） | 6 | changed 6 条，后跟 snapshot 5 条，**5 条都是旧页**（即缺-2 的 5/5） |
| 上一轮新十题中的网页回执（`r7-new-*`） | 46 | 30（65%） | 13 | 旧页的都标了 loading 或 unsettled |
| 本轮试验 2 次 | 8 | 1 | 1 | 就是 `r8-loading-c2-01` CLI 3，`changed` |

题目不同，比例不能直接当成退步或进步。能说的只有两点：本轮"标 `changed` 的旧页回执"从上一轮的 5/6 降到 2/22，主要是因为本轮 GitHub 那次碰巧被标成 `unsettled`（`r8-fixed-c2-01` CLI 4，首行 `change=unsettled at content,e141506126:bounds (page may still be transitioning)`）；标了 `loading` 的回执调用者几乎都补读（17/18），标了 `changed` 的很少补读（3/22），而这 3 条里有 2 条恰好是旧页。

**长网页耗时（实测，墙钟包含主机进程开销约 0.4–0.6 秒）。** 同一张 Wikipedia "History of computing hardware" 页面：

- 上一轮 `r7-new-04` CLI 17–31 和 `r7-new-04-retry1` CLI 14–30，页内点击 3.7–5.1 秒；
- 本轮 `r8-targeted-longpage-01` CLI 11、18、23 分别是 2.9、2.8、2.0 秒（前两条带 `--screenshot`）；`r8-revised-date-01` CLI 21、23、25、34、37 都在 2.2–2.4 秒，`back` 2.1–2.2 秒。
- 仍有 3.7 秒的点击（`r8-revised-date-01` CLI 15），首行是 `unsettled at windows,selection`，也就是窗口变了，按规则保留放宽，这是对的。

第八轮报告说的"白等约 3 秒"在实测里消失了：每次点击省约 1.5–2.5 秒，回执仍是 partial，和以前一样。

**判断：** 没有退步，取-5 达到目的。不挡合入。

### A3. 缺-4：无应用窗口时两份相同样本即结束（源码推断，部分实测）

改法在 `UiPostAction.kt:135`（`samples.repeatedWithoutApp()`）和 `:313`。连续两份完整样本签名相同、且最后一份没有应用窗口，就结束循环。签名包含窗口目录和边界，动画期间变化的样本会打断计数。

它会提前结束的唯一情形：应用窗口在**至少两份签名相同的纯系统样本之后**才出现。我能想到的候选（锁屏后再进应用、启动窗口不算应用窗口）都需设备。普通启动和返回时，桌面或上一个应用一般一直在窗口列表里，`hasAppWindow` 为真，这条规则不起作用。就算提前结束，回执里也是纯系统窗口（`screen app="com.android.systemui"`），调用者看得出来，不会被误导。

实测：主题两题里被通知栏盖住的 `open` 和通知栏里的 `check/uncheck`，CLI 耗时 1.5–2.6 秒（`r8-targeted-theme-01`、`r8-revised-theme-01`）；上一轮同类 `open` 是 4.9 秒。

**判断：** 修对了。提前结束的风险很窄，需设备确认，不挡合入。

### A4. 两条必修项的关闭（源码推断）

- **MF-1（`open` 在只有 partial 观察时被当成"没有派发前观察"，绕过同窗口限制）。** 现在身份来源是 `beginDispatch` 里从 `snapshots.observation` 复制的那 4 个字段，partial 也行，只复制一次，之后的派发不会覆盖（`if (!run.dispatchStarted)`）。完整比较的基准仍用原来的 `defaultBaseline`，没有被这份副本顶替。派发前那份观察可能已经很旧，窗口在这期间变了的话 ID 集合不同，结果是"放宽"，方向安全。**关闭正确。**
- **MF-2（已拿到可用树之后不再更新窗口身份）。** `observeWindows` 在 `firstTree` 下每份都重算。`collectionUntil`、`retryUntil`、`canStart`、`estimateNextSample` 都读同一个 `windowsUnchanged`。在观察期内先不变后变，下一次采样可以放宽；过了观察期，`canStart` 已经是假，不会再开始，这是预期的截止行为，不算漏。**关闭正确。**
- 小问题（不挡）：`fill --submit` 的身份取自"聚焦之前"。聚焦后弹出输入法，提交后如果输入法还在，ID 集合不同，就按"变了"放宽。方向安全，只是可能多等。

---

## 二、缺-2 的后果链

### B5. 一次典型情形从头到尾

样本：试验运行 `r8-loading-c2-01` CLI 3（id `1795896756580654400…`，`click e211719061`，点的是搜索结果里 issue 标题链接）。试验补丁只在界面上检测到加载指示时延长观察，这一条没有检测到加载指示，所以和候选的代码路径相同。普通运行里的同类样本是 `r8-new-10` CLI 19 和 CLI 33。

1. **首行**：`click: done; change=changed at content,e211719061:bounds`。回执里 `screen title` 仍是 "Issues · python/cpython · GitHub"，正文仍是搜索列表；地址栏 `value="github.com/python/cpython/issues/86296"` 已经是新地址。下一条 `snapshot`（CLI 4）标题和正文才是新页。
2. **为什么判 `changed` 不判 `unsettled`。** 我把 CLI 3 和基准（CLI 2 的回执）逐行比较：根滚动容器的动作集变了，"Skip to content" 不再是链接，结果列表项获得焦点，地址栏的值变了。分类规则（`SettledSamples.classification`，`UiPostAction.kt:301-311`）只要"两份完整且相同的样本、和基准不同、没检测到加载"就给 `CHANGED`，而且循环一拿到 `CHANGED` 就退出（`:131-135`）。GitHub 和 National Rail 都是在页面内换内容的网页应用（读法：前者用 Turbo、后者用前端路由）：地址先变，正文要等数据回来才换，Chrome 也不显示加载条（本轮所有 GOV.UK 整页导航都标了 `loading`，这两家一次都没有），所以零星变化足够凑出两份相同的"已变化"样本。`r8-new-10` CLI 19 更极端：回执的打印文本和前一条 snapshot（CLI 18）**逐字相同**，只有 capture 编号不同，变化在打印不出来的字段里（`contentSignature` 含 `bounds`、`drawingOrder` 等），可首行照样写 `changed at content`。
3. **那约 100 行"导航分类规则"为什么管不到。** 循环结束后 `navigationSettlement`（`UiPostAction.kt:353-371`）只做三件事：正文里出现"loading/正在加载"文字或不定进度条，改成 `loading`；只有几何变了（`onlyGeometryChanged`），改成 `unsettled`；只有被点节点的焦点、动作、边界变了，加上别的节点按两种固定模式失去焦点（`onlyNavigationChanges`），改成 `unsettled`。这三条描述的都是"页面别处什么都没变"。旧正文这种情形下，地址栏、列表项焦点、面包屑这些别处确实变了，所以三条都不命中。而且这些规则在采样结束后才执行，只能改标签，不能再采样。
4. **回执树被装成"当前观察"了吗？装了。** 每份样本经 `UiSnapshot.install` 成为 `observation/targets`（`UiSnapshot.kt:47-60`），REF 解析只认它（`UiSnapshot.target`，`:79-87`）。旁证：`r8-new-08` CLI 17 用的是更早一份观察里的 REF，被拒为 `Ref is absent from the current observation; ... cached`。动作结束时 `actionFinished`（`:102-116`）只在结果不是 `changed/unchanged`、或者树里有加载指示时，才把"下次 find 先补读"置位。**`changed` 加旧正文时不会置位。**

调用者如果**不**补读，四种做法的后果：

- **(a) 用旧树里的编号 `click`。** 首次尝试先刷新旧节点（`FreshNodes.readTarget`，`FreshNodes.kt:41`）。旧 DOM 节点还在（导航栏这类常驻部分，或者新内容还没渲染），就点它本身，正是调用者指的那个。旧节点已被替换，刷新失败，报 `stale`，进入找回（`UiRefRepair.perform`）：重新采集一份树，按"同包、同角色、名字一致，或资源 ID 一致，再加至少一项旁证（共有动作、位置相近、类名和行标签都一致）"找候选。得分领先不到 2 分就按"有歧义"拒绝，第一段的新规则让"领先只来自位置"的情形也算有歧义；完全没有候选就不派发，带回新树（`timing=ref-repair`）。**会不会点到新页面上的另一个节点？会，但只在新页面上恰好有唯一一个同名同角色的控件时。** 例如多步表单里的 "Continue"、"Next"，调用者以为第一次没点上而重点，结果会在新页面上前进一步。这种情况回执第 2、3 行会印出 `Requested: {...}` / `Resolved: {"method":"signature",...}`（`ui_output.py:690-719`），不是悄悄发生的，但首行看不出来。源码推断；Chrome 旧虚拟节点刷新失败的时机需设备。
- **(b) `find "某文字"`。** 主机端 `find` 默认读缓存（`ui_commands.py:755`），设备端只在"下次 find 先补读"置位时才重读（`UiSnapshot.read`，`:94-100`）。`changed` 时不置位，**所以搜的是旧页**。新旧两页都有的文字（GitHub 的 "Issues"、导航项）会返回旧页节点；只在新页上有的文字零命中，主机端会在同一作用域补读一次（`ui_client.py:622-660`，`findRefreshed=true`）。我跑了 `test_ui_reading_delivery.py -k find`，27 例通过（`S/r9/venv9/bin/python -m pytest androidctl/tests/test_ui_reading_delivery.py -q -p no:cacheprovider -k find`），确认这条零命中补读的路径存在。
- **(c) `wait --text/--contains`。** `waitUiCondition` 每轮都调 `ui.sample(run)` 重新读设备（`UiCondition.kt:547-571`），**不受缓存影响**。条件文字只在新页上有，就等到新页出现为止；条件文字两页都有，第一份样本就可能命中旧页，这和缓存无关，是条件选得不好。
- **(d) 直接据正文作答。** 只有旧页上恰好有"像答案"的内容时才会答错。GitHub 题要的是 2023 年 5 月维护者的评论，旧列表里没有，调用者必须进新页。National Rail 的列表项和详情页有重叠字段（时刻、站台），据旧列表作答有可能碰巧对，也有可能缺停靠站。

### B6. 实测里调用者实际怎么做（实测）

所有能识别出的"回执是旧页"的网页回执，下一步如下：

| 运行 / CLI | 回执首行 | 旧页依据 | 调用者下一步 |
| --- | --- | --- | --- |
| `r8-new-10` CLI 19（点列车班次链接） | `changed at content` | 回执标题 "Live departures…"，CLI 20 是 "See details of your selected service"；回执文本和 CLI 18 逐字相同 | CLI 20 `snapshot` |
| `r8-new-10` CLI 33（点 Departures 单选框，会触发跳转） | `changed at content` | 回执里该单选框仍是 `checked="false"`，标题仍是 Arrivals；CLI 34 是 Departures，单选框已选中 | CLI 34 `snapshot` |
| `r8-loading-c2-01` CLI 3（试验） | `changed at content,e211719061:bounds` | 地址栏已变，标题和正文是旧列表 | CLI 4 `snapshot` |
| `r8-fixed-c2-01` CLI 4 | `unsettled at content,…` | 同上 | CLI 5 `snapshot` |
| 其余 28 条（`stale-r9.txt` 里的 `STALE?`，主要是 `r8-new-06` 的 GOV.UK 各步、各题地址栏 `ime` 提交后的回执） | `loading` 或 `unsettled` | 标题与下一条 snapshot 不同 | 都是 `snapshot` |
| `r8-new-10` CLI 31 `back`（`unsettled`，标题还是旧页） | — | 人工看 | CLI 32 `scroll e141559166`，这是网页根滚动容器，跨页常驻，无害 |
| `r8-revised-date-01` CLI 38 `back`（`unsettled`，同上） | — | 人工看 | CLI 39 点 "See 6 tabs"，这是 Chrome 外壳按钮，无害 |

上一轮 `r7-c2-candidate-*` 的 5 条"`changed`+旧页"，下一条也都是 `snapshot`。

**结论（实测）：** 本轮 20+2 次和上一轮 5 次里，没有一次调用者据旧正文继续操作或作答。它是怎么发现的，原始记录里看不出来：`r8-new-10` 的 `native.rollout.jsonl` 里推理内容是空的，只有执行过程中的进度说明。从行为看，"点了链接就补读"像是习惯，与首行无关：标 `changed` 的导航回执一共 22 条，补读的 3 条里有 2 条正好是旧页，读法是调用者看了回执标题。`SKILL.md:86` "Collect a fresh `snapshot` for a transition" 正好覆盖这种情形；`observations.md:140-142` "changes do not prove causality or business readiness" 比较抽象，我不认为是它在起作用。

这一点不能外推到"缓存不会误导"。样本只有 8 次，都是同一个执行模型，题目也都要求进新页读细节。

### B7. 该不该挡合入，要不要做最小处置

**判断：不挡合入。** 理由：这是基线以来就有的限制，不是本轮造成的；本轮出现频率（标 `changed` 的网页导航回执里 2/22）不高于上一轮；实测中调用者 8/8 都补读了；剩下的风险（(a) 找回点到新页同名控件、(b) `find` 搜到旧页）都要调用者先忽略标题不对，再做第二个错误动作，才会出错。另外，(a) 会在回执第 2、3 行印出 `Resolved`，(b) 零命中时会自动补读。

设备端现成的信息：被点节点的 `targetUrl`（`NodeFacts.kt:103`）；窗口目录里的 `title`（`ObservedChange.directory`，`ObservedChange.kt:229`），Chrome 的窗口标题就是页面标题；地址栏的值是 Chrome 专有的节点，没有通用标识。

选项：

- **A：产品不改，如实交付限制（推荐）。** 在交付材料的已知限制里写具体："网页应用在页面内跳转时，标了 `changed` 的回执可能还是上一页；回执的 `screen title` 和地址栏是最快的核对办法；`find` 在这时搜的是那份旧树。" 好处：不加规则，符合用户"不为少见情形堆规则"的方向，现有指引已经让调用者每次都补读。代价：首行继续偶尔说 `changed` 而正文是旧的；(a)(b) 两条窄风险保留。验证：无需。
- **B：点的是带 `targetUrl` 的链接、窗口标题没变时，把 `changed` 降成 `unsettled`。** 约 10 行，放在 `navigationSettlement` 里，再加 1–2 个测试。好处：本轮 3 条里覆盖 2 条（GitHub、National Rail 班次链接），上一轮 5/5 也能覆盖；降级之后"下次 find 先补读"会置位，(b) 的风险随之消失；首行变成 "page may still be transitioning"。代价和误伤：又往那块规则里加了一条（取-14 已经说它收益薄）；漏掉单选框或按钮触发的跳转（`r8-new-10` CLI 33）；页内锚点、打开弹层的链接、标题本来不随跳转变化的网页应用，会从 `changed` 变成 `unsettled`，代价只是多一次补读，不会给出错误结果。不延长采样，所以回执正文仍然是旧的，只是标签诚实了。验证：GitHub 题和一道网页应用题各跑 1 次，需设备。
- **C：只改指引，在 `SKILL.md` 加一句"网页点链接后，先核对回执的页面标题再读正文"。** 好处：零代码。代价：每个调用者每次都要多读一句；实测里调用者已经这么做了，收益看不到；还违反"新增句子要附真实记录"的精神（这里的真实记录恰好说明不需要）。不推荐。
- **D：导航类点击不因 `CHANGED` 提前结束，跑满 1500 毫秒，或者在网页里延长。** 不推荐。"`changed`+旧页"那几条 CLI 耗时 1.6–1.8 秒，正常跑满观察期的点击是 2.0–2.3 秒，提前结束只省下约 0.3–0.5 秒，跑满也未必能等到网页应用渲染（下一条 snapshot 在 5–10 秒之后，看不出新页是什么时候出现的）。试验的 3 秒方案本来就碰不到这种情形。

**为什么推荐 A 而不是 B。** B 是唯一便宜而且有实际好处的产品改动，但它解决的是"标签不诚实"，不是"正文是旧的"。而调用者实际上不依赖标签，依赖的是标题和"跳转就补读"这句指引。决定文件把缺-2 挂在观察时间试验上，可那个试验按设计碰不到这种情形，这条决策链本身有问题。现在就该把缺-2 归为"已知限制，如实交付"，不要再找新机制。用户如果想在合入前给缺-2 一个明确了结，B 是上限，不要比 B 更多。

---

## 三、核对过、没有问题的地方

- `0de1582` 的 `TreeCollector`、`UiBudget.sampleDeadline` 改动：窗口目录只生成一次，从 `prepareCollection` 交给采集器；截止来源（`collectionCutoff`）跟随实际选用的截止。连接和枚举的耗时不会重新拿到 3 秒额度（`UiBudget.kt:64-84`、`UiBackend.kt:415-436`）。没有发现问题。
- 缺-4 连带改的 `SettledSamples.accept`（`UiPostAction.kt:280-282`）：没有基准、又没有应用窗口时，带加载指示的完整系统树也算进"相同计数"。这样纯系统画面才能结束；分类时 `loading` 仍然报出（`classification` 先判加载）。没有问题。
- `observations.md:145-151` 新写的两句（同窗口用普通截止、两份相同的无应用窗口样本可以结束）与源码一致。
- `SKILL.md:90` 新加的"长网页用浏览器的页内查找"：`r8-revised-date-01` 里调用者确实用了 Chrome 的页内查找（CLI 15–37）。它的效果归另一份子评审，这里只确认这句没有说错。
- REF 找回成功时不是悄悄发生：`ui_output.py:690-719` 会在首行之后印出 `Requested` 和 `Resolved`（契约样本见 `androidctl/tests/test_wire_contract.py:244`）。
- 实施方的交付文字（`deliverables/r8-candidate.md` 第 45、54 段）明说"旧正文交付（缺-2）没有被消除"，没有把一句文档当成已修；`EVIDENCE_GUIDE.md` 给的四个原件入口和我核对的一致。补充一条：实施方没写的是，`r8-fixed-c2-01` CLI 4 那次标的是 `unsettled`，不是 `changed`。

## 四、发现清单（每条带合入判断）

| 编号 | 类别 | 内容 | 依据 | 挡合入？ |
| --- | --- | --- | --- | --- |
| 141-1 | 核对无误 | 第三段同窗口不放宽；网页导航动作无一丢失动作后的树；长页点击 3.8–5.1 秒降到 2.0–2.9 秒 | 实测 + 源码 | 否 |
| 141-2 | 核对无误 | MF-1、MF-2 关闭正确 | 源码 | 否 |
| 141-3 | 证据不足（窄） | 缺-4 在"应用窗口在两份相同的纯系统样本之后才出现"时会提前结束 | 源码；需设备 | 否 |
| 141-4 | 确定缺陷（基线遗留，即缺-2） | 网页应用页面内跳转时首行写 `changed`、正文是旧页；采样拿到 `CHANGED` 就结束，导航分类规则覆盖不到 | 实测：本轮 2 次普通、1 次试验；上一轮 5 次；源码 | 否（推荐 A；B 为上限） |
| 141-5 | 设计取舍 | `changed` 不让"下次 find 先补读"置位，旧页上 `find` 命中两页共有的文字时返回旧节点 | 源码 `UiSnapshot.kt:113-115` | 否（选 B 会顺带消除） |
| 141-6 | 设计取舍 | 在旧页回执上重点旧编号，可能经找回点到新页上唯一的同名同角色控件；会印 `Resolved`，首行看不出 | 源码；需设备 | 否 |
| 141-7 | 设计意见 | 缺-2 挂在观察时间试验上，可试验只看加载指示，碰不到网页应用的页面内跳转，这条决策链从一开始就不成立。今后同类问题不必再等延时试验 | 源码 + 试验补丁 `source-03.diff` | 不适用 |
| 141-8 | 设计取舍（`fill --submit`） | 窗口身份取自聚焦之前，提交后输入法还在时按"变了"放宽，可能多等 | 源码 | 否 |
