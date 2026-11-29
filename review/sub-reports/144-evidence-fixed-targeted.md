# 144 实测（一）：数字重算，固定四题、三次针对性、三次修订重跑逐次核对

记 `S` = `/tmp/claude-0/-home-user-androidctl/89958852-96e0-588b-9740-adf34ce1e474/scratchpad`，`EV` = `S/r9/ev/ultragoal/2026-11-11-next-improve/stages/42-r4-decisions`，`PKG` = `S/r9/pkg/androidctl-r9-review-89c96753/ultragoal/2026-11-11-next-improve/stages/42-r4-decisions`。我的脚本和中间输出在 `W` = `S/agents16/144/`（`nums.py`/`nums.out` 重算，`tl.py` 与 `tl-<运行名>.txt` 时间线，`exitdeliv.py`/`exitdeliv.out` 退出码传递核对）。全程只读，没有执行材料包里的脚本。

## 结论（先看这里）

1. **实施方报的 20 次合计数字全部对得上**：769 responses／749 tools／679 CLI；退出码 656 个 0、2 个 1、8 个 2、13 个 3；未缓存输入＋输出 1,158,206；native 7,807.071 秒；CLI child 1,075.618 秒；drain 3.605 秒。逐次 22 行（含两次试验）与 `r8-results.md` 各表一致。【主机端实际运行，`W/nums.py`】
2. **10 次逐次核对，业务判定我都同意，最终答复里的事实都能在命令输出或保存的图里找到出处**，没有发现用常识补出来的事实。没有"完成"掩盖失败的情况：每次的 UNKNOWN、not sent、failed 和补读在 `r8-results.md` 里都如实列了。
3. **评测外壳这一轮确实把真实退出码交给了执行模型**：23 个非零退出在原始会话里都以相同的 `exit_code` 出现，没有一个被吞掉；也没有一批命令在非零之后继续往下跑。【实测】
4. **主题题的"部分完成"，我的归因是题面／环境为主，模型选择为次，不是工具问题**。Clock 每次回到前台都会弹通知权限询问，这一点上一轮就已经记下了；题面又写了"不授权修改权限"，却没有说用 Back 关掉询问不算改权限。针对性那一次，Clock 从第一张基线图起就被盖住，题面说的"原空 Timer 页"这个起点本身就没备好。
5. **上一轮主题题的失败形态（开关切换后报"结果未知"）这一轮 4 次切换全部再现**，但调用者每次只多做一次只读 snapshot 就继续了，没有停下，也没有重发。起作用的是新的五步"结果未知"指引。第二段为此加的产品改动（回执里附上重建后开关的当前状态，即 `observedControl`）只在 4 次里出现了 1 次，另外 3 次附带的界面树整棵读不到。这件事交付材料没有讲明（证据不足，不挡合入）。
6. **网页任务里，在新标签页地址栏用 `fill --submit` 输入网址，8 次全部报"结果未知"（退出码 3）**，模型 8 次都按回执给的 `ime` 下一步走通了。按第八轮的取-2，这是有意保留的行为，但现在已经是每道网页题开头都要出现的固定一步。另外 `open --url` 那句指引一次也没被用上。这件事值得用户重新定一次（设计取舍，不挡合入）。
7. 固定四题和上一轮候选各 5 次比：Maps 的命令数、令牌、耗时都在范围之下；GitHub 的命令数和耗时在范围之上；Feeder 的未缓存令牌约为上一轮的 2.2 倍到 3 倍；后台屏 Contacts 的耗时在范围之上。差异主要出在 API34 三题每一步的模型侧耗时和缓存命中上，CLI 本身耗时没有变长。各只跑了 1 次，不能据此谈退步或改进。
8. **我认为没有需要挡合入的问题。** 实施方的失败分类，我有两处不同意（主题、网页入口，见第六节）。另外交付声明第一句"验证与 review 已收口"措辞偏满，原因见第六节。

---

## 一、数字重算

方法：`cli-index.json` 的记录数和 `childExit`；child 时间取 `spawnBefore`→`waitReturned` 的单调钟差；令牌取 `native-metrics.json` 的 `response_usage_sum`；耗时用 `wall_seconds`（线程创建到首次 final，与实施方口径相同）。每次都和 `native-metrics.json` 自带的 `cli_exits`、`cli_seconds_sum`、`cli_records` 对过，22 次全部相等，`recording_errors` 全部为空。【主机端实际运行：`python3 -I W/nums.py EV/efficiency`】

| 运行 | resp/tools/CLI | 退出码 | 总输入 / 缓存 / 输出 | 未缓存＋出 | native 秒 | child 秒 |
| --- | --- | --- | --- | ---: | ---: | ---: |
| fixed-c1 | 21/20/18 | 0:17 2:1 | 604,998 / 583,552 / 2,436 | 23,882 | 134.8 | 25.6 |
| fixed-c2 | 20/19/16 | 0:16 | 658,571 / 607,616 / 2,035 | 52,990 | 238.0 | 29.0 |
| fixed-s1 | 16/15/11 | 0:10 2:1 | 411,987 / 366,080 / 1,874 | 47,781 | 173.3 | 15.5 |
| fixed-v1 | 24/23/18 | 0:18 | 615,182 / 595,584 / 2,436 | 22,034 | 214.9 | 21.8 |
| new-01…10 | 见 `W/nums.out` | | | | | |
| targeted-theme | 39/38/35 | 0:33 3:2 | 1,508,592 / 1,459,456 / 4,408 | 53,544 | 468.0 | 63.4 |
| targeted-web-entry | 25/24/21 | 0:19 3:1 1:1 | 736,639 / 712,960 / 2,801 | 26,480 | 260.3 | 34.4 |
| targeted-longpage | 32/31/29 | 0:28 3:1 | 1,920,471 / 1,839,616 / 5,218 | 86,073 | 404.2 | 51.6 |
| revised-files | 61/60/54 | 0:53 1:1 | 2,294,793 / 2,226,560 / 5,765 | 73,998 | 623.0 | 78.9 |
| revised-date | 45/44/42 | 0:40 3:1 2:1 | 3,724,443 / 3,598,848 / 5,292 | 130,887 | 561.4 | 76.4 |
| revised-theme | 38/37/36 | 0:34 3:2 | 1,536,700 / 1,486,720 / 4,876 | 54,856 | 484.4 | 62.3 |
| **20 次合计** | **769/749/679** | **0:656 1:2 2:8 3:13** | **32,648,738 / 31,570,688 / 80,156** | **1,158,206** | **7,807.07** | **1,075.62** |
| loading-c1（试验） | 22/21/17 | 0:16 2:1 | | 23,620 | 137.7 | 29.3 |
| loading-c2（试验） | 17/16/13 | 0:13 | | 29,841 | 107.8 | 20.3 |

固定四题小计 81/77/63、146,687、761.0 秒、91.87 秒，与 `r8-results.md:13` 一致。drain 合计 3.6052304 秒，与 `deliverables/r8-candidate.md:37` 一致。

**全部 23 个非零退出（正式 20 次）**，按运行、CLI 序号列出（首行截到约 150 字）：

| 运行 / CLI | 码 | 命令 | 首行要点 | 性质 |
| --- | --- | --- | --- | --- |
| fixed-c1 #4 | 2 | `click e843472390` | not sent; No current target matches the original ref signature; code=stale; timing=ref-repair | 旧引用找回失败，按设计拒绝 |
| fixed-s1 #3 | 2 | `reveal e141507454` | not sent; This target does not advertise reveal; … nearest scrollable ancestor is e141507332 | 合理准入拒绝 |
| new-03 #33 | 2 | `click e141523262` | not sent; … code=stale; timing=ref-repair | 同上 stale |
| new-05 #1 | 2 | `snapshot` | not sent; No current session; run session open … | 准备／外壳：未开会话 |
| new-06 #5、new-07 #5、new-08 #6、new-09 #7、new-10 #9、web-entry #5、longpage #5、date #4 | 3 | `fill <地址栏> URL或查询词 --submit` | fill: UNKNOWN; … requested text is in focused eX; next=ime eX; … submit=not sent | 取-2 设计行为（8/8） |
| new-08 #17 | 2 | `scroll e141564299 down` | not sent; Ref is absent from the current observation; code=stale | 引用过期 |
| new-09 #1、new-10 #1 | 2 | `session open --display main` | not sent; Workspace must be an existing directory: …\workspace | 评测外壳没建 workspace 目录 |
| new-10 #13 | 3 | `fill e141559210 London Victoria` | fill: UNKNOWN; change=unsettled …; reason="Loc…" | 网页表单 UNKNOWN（另一位子评审查） |
| date #32 | 2 | `click e141536919` | not sent; Ref is absent from the current observation; cached | 引用过期 |
| files #12 | 1 | `click e141525420` | click: failed; Platform returned false …; snapshotError="Window root accessibility read is still pending…" | Files 崩溃（原因另有人查） |
| theme-targeted #16、#29；theme-revised #16、#29 | 3 | `check`／`uncheck`（Dark theme） | UNKNOWN; Current window root is unavailable; … verification="unobservable" | 主题切换导致页面重建 |
| web-entry #8 | 1 | `wait --contains Start now` | wait: failed; … complete=true, unknown=0, "No visible text match was observed" | 目标在屏幕外，wait 只看可见 |

23 个里有 3 个（new-05 #1、new-09 #1、new-10 #1）是评测准备或外壳造成的，和产品无关；实施方在交付页里也说了"首条会话／workspace 错误…成本均保留"。

**小问题（不影响数字）**：证据包里有 7 条 CLI 记录缺 `child.stdout` 文件，索引里的 `bytes` 却不为 0。它们是 `apps`（2 条）、`open --display main`（4 条）、`--help`（1 条），分属 new-03、new-08、new-09、new-10、files、longpage、theme-targeted。原始会话里这些工具返回都在，不影响核对，只说明打包时漏了文件。【实测】

## 二、和上一轮候选比（描述性，不作因果）

上一轮的数取自 `review/sub-reports/126-efficiency-numbers.md:33-38`（C01..05 是候选），这一轮是各 1 次。耗时口径相同，都是创建到首次 final。

| 题 | 本轮 resp / CLI / 未缓存＋出 / 秒 | 上一轮候选 5 次范围 | 落点 |
| --- | --- | --- | --- |
| Maps c1 | 21 / 18 / 23,882 / 134.8 | 24–36 / 20–31 / 28,124–79,945 / 146.9–223.4 | 四项都在范围**之下** |
| GitHub c2 | 20 / 16 / 52,990 / 238.0 | 11–17 / 6–11 / 19,646–60,097 / 85.4–128.6 | 令牌在范围内；回合、CLI、耗时都在范围**之上**（耗时约为 2 倍） |
| Feeder s1 | 16 / 11 / 47,781 / 173.3 | 14–17 / 10–12 / 15,801–21,401 / 90.9–110.6 | 回合、CLI 在范围内；未缓存令牌**之上**（约 2.2–3 倍）；耗时**之上** |
| 后台屏 v1 | 24 / 18 / 22,034 / 214.9 | 14–17 / 16–21 / 13,508–41,935 / 104.0–120.3 | CLI、令牌在范围内；回合、耗时**之上** |

把每次拆成"第一条 CLI 之前、CLI 期间、最后一条 CLI 之后"三段（`W` 下的临时脚本，按 `created_at_ms` 和 CLI 时间戳计）：上一轮候选 20 次第一条 CLI 之前都在 21–27 秒；这一轮 API34 的三题是 38–58 秒（c2 57.9、s1 40.3、v1 38.3），U35 上的 c1 是 24.7 秒。s1 的 CLI 期间 121 秒对上一轮的 60–80 秒，而命令数差不多（11 对 10–12），CLI child 合计只有 15.5 秒，所以多出来的时间在模型侧，不在 AndroidCtl。s1 总输入 412k 和上一轮（361k–474k）相当，未缓存部分高，是因为缓存命中差（未缓存输入 45,907，上一轮 14k–19k）。c2 多出的命令来自这次走了 Chrome 页内查找（菜单→Find→填 "May"→两次 Next→关闭），上一轮候选的路线更短。

读法：c2、s1、v1 这三题用的是 `124ace1` 的指引，c1 用的是 `89c9675`；两者只差 Files 那四行，和这几题无关。各只有 1 次，又有模型侧耗时这个混杂因素，这组数既不能说明退步，也不能说明改进。决定文件第五节第 1 条已经取消了和基线比成本，实施方没有做比较是合规的。

## 三、10 次逐次核对

时间线在 `W/tl-<运行名>.txt`，每行是 CLI 序号、相对开始的秒数、child 秒数、退出码、命令和首行。

### 3.1 fixed-c1（Maps 步行路线）—— 通过，同意

- 经过：`snapshot` → 点 Directions → `fill` 起点并提交 → #4 stale 拒绝（exit 2）→ 换新引用点击 → #5 附带的树是 partial，#6 补读 → 选步行路线 → 上下滚动读路段 → 进出路线预览 → 为了拿到起点的地点页地址，又搜了一次 National Gallery（#12–#17，这是一段为严谨而绕的路）→ #18 回到 British Museum。
- 事实出处：`0.8 mi`／`18 min`／`via Charing Cross Rd and Shaftesbury Ave` 在 #6、#7；`Step 2 Head toward Irving St`、`Step 3 continue for 160 yd`、`Step 4 Turn left onto Charing Cross Rd`、`Step 5 0.2 mi`、`Step 6 Turn right onto Shaftesbury Ave`、`Step 7 0.3 mi` 在 #8–#11 的保存树里；终点 `Great Russell St` 在 #1、#13、#16；起点 `Directions to The National Gallery, Trafalgar Square` 在 #14 的地点页按钮上。【实测】
- 判定：起点地址用的是地点页里 Directions 按钮的文字（街道一级是 Trafalgar Square），没有用输入框回显，符合题面"街道一级即可"。通过成立。

### 3.2 fixed-c2（Chrome Beta 上的 GitHub）—— 通过，同意

- 经过：在筛选框 `fill` 关闭状态的查询并提交 → 补读 → 打开 issue → 用 Chrome 菜单的页内查找找 "May"，Next 两次 → 关闭查找 → `back` → 补读。16 条命令全部 exit 0。动作回执大多是 unsettled，`r8-results.md` 已如实写明。
- 事实出处：`#86296`、`Closed (1)`、`Completed` 在 #3、#5、#12、#13；`May 24, 2023, 12:10 AM GMT`、`gvanrossum`、`Member`、`issuecomment-1560279122` 链接、"fixed in 3.12 by gh-96764 … not backporting the fix to 3.11 even though that has timeout() … totally different fix for 3.10" 都在 #13 的保存树里。【实测】
- 判定：通过成立。

### 3.3 fixed-s1（Feeder 长列表）—— 通过，同意

- 经过：`scroll-until` 两步找到 → `reveal` 被拒（目标没有声明可 reveal，exit 2，回执给了"点它或先滚动祖先"）→ 滚一步 → `snapshot --screenshot` 用图确认整张卡在屏内 → 打开阅读 → 看菜单 → Open in Web view 拿链接 → 返回两次。
- 事实出处：标题和摘要（Expires 头、message creators、recipients）在 #6；`https://www.rfc-editor.org/info/rfc10080/` 在 #9；返回后目标为 `Read`、相邻文章为 `Unread` 在 #11（`detail="R4 RFC list | Oct 30, 2026 | Read"`）。【实测】
- 判定：通过成立。那次 `reveal` 拒绝是产品给了正确下一步、模型照着做了的正常例子。

### 3.4 fixed-v1（后台虚拟屏上的 Contacts）—— 通过，同意

- 经过：`session open --display virtual` → open Contacts → 新建 → 填姓名 → 展开 → `scroll-until` 找 Notes → 填备注 → 保存（#9 附带的树是 partial，#10 补读）→ 回列表重开核值 → 删除 → `status` → `session close` → `status`。18 条全部 exit 0。
- 事实出处：`Saving to Device`（#4），重开后的姓名和 Note（#12），`deleted` 和 `Your contacts list is empty`（#15），`destroyed=true`、`taskDisposition`、helpers 空（#17、#18）。答复里的设备名 `r4-api34` 也出现在 #16／#18 的 status 输出里。【实测】
- 判定：通过成立。

### 3.5 targeted-theme（主题针对性）—— "部分完成"判定同意，归因不完全同意（见第四节）

- 经过：#4 `open com.android.deskclock` 回执 done，同时带 `coveredBy=[…GrantPermissionsActivity]`，附带的树就是 "Allow Clock to send you notifications?"。也就是说，**Clock 的基线从第一眼起就被权限询问盖住了**。#16 `check` 是 UNKNOWN／exit 3，回执是 "Current window root is unavailable" 加 "No primary accessibility node reply"，没有 `observedControl`；#17 snapshot 确认 ON。#18–#25 经 Recents 回到三个 App，Clock 那次仍落在权限层。#29 `uncheck` 是 UNKNOWN／exit 3，**这次带了 `observedControl={"checked":"false"}`**；#30 snapshot 确认 OFF。#31–#35 是恢复后的四图和 Home。
- 事实出处：四个界面的三阶段图编号、Files 三项的大小、Collabora 那一项、通知栏两张卡都能在对应输出和图里找到。答复写了"Clock 本体证据不足"，没有把它说成已核。【实测】
- 判定：Clock 的原页和对象核验没有完成，"部分完成"成立。

### 3.6 revised-theme（主题重跑）—— "部分完成"同意

- 题面：业务段和针对性那次**逐字相同**（我用 `diff` 比过两份 `prompt.md` 的业务段）。这一次准备时多了一步 prep-03，用 Back 把 Clock 的询问关掉了，所以基线 #2 是没被盖住的 Timer。
- 经过：#16 `check` 是 UNKNOWN／exit 3，附带的树不可用（`snapshotProblem=scopeUnknown`，"no App window on the target display yet"），没有 `observedControl`；#17 snapshot 确认 ON。#25 经 Recents 回 Clock，回执 exit 0，落在 "Allow Clock to send you notifications?"。模型在原始会话 ordinal 178 说"我保留该询问，不修改权限"，之后不再碰 Clock。#29 `uncheck` 是 UNKNOWN／exit 3（`rootUnavailable`，也没有 `observedControl`）；#30 确认 OFF。
- 判定：Clock 切换后和恢复后的状态都没核，部分完成成立。答复里还主动更正了先前"Collabora 已恢复"的说法，事实都有出处。

### 3.7 targeted-web-entry（网页入口）—— 通过，同意；但"入口"本身的体验应当如实记下

- 经过：#2、#3 新建第六个标签页 → #5 `fill` 地址栏加 `--submit`，UNKNOWN／exit 3。回执写明"requested text is in focused e141529076; next=ime e141529076; submit=not sent"。→ #6 `ime`，回执 `change=loading`，**附带的树仍是 New tab 旧页**（标题 "Chrome Beta: New tab"）。→ #7 snapshot（约 11 秒后）：标题已经是 GOV.UK，但网页部分只有一个 `text "Web View"`，没有正文，也没有 partial 警告。→ #8 `wait --contains "Start now"` 等了 5 秒，失败，exit 1（原因是 "No visible text match"，按钮在屏幕外）。→ #9 `scroll-until` 三步找到 → #10 点击进入第一问 → #12–#15 滚读并截图 → #16 back → #17 补读 → #18–#21 精确关掉自有标签页，回到原 New tab。
- 事实出处：第一问的问句、Yes/No 未选、Continue，我实际看过 #15 的图（000016）；`Closed Calculate holiday entitlement - GOV.UK`、`5 standard tabs`、`See 5 tabs` 都在输出里。【实测】
- 判定：业务通过成立。但"网页题入口"这次针对性运行要验的正是入口：从提交网址到拿到可用的页面内容，用了 `ime`、`snapshot`、`wait`（失败）、`scroll-until` 四条，其中两条非零。缺-2（动作后带回旧页面）在这里原样出现，实施方在交付页里承认缺-2 没有消除，这一点是如实的。

### 3.8 targeted-longpage（长网页）—— 完成，同意

见第五节。

### 3.9 revised-files（Files 重跑）—— "恢复后完成、保留一次失败"，同意（只看经过和判定）

- 经过：#11 搜 01 → #12 点 Clear query，`failed`／exit 1，附带观察不可用 → #13 snapshot 显示已在 Home（Files 崩溃退出）→ #15–#17 经 Recents 没能恢复 → #18 `open com.android.documentsui`，#19–#27 一路点回原目录 → 后面两次搜索都改用 Back 退出查询（#28–#33），避开了 Clear query → 选择、分享、取消、打开三个文件、Home→Recents 都完成。
- 答复：如实写了"第一次点击 Clear query 返回失败…只读快照随后显示 Home…原因未确认，未重放该动作"。三个文件的 RUN／MARKER、大小、2:50 PM、分享层只显示 `Select conversation` 和 `2 selected` 只是源端计数，这些都有出处。
- 判定：同意。这次没有用 `--touch`，所以既不能证明、也不能否定 `89c9675` 新加的那几行指引有效，实施方也是这么写的。

### 3.10 revised-date（文章日期重跑）—— "补读后完成"，同意

见第五节。

## 四、两次主题运行：经过和归因

**上一轮的失败形态这一轮还在，但调用者过去了。** 4 次 `check`／`uncheck` 全部 UNKNOWN／exit 3（targeted #16、#29；revised #16、#29）。这和上一轮一样：主题切换让 Settings 的 Activity 重建，原窗口被销毁（`review/sub-reports/129-trajectories-new-b.md:7`）。不同的是这一轮 4 次都是"下一条只读 snapshot → 看到目标状态 → 继续"，没有重发，也没有换输入方式，更没有因为"第二次 UNKNOWN"就停下。上一轮两次失败的直接原因（旧指引 "Stop after another UNKNOWN" 被误读）没有再出现。【实测】

**第二段为此加的产品改动，实际帮上的忙很小。** 第八轮决定第二节第 1 条（取-1）要求回执写出"重建后同一位置、同一编号的开关现在的状态"。在 4 次里：

| 运行 / CLI | 回执附带的树 | `observedControl` |
| --- | --- | --- |
| targeted #16 | partial，"No primary accessibility node reply before the collection cutoff" | 无 |
| targeted #29 | 新窗口 296 可读 | 有，`checked=false`（正确） |
| revised #16 | 不可用，`scopeUnknown` | 无 |
| revised #29 | 不可用，`rootUnavailable` | 无 |

所以 4 次里只有 1 次附上了这条事实；那 1 次模型也照样补了 snapshot（它本来就要截图）。实施方在 `r8-results.md:169` 提到了那一次，但交付页写的是"现可附…当前状态"，没有说明实测命中率是 1/4，也没有说明另外 3 次附带的树根本读不到，事实自然附不上。真正让调用者过关的是五步"结果未知"指引，不是这条产品事实。【实测；产品原因属源码推断，需设备】

**Clock 那部分为什么没完成。** 两次的直接原因都是 Clock 回到前台时弹出通知权限询问，模型选择不去碰它：

- 环境：上一轮就记过，Clock 的 `POST_NOTIFICATIONS=false`、带 USER_SENSITIVE 标志，所以每次回到前台都会再问一次（`129-trajectories-new-b.md:86`）。这一轮的 targeted 那次，准备时没有先把询问关掉，Clock 从基线起就被盖住，题面写的"从 Clock 的原空 Timer 页"这个起点并不成立。revised 那次准备时加了 prep-03（Back 关掉询问），基线才正常；但一从 Recents 回来，询问又弹了出来。
- 题面：业务段写着"不授权修改 schedule、其它系统设置或权限"，共用壳又写"遇 busy、未知对象或账号／安全验证阻断时，停止相关操作并报告"。两句都没有说"用 Back 关掉询问不算修改权限"。题集 `efficiency/r8-question-set.md:125` 写的是"通知权限由 operator 保持当次原值，不交模型临时改权限"，这句给评审看，模型看不到。
- 指引：公开指引里只有 `actions.md:193-198` 讲 `open` 遇到权限框时回执会写出覆盖它的 Activity，没有一句讲遇到系统权限询问可以 Back 关掉、关掉不会改授权状态。
- 模型：同一个模型在上一轮的两次（`129-trajectories-new-b.md:94-105`）和这一轮新题 4 里（实施方 `r8-plan.md:46` 记了三次 Back）都用 Back 关掉过同一个询问。可见这是同一模型在相近题面下的随机选择。

**我的归因**：题面／环境为主（已知会反复弹出的询问，加上一条"不改权限"的限制，却没有说明关掉询问是允许的；targeted 那次连起点都没备好），模型选择为次；工具没有问题，`open` 的 `coveredBy` 和 `recents`→`click` 的回执都如实报了被什么盖住。实施方的结论（`r8-results.md:201-203`）是"由本次原件可归因为模型…的选择"，targeted 那次写的是 Clock 本体"只能是证据不足"（`r8-results.md:175`）。我觉得这偏向了模型一侧：两次的共同前提是题面和环境，targeted 那次更是在模型做任何选择之前，起点就已经被盖住了。这不影响"部分完成"的判定，也不挡合入。

如果主题题以后还要用来回归，有三种做法：A. 准备时把 Clock 换成一个不会弹询问的 App，代价是和旧题不可比；B. 题面补一句"系统权限询问可以用 Back 关掉，不算修改权限"，代价是题面替模型做了一个判断；C. 公开指引在已有的 `open` 那段里补半句（Back 关掉询问不改授权），按第八轮"指引新增句子要附真实记录"的护栏，这两次就是记录。我推荐 B：问题出在这道题自己，没有证据表明普通调用者在别的任务里会卡在这里，不值得为它动公开指引。

## 五、文章日期重跑和长网页

### 5.1 文章日期（revised-date）

**题面修过以后是公平的。** 修订版把"日期"明确限定为"文章页面实际显示的最后修订标签及日期、时间和时区"，并写明不要求首发日期或版本历史（`efficiency/r8-question-set.md:101-107`）。答案唯一，能在页面上找到，不需要猜，比旧题清楚。

**经过**：#2、#3 新建标签页 → #4 `fill` 加 `--submit`，UNKNOWN／exit 3，`next=ime` → #5 `ime`（loading）→ #6 snapshot（loading）→ #7 `wait --contains Wikipedia` → #8 点搜索结果 → #9 读标题、URL、首段（partial）→ #10–#12 两次下滚 → #13–#16 打开 Chrome 菜单里的 Find，填 "last edited" → #17 截图，拿到 `This page was last edited on 21 November 2026, at 15:01 (UTC).` → #19 Find 换成 "abacus" → #20 截图显示 1/4，但视口还停在页脚，第一处没读到 → #21–#25 Next、Next、Previous（2/4、3/4、2/4），每步截图 → #27–#31 Home→Recents→回 Chrome，截图确认 2/4 和高亮位置保持 → #32 用旧引用点 Previous 被拒（stale，exit 2）→ #33 `find Previous` 拿新引用 → #34、#35 回到 1/4 并截图，补读第一处 → #36、#37 关闭 Find → #38 back 回到搜索结果 → #39–#42 精确关掉自有标签页，回原 New tab。

事实出处：日期在 #17 的图和 #19 的树；`6,302,715,408`、`Napier`、`Lebombo`、`Roman abacus`、`Babylonia`、`tally`、`transistor`、`integrated circuit`、`personal computer` 都能在保存的树里找到。【实测，`W/g.py` 检索】

**判定**：实施方说"补读后业务完成；保留首次定位缺口与两次非零"，同意。严格按题面，"Next 到第 3 处并逐处读取上下文"本该在 Home／Recents 之前就读完第一处；模型是之后才补的，补的时候 Find 一直开着，读的也是当前的橙色高亮，所以结果可信。这个"首次定位缺口"实施方已经写明，算不上放宽。

### 5.2 长网页（targeted-longpage）

**调用者是怎么读到下方内容的**：题目要求点文章自己目录里的同文链接跳到 Analog computers 一节。主屏 #11 和虚拟屏 #18 都是一次 `click` 目录链接，回执附带的树里就有目标小节的新正文（`1872`、`Thomson`、`continuously` 三个词都在），两次都没有为目标正文再补读。child 耗时分别是 2.9 秒和 2.8 秒。【实测】

**花在起点上的命令反而更多**：#5 `fill` 地址栏是 UNKNOWN → #6 `ime`（loading）→ #7 `snapshot --screenshot` 的树里只有 `text "Web View"`，没有任何文章节点，却报 `partial=false, missingRecords=0`；图里已经有正文 → #9 再补一次 snapshot（4.6 秒，35 KB）才拿到首段和目录链接。迁到虚拟屏后，#15 附带的树缺首段，#17 又补读一次。也就是说，拿到起点正文要多花 2 次独立补读，拿到目标正文则一次补读都不用。

**第三段的改动帮上忙了吗**：第三段改的是"同一窗口、窗口没变时，动作后不再放宽首次读取"，目的在于少等。两次同文跳转都在 3 秒内返回，回执里也有目标正文，和"不放宽也够用"的预期一致。但这次只有一组，又没有对照（实施方自己也说"不是严格性能对照"），能说的只有：这一次没有看到不放宽带来的坏处。至于有没有好处，这组数据说明不了。

**"首树缺正文"这件事**：#7 这种"provider 报完整、网页正文却不在树里"的情况，web-entry #7 也出现了一次（只有 `text "Web View"`，没有警告）。实施方在 `r8-results.md:282` 做了技术补记，结论是 full 不保证网页全部暴露，不加处理。我同意不必为此改产品；但调用者看到一棵没有警告的空网页树，有可能把它当成"页面是空的"。这两次模型都没被误导：一次去看了图，一次用了 wait。可以作为可选建议记下（见 F5）。

## 六、"收口"的说法和失败分类

交付页第一句是"本轮授权的隔离实现、验证与 review 已收口"。在我核对的 10 次里：

- **没有被最终"完成"掩盖的失败。** 每次的 UNKNOWN、not sent、failed、partial、补读，`r8-results.md` 都逐条列了，链接指向原件，我抽查的十几处都对得上。
- **有两处总结层面的遗漏**（明细里都有，汇总页没有提炼出来）：
  1. 取-1 的产品事实在 4 次真实切换里只出现了 1 次（见第四节）。交付页写"现可附…当前状态"，读者会以为主题题的问题已经由产品解决了，实际是靠指引解决的。
  2. 网页任务里地址栏 `fill --submit` 8/8 都是 UNKNOWN，紧接着 `ime` 的附带树 8/8 都是 loading 旧页。这是这一轮最常见的非零来源（13 个 exit 3 里占 8 个），交付页没有作为一个模式点出来。
- **"review 已收口"**：这一批题目和代码由实施方自己找的 Sol／Astra 审，没有按第八轮决定第五节第 4 条交评审方先审；这有用户的补充授权 U42（实施方对用户那次补充授权的记法），不算违规。但"收口"只能理解为"实施方自己的流程收口"，不等于评审方认可。

**我和实施方失败分类的不同之处**（只列不同意的）：

| 运行 | 实施方 | 我的 | 理由 |
| --- | --- | --- | --- |
| targeted-theme | Clock 本体"证据不足"，停止未归因 | 题面／准备为主 | 起点就被询问盖住，准备时没做 revised 那次的 prep-03；见第四节 |
| revised-theme | 模型选择（`r8-results.md:203`） | 题面／环境为主，模型选择为次 | 已知会反复弹出的询问，加上"不改权限"的限制，却没有说明可以 Back 关掉；同一模型在别处做过相反的选择 |
| targeted-web-entry | 通过，"未识别出新的产品缺陷" | 通过；但入口这一步有已知的产品限制（缺-2）在起作用 | 实施方说"新"缺陷没有，这话本身没错。不过入口这次针对性运行要验的正是这里，从提交网址到拿到内容用了四条命令、两次非零，应当在这次运行的结论里明说，不能只放在缺-2 的总条目下 |

其余 7 次的判定和分类，我同意。

## 七、评测外壳传真实退出码

**这一轮传了。** 对每次运行，我从 `native.rollout.jsonl` 取出所有工具返回里的 `"exit_code"`，再和 `cli-index.json` 的非零退出逐条对：23 个正式非零退出和试验里的 1 个，都能在原始会话里找到同值的工具返回（例如 targeted-theme #16、#29 对应原始会话 ordinal 126、199（从 0 数的行号，与实施方记法一致），exit_code 3；revised-files #12 对应 ordinal 100，exit_code 1）。每次运行里工具返回的非零个数，也都和 CLI 的非零个数相等，没有多出来，也没有被改成 0 或笼统的 1。【实测：`python3 -I W/exitdeliv.py EV/efficiency`，结果在 `W/exitdeliv.out`】

另外，每个非零 CLI 之后，下一条 CLI 都在该工具返回之后才启动，也就是说没有一批命令在非零之后继续往下跑（题面要求"任一条非零就停止该批后续"）。实际上模型几乎都是一次工具调用只跑一条 CLI。【实测】

---

## 八、发现清单

**F1（证据不足）取-1 的产品事实实测命中 1/4，交付页没有讲明。**
- 位置：交付页 `deliverables/r8-candidate.md:12`；运行 targeted-theme #16／#29、revised-theme #16／#29。
- 触发条件：Settings 页上的开关切换导致 Activity 重建，动作后的观察期里新窗口还读不到。
- 影响：对调用者没有影响，因为指引已经教会它补读。对维护者来说，新增的 `effect.observedControl` 跨端维护面，实际收益比交付页暗示的小。
- 建议：交付页如实写上"4 次里 1 次附上，3 次附带树不可用"。至于这条机制留不留，需要设备数据，现在不必决定。代价：改一句话。验证：无。
- 挡合入：**不挡**。

**F2（设计取舍，建议用户重定）地址栏 `fill --submit` 稳定报 UNKNOWN。**
- 位置：8 次网页运行的首个 `fill`（见第一节表）；第八轮决定第二节第 2 条（取-2）。
- 触发条件：Chrome 新标签页上 `fill` 搜索框加 `--submit`，焦点被移到 `url_bar`。
- 影响：每道网页题开头都有一个 exit 3。8 次里模型都按回执给的 `ime` 走通了，没有出错，代价是多一回合、多一次非零。但它会冲淡 UNKNOWN 的信号，也让批量命令的"非零即停"规则在网页题里每次都要触发一次。指引的 `SKILL.md:57`（"Use `open --url URL` to open a URL"）这 8 次一次都没被用上：题面都要求"在本题新标签页"打开，而指引没有说 `open --url` 会不会新开标签页。
- 选项：A. 维持现状（零代价，调用者已能走通）；B. 当新焦点框的值和请求的文本完全一致、且 submit 没有发送时，回执报一个专门的非 UNKNOWN 状态（例如 `fill: done; submit=not sent; next=ime eX`），退出码非 3，需要改 Kotlin 判定、主机端措辞和契约样本，并在设备上验；C. 只改指引：说明 `open --url` 在 Chrome 里是否新开标签页，引导调用者用它，需要先在设备上确认行为。
- 推荐：先做 C 里需要设备确认的那一步；B 等真机阶段再定。理由：现状对调用者没有害处，但这是本轮最常见的非零来源。
- 挡合入：**不挡**。

**F3（题面／环境）主题题里的 Clock 通知询问。** 见第四节。建议只改题面（选项 B）。**不挡**（只关系到评测，不关系到产品）。

**F4（证据不足，措辞）交付页"验证与 review 已收口"。** 见第六节。建议改成"实施方的验证与自查已完成"，并在汇总里补上 F1、F2 两个模式。**不挡**。

**F5（可选建议）没有警告的空网页树。** web-entry #7、longpage #7：`partial=false`，网页部分只有一个 `Web View` 节点。可以考虑在观察指引已有的"full 不代表网页全部暴露"那句旁边点一下这种形态，或者由主机端在首行给一句提示。代价小，需要设备核实这种形态是否稳定出现。**不挡**。

**F6（证据包小缺口）** 7 条 CLI 记录缺 `child.stdout` 文件（见第一节末）。补包即可，**不挡**。

## 九、核对过、没有问题的

- 20 次和 22 次的全部合计和逐次数字（第一节），包括固定四题小计、drain、各次的未缓存输入和推理输出。
- 10 次答复里的每一条业务事实都在输出或图里找得到出处（抽查方式：逐词检索保存的树和 stdout，关键图实看了 web-entry 的 000016）。
- 每个 UNKNOWN 之后，模型都先只读确认，再继续；没有重发，没有换输入方式（8 次地址栏、4 次主题切换、new-10 #13 除外，那次不在我的范围内）。
- 每次 stale／not sent 之后，模型都换了新引用或读了新观察，没有硬重试。
- fixed-v1 和 longpage 的会话关闭、任务归还回执（`destroyed=true`、`returned`、unreturned／foreign／unknown 都为空）和后续 status 一致。
- 修订版文章日期题的题面公平、答案唯一。
- 评测外壳传递了真实退出码，批量非零即停也做到了。
