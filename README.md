# dsh-douyin-watch

> **⚠️ 已封存（2026-12-04），本仓库归档为只读，不再更新。**
>
> **原因**：抖音开放平台在 2026-12-04 上线了官方命令行工具 `douyin-open-cli`（附带官方 Agent Skill）。作品发布、评论、搜索、作品与账号数据查询这些能力，交给官方通道更稳定——不依赖逆向接口，不会被网页改版打断。
>
> **后续**：新版本以官方 CLI 为基础重做，官方没有的能力（私信读写、互动通知、推荐流挑视频、视频转写与画面分析）再单独补上。本版仍可安装使用，但不再修复问题。
>
> 交接说明见文末「封存说明」。

[![npm 版本](https://img.shields.io/npm/v/dsh-douyin-watch?label=npm)](https://www.npmjs.com/package/dsh-douyin-watch)
[![License](https://img.shields.io/npm/l/dsh-douyin-watch)](LICENSE)
[![Node](https://img.shields.io/node/v/dsh-douyin-watch)](package.json)
[![最新发布](https://img.shields.io/github/v/release/miqian-nomad/dsh-douyin-watch)](https://github.com/miqian-nomad/dsh-douyin-watch/releases)

**让 DSH 里的大肥鱼真的活在抖音上：新私信会叫醒它，它能回私信、发评论、回楼中楼、把一条视频的文案和画面整理出来。**

不是「只盯着看」的监控器 —— 它能动手，而且动手前会自己核对有没有发出去。

---

## 更新记录

### v0.4.12

**加「认领主人」：两步锁定，连昵称都不用填。**

- **第一步（认领）**：先在抖音里点开和主人的聊天 → 设置页「私信哨兵 → 主人」点 **「认领当前会话」**。插件把这条会话的对端 `sec_uid` 和昵称记进 `owner.json`，并顺手把「要盯的会话昵称」填好。
- **第二步（验证）**：让主人随随便便发一条消息过来。哨兵读到这条消息、且会话 ID 对得上，就写上 `verified_at` —— **身份自此锁定**。

锁定之后只认这个 `sec_uid`：对方改昵称、别人起同名，都不影响。设置页会显示三种状态：未认领 / 已认领（等他发条消息）/ 已锁定「某某」。

没认领的老配置不受影响，仍走 v0.4.11 的「打开后验收 + 昵称兜底」逻辑。

> **后续修正（v0.4.14 起）**：改为**认领即生效** —— 点完「认领当前会话」当场写 `verified_at`，上面说的「第二步（验证）」已取消，设置页也不再区分「已认领待验证 / 已锁定」，只有「还没设置 / 已设为「某某」」两种。
> 另外（issue #2 修复后）：认领时页面拿不到 `sec_uid`，昵称一致就保留原来的 ID 不清零；对不上或从没认领过，就明确报「拿不到 ID」并且不写文件，不再写空串把身份抹掉。

### v0.4.11

**私信身份改成「认 ID + 打开后回头验收」，不再靠比名字。**

以前有三个漏洞，放在一起就是「同名就能冒充」：

1. 左栏按**昵称前缀**找会话 —— 两个同名，点错就是读错人
2. 点开之后**从不验收** —— 读到了右栏标题，但只用来判断"面板有没有内容"，没跟目标比对
3. 判主人靠 `设置页的 peer === 设置页的 owner` —— 纯昵称比对

现在：

- **打开后回头验收**：从右栏会话的 React 数据里取对端 `sec_uid`（拿不到就退一步比右栏标题）；跟目标对不上 → **这一轮直接不读**，日志里写明"打开的会话不是目标"，宁可不干活也不读错人
- **自动记住身份**：验收通过就把对端的 `sec_uid` 写进 `peer.json`，以后左栏**按 ID 精确匹配**，重名、改名都免疫
- **判主人改成「这条会话就是验收过的目标会话」**：私信是单聊，对方只可能是一个人，所以它发来的就是主人，不用再比 `owner` 昵称
- **界面上把「主人昵称」撤掉了**：现在只需要填一个「要盯的会话昵称」，少填一项
- 唤醒消息里的名字改用页面上的真实标题，没手填也不会显示成空「」

配置文件里 `owner` 字段保留（老配置不报错），但不再参与身份判断。

### v0.4.10

**修掉「私信昵称显示为空、主人填不了」**（issue #1）。根因是设置页那一行「主人」只渲染了一段只读文字，根本没有任何输入框；后端保存又只认白名单里的键，`peer`（要盯的会话昵称）和 `owner`（主人昵称）都不在白名单里。于是两个值永远是空：

- 唤醒消息里写成「来自 「」」——昵称取自 `peer`，空的
- 「是不是主人」的判断是 `peer === owner`，两边都空，永远按陌生人处理

现在设置页 → 私信哨兵里是两个真输入框：

- **要盯的会话昵称**：私信列表里那个会话显示的名字，填了才算「在盯」
- **主人昵称**：你自己的抖音昵称，跟上面一致时才认「主人」

输入框**失焦或回车才保存**（不是逐字保存）：`peer` 一改后端就要重启哨兵，逐字保存会一直空转。保存后立即重绑，不用重启 DSH。

### v0.4.9

**人设升级成「人设库」。** 以前只有一行短人设，跟着唤醒消息走——聊长了、被压缩、换分片就淡掉了。现在：
- 内置三套人设，也可以导入自己的（选一个 `.md` 文件就行），存在 `<home>/personas.json`
- 选中的那套**挂进被唤醒会话的系统提示词**，每一轮都在
- 设置页能改名、停用、删除；列表里点「全文」看正文，不弹窗
- **旧的一行短人设废弃**：升级后去「设置 → 人设」重新选一次，不选就是不挂人设

**画面硬字幕 OCR 改成可选，默认关。** 开了能逐句读画面上的字幕（字幕位置不固定也能认），拿到带时间轴的字幕原文；不开就只有语音转写 + 画面联系表。代价是纯 CPU 满核：2 分钟的视频约多花 5 分钟，**不需要显卡**，谁的机器都能跑。设置页位置：视频分析 → 硬字幕 OCR。

**唤醒更自然。** 收到视频分享卡片时先跟你聊天，不再上来就"分析再回"。

**行为边界没变**：不刷量、不群发、评论有每小时/每天上限、遇验证码停手交给你。

---

## 它到底能干什么

| 能做的事 | 说人话 |
|---|---|
| 盯私信 | 有人发私信，叫醒你指定的会话，把内容带进去 |
| 回私信 | 按人设回一句，短句优先（长句容易被抖音静默吞掉） |
| 发评论 / 回评 | 在任意视频下评论，或挂到某条评论下面回评（能分辨"回顶层"还是"回楼中楼"） |
| @ 人 | 评论里真 @ 某人（对方会收到通知） |
| 读楼中楼 | 读某条评论下的所有回复，拿到每条回复的 id，才能精确回某一条 |
| 读任意视频评论区 | 别人的视频也能读，带评论 id、昵称、时间、回复数 |
| 读互动通知 | 谁 @ 了你、谁评论了你、谁点赞、谁关注 |
| 分析视频 | 下载 → 语音转文字 → 抽帧拼一张联系表，一条视频看一次就够 |
| 分享卡片 | 把视频以分享卡片发给某个人 |
| 挑视频 | 从推荐流里挑几条候选（带热度、作者、链接） |
| **自己刷视频** | 可选：到点儿它自己刷推荐流，按你的规则挑出几条（热度/时长/互动都有），叫醒你或私信发给你 |
| **自己发评论** | 可选配合上面：挑到合适的视频，自己看一遍（文案 + 画面联系表）再评一句，≤15 字，频率有上限 |
| **写日报** | 可选：把这一轮刷到/评了什么写成一份 Markdown，落到你指定的目录 |
| 评论自动回 | 可选：自己作品下的评论自动回 / 别人视频下的楼中楼自动回（默认关） |

## 自己刷视频怎么开

1. 设置页 →「自动刷视频」→ 打开「开启自动刷视频」。
2. 选「什么时候刷」：
   - **开机就刷**（默认）= 跟着机器醒着走，开机后随机等 10～30 分钟开始，之后每条之间随机隔 5～20 分钟，不限钟点。
   - **按设定时间段** = 只在下面填的几段里刷（比如 18:30 → 09:00，可以加多段）。
     **一段都没填 = 今天不刷**（2026-11-18 起；以前"空 = 不限"，容易以为自己限了时段其实全天在跑）。想全天刷就切「开机就刷」。
3. 填「每天最多刷几条」（0 = 不跑）；「怎么摊开」选摊开刷（每条隔开）或一次刷完。
4. 想让它把结果发到私信：打开「结果私信发给我」。发什么形态由「结果怎么发」定：
   - **视频卡片**（默认）= 抖音自己的分享卡片，带封面、点开就能看
   - **文字链接** = 一行文字加网址
   卡片发不出去（或发完回读不到）会自动退回文字链接兜底，不会静默丢掉。
5. 想留下记录：打开「写日报文件」，再填日报目录（留空 = 当前工作区）。

跑起来之后，每一轮它自己做三件事：拉推荐流 → 硬筛（时长/热度/重复）→ 打分排序，然后把前 N 条（标题、作者、热度、链接）交给你或直接私信。
要不要顺手评论，取决于你怎么配置；评论不是默认行为。

## 它不做什么（硬边界）

- **不刷量**：评论有硬上限（每小时 / 每天），同一句 7 天内不重复发；超了直接拒发，不会自己绕过。
- **不群发**：一次一个对象。
- **不改你账号**：不换头像、不改资料、不点赞、不批量关注。
- **不硬闯风控**：遇到验证码/异常提示就停手，把现象报给你，由你人工过一次。

## 三分钟上手

1. **装**：DSH 设置 → 插件 → 添加，或 `npm i dsh-douyin-watch` 后在插件页装上。
2. **登一次抖音**：设置页 → 维护 →「切有头 + 触发验证」，在弹出的窗口里登录 / 过滑块；登录好后存一次登录态，之后无头也能用。
3. **开总开关**：设置页最上面的「启用插件」。默认只提醒、不自动回。
4. **接上会话**：「私信哨兵」里选一个钉死会话 —— 新私信才会叫醒那个会话。
5. 想让它自动回私信：打开「主人消息自动回复」，并在「人设」里选一套人设。

## 设置页怎么看

- **运行状态**：绿点=在跑；四格分别是「今天已回评论 / 最后一次看消息 / 最后一次收到私信 / 回复发到哪个对话」，下面一行还写着**家目录和日志的实际位置**（装歪了一眼能看见）。
- **私信哨兵**：盯谁、多久读一次、要不要自动回。
- **自动刷视频**：可选，按时间段自己挑视频。
- **人设**：人设库（内置三套 + 自己导入），选中哪套就挂进被唤醒的那条会话；换完下一条消息就生效。
- **公开评论**：评论区专用语气、禁止词、字数上限、每小时/每天上限。
- **评论区自动回**：总开关 + 两个细分（自己作品下 / 别人视频下）。
- **维护**：切有头过验证、清缓存（只删可重建的目录，登录态一个字节不动）。

## 出问题先看这几条

| 现象 | 多半是什么 | 怎么办 |
|---|---|---|
| 发私信显示成功、对方没收到 | 抖音 IM 侧静默风控 | 一条一句、别连发多段；等一会儿再试 |
| 评论发出去没反应 | 被当成机器人 | 降频；同一句会被去重闸拦住 |
| 弹「验证码中间页」 | 无头被反爬拦了 | 维护 →「切有头 + 触发验证」，人工过一次再切回 |
| 读楼中楼很慢（十几秒） | 没装签名直连 | 见下方「可选：签名直连」 |
| 工具突然消失 | 多半是宿主重挂了插件，跟切有头/无头无关（插件自己拉 Chrome，见「架构」） | 重启 DSH 最稳。（`reloadNote` 那套触发重挂的机制**待核实**，先别依赖它） |

## 可选：签名直连（更快，不装也能用）

抖音的楼中楼接口**不签名就不返回**。插件里那条快路要两样东西：

- 脚本：`_deps\scripts\douyin-signer\signed_get.py`（vendored `cv-cat/DouYin_Spider` 的 a_bogus，感谢原作者）
- 依赖：`pip install --target <_deps>\python curl_cffi cryptography`

装了就一两秒读回楼中楼；没装会**自动退回**「打开页面点开回复」的老路，功能不受影响、只是慢。

---

## 以下是给改代码的人看的

下面是踩坑记录和架构说明，装插件的人不用读。


## 🔴 先看这个（凭据与开关，2026-10-24 加固）

- **`douyin_cookie.txt` 是密码级凭据**：含 HttpOnly `sessionid`，拿到它 = 拿到这个抖音账号。
  位置：配置 `home` 指向的目录（宿主会把它注入成 `DOUYIN_HOME`）；没配时按 `DOUYIN_HOME` → `DSH_HOME/douyin-duty` → `~/.dsh/douyin-duty` 回落。`cookie-save.mjs` 保存后会
  **自动收紧权限**（Windows `icacls /inheritance:r`，只留当前用户/SYSTEM/Administrators；其它平台 `chmod 600`）。
  别把它 copy 进仓库、别贴进聊天、别放网盘。
- **配置接口有守卫**：`/api/douyin-watch/config` 拒绝跨站请求（挡 CSRF），并且**写操作只认本机回环**——
  局域网/隧道（`~/.dsh/mobile-access`）或手机上打开设置页可以读，但保存会 `403`，改设置要回本机改。
- **自动回复默认关**（`ownerAutoReply: false`）：默认只提醒、不替你说话。要自动回，去设置页显式打开。

---

## ⚠️ 给新会话的必读（动手改代码前，先把这段看完）

> 这个插件有很多**看起来像 bug、其实是抖音机制**的坑。过去已经因为「没搞清楚就乱改」返工了好几次。改任何流程前，先在真实页面上**点开对应面板、用浏览器 dump 一次**确认现状，再动手。

## 🔑 账号切换 / 二次验证（最常踩的坑，2026-10-24 血泪总结）

抖音账号一旦切换，或操作频繁，就会弹**二次验证**；无头模式下视频页还会弹「**验证码中间页**」反爬。**完整解法**：

1. 被拦（登出 / 验证码中间页）→ 设置页 → **维护 →「切有头 + 触发验证」**（等价于把家目录里 `browser-mode.json` 的 `mode` 改成 `headed`）
2. 在弹出的窗口里**手动登录 + 完成二次验证 + 发一次评论**
3. 过完再**切回去**（一般切回无头）→ 验证已清，@ 就能正常发了

⚠️ 两个副作用，务必知道：

- **切有头/无头只是重启「插件自己那个 Chrome」**，不动宿主，也不会让工具消失（插件不依赖 DSH 的 browser 服务，见「架构」）。代价是切换那 10~30 秒读不到私信。真要重挂插件，重启 DSH 最稳。
- **登录态备份/恢复**：`douyin_save_login`（把当前 cookie 存进 `douyin_cookie.txt`，含 HttpOnly）→ `douyin_relogin`（灌回）。换账号后先 save 一次，无头登出时 relogin 即可，不用手动再登。

1. **改 `index.js` 必须重启 DSH 才生效**。`cordis.patch.yml` 的配置是热重载（⚠️ 待核实：`patchReload` 这个键在模板里并不存在），但 **JS 代码不是**——热重载即使重新 import 了模块，工具也会撞 `already registered in this scope`，等于没生效。所以改代码 → 重启。

2. **评论区还是老 Draft.js，别误判。** 评论编辑器是 `.public-DraftEditor-content`（**点开评论框才渲染**，点开前查是 0 个）；mention chip 是 `douyin_mention_word`。看到 `editor-kit-container` / `messageEditorinputArea` / `messageMsgInputmentionContainer` 这些是**私信聊天框**的组件，不是评论区。**不要**据此去改评论选择器。

3. **诊断前注意浏览器有多个 tab。** 哨兵 watcher 会自己开 tab 读私信，活动 tab 常在 /chat 和视频页之间跳。`browser_*` 工具可能落在错误 tab 上，dump 出来的 DOM 不可信。先 `browser_tabs` 确认在哪个 tab。

4. **@（真 @）必须走原始 CDP。** `session.press(ref, '@')` 发的事件**不带 `text` 字段**，mention 弹层不弹。要用 `session.cdp('Input.dispatchKeyEvent', { type:'keyDown', key:'@', code:'Digit2', text:'@', windowsVirtualKeyCode:50, nativeVirtualKeyCode:50 })` + 对应的 keyUp，然后**等 ≥1200ms** 再回车选人。这条是实测出来的，别改回 press。

5. **回评（回复某条评论）走接口，不走 UI、不走 @。** 就是 `POST /aweme/v1/web/comment/publish/` 时 body 里带 `reply_id` + `reply_to_reply_id`（都等于对方评论的 cid）。插件里 `douyin_comment` 的 `reply_to` 参数就是干这个。@ 和回评是两条完全不同的路。

6. **工具 output 里永远不要返回 `undefined`。** 返回值会过「lossless JSON」校验，`undefined` 直接报 `value is not lossless JSON`。可选字段要么省略、要么给默认值（`''` / `0`）。

7. **render 签名是 `render(args, value)`，第二个参数才是工具返回值。** 写成 `render: (value) => ...` 会拿到输入参数、显示全错（比如 douyin_send 永远显示「发送失败」）。统一用 `render: (_args, value) => ...`。

8. **分享卡片和私信同走 IM 通道，会被风控静默丢弃。** 从发送方账号看「已发出」，对方账号可能收不到。这是抖音 PC 端风控，插件只能如实报「已执行分享动作、送达未验证」，无法保证送达。

---

## 它做什么（watcher）

```
每 N 秒（可配）：打开抖音私信页 → 读「<对端>」会话
    → 有新消息 → followup 到**钉死的那条会话**（没开着就 resume 恢复）
    → agent 用 douyin_send 回过去
```

**两种绑定模式**（2026-10-24 起）：

| 模式 | 怎么工作 | 什么时候用 |
|---|---|---|
| `sessionId`（推荐） | 先找活着的该会话 agent；没有就 `ctx.agents.resume({ resumeSessionId })` 恢复它，再 `followup` | 就想固定一条会话，DSH 重启/换目录/会话没打开都不影响 |
| `targetCwd`（老） | 靠 `agent/created` + 枚举，逮 cwd 匹配的 agent | 只在不填 sessionId 时兜底；**目录不存在就永远空转**（踩过） |

⚠️ `enabled` 现在**立即生效**（改完就停/起哨兵）；以前它只在挂载时读一次，设置里拨动是假开关。

**设置页顶部有「运行状态」卡片**（每 5 秒刷新，不用看日志）：绿点=运行中 / 灰点=已停止 / 红点=出错，并显示「最后读取（N 条）」「最后唤醒」和最近一条错误。数据来自 `/api/douyin-watch/config` 响应里的 `status`（`index.js` 的 `runtime` 打点）。

⚠️ `watched` / `runtime` / `stateOf` / `pinnedAgents` 这些 `const` **必须声明在 `enabled=false` 的提前 return 之前**——放后面会让它们停在 TDZ，接口直接 400、设置页永远「加载中…」（2026-10-24 踩过）。

🔴 **`home` / `cfgFile` 必须在 patch 里写死**：同一个 DSH 会同时加载 web / desktop 两个 profile 的实例。不写死就会出现「设置页改的文件 ≠ 哨兵读的文件」——症状是：改了没用、重启后配置像丢了。两侧共用一个文件后，再由 **`watcher.lock`**（30 秒心跳）保证只有一个实例在盯；没拿到锁的实例只保留设置接口，并且**持锁实例每轮读一次配置文件**，所以从哪个实例的设置页改都能生效。

### resume 的模型路由（2026-10-24 血泪坑）

`ctx.agents.resume({ resumeSessionId })` **不传 `agentOptions`** 时，DSH 用空 `{}` 建 agent →
`agent.options.provider/model` 都是 `undefined`。而预设人设是严格插值的模板
`You are a coding agent powered by the {{model}} model.`，所以那一轮连系统提示词组装都过不去：

```
prompt variable "{{model}}" has no value for this assembly (section "deployment:persona-prefix")
```

现象是：唤醒消息投递成功、turn 开始，但第 1 步就 `turn/end error`，**没有 `request/header`**（请求根本没发）。
（GUI 自己恢复会话时是 `api-session` 的 `installModelSelection` 在补这个变量；ACP/headless 则显式传
`agentOptions`，所以只有裸 `ctx.agents.resume` 会踩。）

插件在 resume 的 `setup` 里补了两处（`installRouteForResumedAgent`，见 `index.js`）：

| 补哪里 | 作用 |
|---|---|
| `system-prompt/assemble` | 填 `{{provider}}` / `{{model}}` 变量，人设能渲染 |
| `agent/request` | 空路由会报 `agent "…" has no provider/model`，这里补成会话自己的路由 |

路由解析顺序：**会话待生效的 `model/selection` → 最近一次已发出的请求路由 → `agent.options` → 部署默认模型**。
全都解析不到时**不投递唤醒**（只记一行日志），避免再炸一轮。日志里会写
`已恢复会话 … （… 模型路由=deepseek-account/deepseek-flash）`，可据此确认补上了。

另外 `ensurePinnedAgent` 现在会先等 ≤1.2s 看有没有 GUI 正在创建/恢复的活 agent，避免抢在它前面多 resume 一份。

### 裸 resume 不会挂 preset（2026-10-24 血泪坑 ㉑）

`ctx.agents.resume()` 只恢复「会话 + agent」，**preset 的组成（工具/提示词/技能）不在它里面**。
GUI 打开会话走的是 api-session 的 `composeAgent()`，它做两件事：

```js
const presets = ctx.get('agentPresets')
const id = (await presets.resolve(session.header.agentPreset)).id   // 会话头里记录的 preset
// 然后在 setup 里：
await presets.mount(agentCtx, id)
```

插件以前是裸 resume → 恢复出来的 agent 没有 preset 的插件树 → **会话里没有 pwsh / read / edit**，
表现是：唤醒消息投递成功、turn 开始，但模型没工具可用（只能干看着）。
现在 `installPresetForResumedAgent` 在同一个 `setup` 里补上这一步（preset id 取会话头的
`agentPreset`，解析失败退回部署默认）。日志会写：

```
已给恢复出的 agent 挂上 preset=standard（工具/提示词按该 preset 组成）
```

### 读私信为什么必须 `--force-chat`（2026-10-24 血泪坑 ㉒）

`tools/chat-read-once.mjs` 老规矩是「只在非抖音页面上才导航」，本意是不抢用户正在看的视频页。
但**首页 /「验证码中间页」也算 `douyin.com`** —— 于是页面卡在那儿时：

- 哨兵不导航 → 读 DOM 读到 0 条 → 返回 `messages: []`
- 看起来和「没有新消息」一模一样：设置页「运行中 · 最后读取 0 条」，永不标已读、永不唤醒

现在哨兵调用时带 `--force-chat`：只要当前不在 `/chat` 就主动导航过去（工具操作期间哨兵是
`pauseWatcher()` 暂停的，所以不会抢 @/分享用的视频页）。另外脚本在读到 0 条时会多看一眼页面状态，
把原因写进 `note`、进日志和设置页的错误行，例如：

```
读私信受阻：页面停在「验证码中间页」，需要人工在有头窗口里过验证码（维护 → 切有头）
```


- 用 `targetCwd` 钉死要叫醒的会话工作目录（多开会话时只有这一个被叫醒）。
- 调用任何抖音工具时，watcher 会 `pauseWatcher()` / `resumeWatcher()` 自动暂停/恢复，避免和工具抢浏览器页面。

---

## 14 个工具

| 工具 | 作用 | 关键点 |
|---|---|---|
| `douyin_read` | 读「<对端>」会话最近消息（带 sid + 已读 + 卡片 itemId） | 只读 |
| `douyin_send` | 发一条文字私信 + 回读校验 | `delivered` 来自真回读（「我发的」消息里多出这条）；`read` 恒 false（页面读不到已读）。短消息（≤10 字）通过率高 |
| `douyin_comment` | 发顶层评论，或**回评**（传 `reply_to`） | 接口直发，不 @ 人，不弹验证 |
| `douyin_comment_at` | 发评论并**真 @** 主人（`text_extra` 接口直发） | 需要 `user_id + sec_uid + type:0 + start/end` 四件套，缺一个服务端就把 @ 剥掉 |
| `douyin_comment_delete` | 删自己发的评论 | 服务端校验是否本人 |
| `douyin_notice_read` | 读互动通知（谁 @/评/赞/关注） | 只读，不标已读；type=31 是回评通知 |
| `douyin_share` | 把视频以「分享卡片」发给主人 | 页面内 hover 分享面板 → 点好友；送达受风控影响 |
| `douyin_pick` | 刷推荐流取候选视频 | 返回标题/热度/作者/时长/链接 |
| `douyin_comment_thread` | 读某条评论下的楼中楼（带每条回复的 id） | 先试签名直连，拿不到点开页面收响应，最后兜底读 DOM |
| `douyin_video_comments` | 读任意视频（含别人的）评论区，可选连楼中楼 | 顶层评论 + 可选楼中楼；楼中楼委托给 `comment-thread.mjs` |
| `douyin_work_comments` | 读自己作品下的评论（带 cid 和"是否已回"） | 只读，给「批量回」用 |
| `douyin_save_login` | 把当前登录态存进 `douyin_cookie.txt`（含 HttpOnly） | 换账号后先存一次 |
| `douyin_relogin` | 把 `douyin_cookie.txt` 灌回浏览器 | 无头掉登录时用，不用手动再登 |
| `douyin_analyze` | 视频 → 文案 + 画面联系表 | 详情接口取直链 → **中文转写引擎（Paraformer，纯 CPU，自带标点）** + 抽帧；**收到分享卡片时自动跑**；没人声时返回 `no_speech:true` 并照常给联系表；也支持 `--video <本地文件>`。缺依赖时首次使用自动安装，不需要显卡 |

`douyin_analyze` 两个要知道的细节：

- **第一次分析要联网下载转写引擎**（funasr-onnx + 模型，约 500 MB），可能要几分钟，装好之后不再下载。
- **没有独立音轨的视频会多等最多 10 秒**（图片轮播、纯 BGM 短片这类）：抖音的音频流通常比视频流晚十几秒到，
  所以要等音频。这 10 秒是在等音轨，不是卡住。只有视频、拿不到音轨时，会从画面里抽音（需要 ffmpeg）。

### 公开评论的三道闸（`lib/outbound-guard.mjs`）

`douyin_comment` / `douyin_comment_at` 发出去之前，全部**在本地**过一遍，拦下来就不发、并把原因原样返回：

| 闸 | 默认 | 说明 |
|---|---|---|
| 字数 | ≤ 60 字 | 公开评论越短越安全（设置页可改） |
| 禁止词 | `亲,客服腔,欢迎关注,家人们,已读,感谢您的支持` | AI 最容易顺嘴说的客服腔 |
| 站外引导 | 网址 / 裸域名 / 手机号 / 微信 / QQ / 邮箱 / 二维码 | 公开评论区最容易被判营销 |
| 去重 | 同一句 7 天内不许重发 | 台账 `comment-ledger.jsonl`，key = 视频 + 对端 + 归一化文本 |
| 频次 | 6 条/小时、30 条/天 | 防批量刷评；**只有真拿到 cid 才记账**，失败不占额度 |

### 评论区自动回（可选，默认关）

打开后挂在私信轮询里一起跑（不新增定时器，避免两个循环抢同一个插件浏览器；端口见家目录里的 `runtime.json`）：

```
每 commentScanMinutes（默认 10）分钟
  ├─ 自己作品下的评论：**读评论列表**（tools/work-comments.mjs）
  │    /aweme/v1/web/comment/list/ 拿 cid/昵称/正文/时间
  │    /aweme/v1/web/comment/list/reply/ 逐条探"我回过没有"（作者 uid 比对）
  │    —— 以服务端为准，不靠通知、也不靠 reply_comment（它经常是 undefined）
  ├─ 作品发布超过 commentWorkMaxAgeDays（默认 7）天的整条跳过（0 = 不限）
  └─ 通知：只补「别人回复了我的评论」（type 31）+ @你（45）
       顺带把 type 35/46 的作品 id 记进 my-works.json
  → pickReplyTargets()：丢掉无 cid、自己发的、已回过、超时限（默认 48h）的
  → 还有剩 → followup 叫醒 agent，把 cid + 链接 + 公开评论语气一起给它
  → agent 逐条 douyin_comment({ reply_to }) 回评（过上面三道闸）
```

「作品发布多久就不回」和「评论多久以内才回」是两个不同门槛：
前者按**作品发布时间**算（老视频下面冒出来的新评论也不回），后者按**评论时间**算。

同一批 40 分钟内不重复催；`commentMaxPerRound`（默认 3）限制一次丢几条。

**不回的几种情况**（都写在 `pickReplyTargets` 里，不是靠 agent 记）：

| 情况 | 判定 |
|---|---|
| 只有 @、没有内容 | `"@某人"`、`[表情]@某人` → 回“在呢”就像客服机器人 |
| 机器人 / 平台客服号 | `commentSkipNicks`（默认 `豆包,抖音求真`）按昵称命中 |
| 发了但服务端查不到 | 台账里有、子评论里却没有 → 线程不可见，**不再重试**（豆包那种“假成功”） |
| 自己发的 / 已回过 / 超时 / 作品太旧 | 见上 |

也可以随时手动批量看：工具 `douyin_work_comments`（只读，返回每条评论的 cid 和"是否已回"）。

---

## 关键机制速查

### @（真 @）—— douyin_comment_at

```
点开 #comment-input-container → 点 .public-DraftEditor-content（聚焦）
→ CDP Input.dispatchKeyEvent 打 @（带 text:'@'）
→ 等 1200ms
→ CDP Enter 选第一个候选
→ 检查 .public-DraftEditor-content 的 innerHTML 里有 douyin_mention_word
→ 补正文 → 点红色箭头（FE2C55）发布
```

### 回评 —— douyin_comment 传 reply_to

```
先 douyin_notice_read() 拿对方回评的 cid（type=31 条目）
→ douyin_comment(text=…, reply_to=<cid>, url=/video/<aweme_id>)
→ 内部 POST comment/publish，body 带 reply_id + reply_to_reply_id = <cid>
→ 挂到对方评论下面，不另开新楼
```

### 通知结构（douyin_notice_read 解析）

type=31（回评/评论通知）的结构是：

```
notice_list_v2[].comment.comment = {
  cid:     对方评论的 id（回评 reply_to 用它）
  text:    评论内容
  aweme_id:所在视频
  user:    { nickname, uid }
}
```

解析时循环里 `blk = it[keys[m]]`，当 `keys[m]==='comment'` 时 `blk = it.comment`，所以取 `cc = blk.comment` 就是上面那个对象。**别写成 `blk.comment.comment`**（多取一层，结果是 undefined）。

---

## 本机私有配置（不进仓库）

个人标识和运行态都放在**插件家目录**里，**仓库里一个都不留**（见 `.gitignore`）。家目录怎么定：配置 `home`（宿主注入成 `DOUYIN_HOME`）→ `DOUYIN_HOME` → `DSH_HOME/douyin-duty` → `~/.dsh/douyin-duty`；模板里 `home` **留空就是走这条默认链**：

| 文件 | 内容 | 为什么要隔离 |
|---|---|---|
| `peer.json` | `{ "nick": "示例好友", "sec_uid": "MS4wLjABAAAA…" }` | `sec_uid` 是账号唯一标识，公开出去等于把账号挂出来。`chat-read-once.mjs` 按 `--to/--to-id` → 环境变量 → `peer.json` 的优先级取值 |
| `douyin_cookie.txt` | 含 HttpOnly `sessionid` 的完整 cookie | 密码级凭据，泄露即账号被接管 |
| `watch-config.json` | 设置页写的那份 | 个人偏好（会话 id、间隔、自动回复开关） |
| `watch-known.json` / `watcher.lock` / `runtime.json` | 去重状态 / 单实例锁 / CDP 端口 | 纯运行态 |

## 配置（profile 的 cordis.patch.yml → `- id: douyin-watch`）

| 键 | 默认 | 说明 |
|---|---|---|
| `enabled` | **false** | 总开关（默认关，装完要在设置页打开） |
| `chatUrl` | `https://www.douyin.com/chat` | 私信页 |
| `peer` | 空 | 要盯的会话昵称（也可放在 `$HOME/peer.json`） |
| `intervalSeconds` | 30 | 轮询间隔 |
| `maxWakeText` | 3 | 一次唤醒最多带几条正文 |
| `owner` | 空 | 主人昵称（私信/分享的收件人） |
| `onlyNewest` | true | 只盯最新创建的会话 |
| `sessionId` | 空 | **钉死会话**（推荐）：只往这条会话投递；它没开着会自动 `ctx.agents.resume()` 恢复。留空才按 `targetCwd` 找 |
| `targetCwd` | 空 | 只叫醒这个工作目录的会话（`sessionId` 为空时才生效） |
| `ownerAutoReply` | **false** | 主人消息是否自动回；false=只提醒。默认关：自动替你说话必须显式打开 |
| `commentUrl` | 默认视频 | `douyin_comment`/`comment_at` 不传 url 时用 |
| `strangerPolicy` | `notify` | 非主人消息策略 |
| `commentPerHour` | 6 | 公开评论每小时上限 |
| `commentPerDay` | 30 | 公开评论每天上限 |
| `probeHours` | 6 | 评论接口体检间隔（小时，0 = 关） |

改配置**热重载生效，不用重启**。改代码才要重启。

> ⚠️ **待核实**：这里原来写的是 `patchReload: live`，但插件模板里并没有这个键，宿主默认行为还没查清——先别当成保证。

---

## 环境要求（对外分发必看，2026-10-24）

| 依赖 | 必须？ | 说明 |
|---|---|---|
| Node.js（DSH 自带） | ✅ | 所有工具都是 `.mjs`，用 `cfg.nodeBin`（默认 `process.execPath`）执行 |
| Chrome / Edge / Chromium | ✅ | 插件自己拉一个 Chrome（默认无头、可切有头；端口自动选，记在家目录的 `runtime.json`）；`lib/chrome.mjs` 自动找，找不到可用 `DOUYIN_BROWSER` 指定 |
| 抖音登录态 | ✅ | 在插件那个浏览器里登一次（维护 → 切有头），`douyin_save_login` 存 cookie，之后 `douyin_relogin` 恢复 |
| **Python + curl_cffi** | ⚠️ **仅「签名直连」需要（可选）** | 取候选 / 读通知仍是页面内同源请求（`feed-pick.mjs` / `notice-read.mjs`），不依赖 Python。**但读楼中楼（`/comment/list/reply/`）不签名就不返回**，所以 2026-10-28 起加了一条可选快路：`_deps\scripts\douyin-signer\signed_get.py`（vendored `cv-cat/DouYin_Spider` 的 a_bogus）自己算签名直连，需要 `curl_cffi` + `cryptography`。不装也能用：`tools/comment-thread.mjs` 会自动退回「打开页面点开回复」的老路，只是慢十几秒。 |

**平台**（2026-11-18 写实，别当成承诺）：**Windows 优先验证过**。macOS / Linux 没做实机验证 —— 代码里找浏览器、列进程、收紧 cookie 权限都按平台分了支（非 Windows 走 `chmod 600`），主链路（读私信、发私信、评论、刷候选）不依赖 Windows 专有调用；但可选的那两条路（签名直连、本地视频分析）在别的系统上要自己备好 Python 与 ffmpeg，出问题只能按源码排查，不保证开箱可用。

## 已知限制 / 风控

- **私信 / 分享卡片会被风控静默丢**：发出方看着成功、接收方收不到（8101 / IM 静默丢弃）。无绕过手段，只能低频 + 短文本（实测 ≤10 字通过率高）。
- **换账号 / 操作频繁会弹「二次验证」**：无头下视频页还会弹「验证码中间页」（滑块）。解法见上方「🔑 账号切换 / 二次验证」。已给插件自己的 Chrome 加了反检测（`--disable-blink-features=AutomationControlled` + stealth 脚本），滑块基本不弹，但风控强时仍可能弹。
- **@ 在无头下偶尔要重试**：编辑器焦点会飘，`comment-mention-ui.mjs` 已带重试循环，但做不到 100% 一把过。失败时重跑一次即可。
- **删评论要靠「回评拿 cid」绕路**：评论列表接口按热门返回，自己的新评论（0 赞）沉底分页拿不到 cid。让主人回一条，从通知的 `parent_id` 拿自己的 cid 再删。
- 只盯 `peer` 一个会话；多会话列表还没做。
- 语音/图片等非文字消息只显示占位符。
- **无头 UA 会被抖音静默拒**：`HeadlessChrome/151` 打 `/tab/feed`、`/notice` 得到的是 **200 + 空 body**。走页面内请求前必须先用 `Network.setUserAgentOverride` 去掉 `Headless` 标记（`feed-pick.mjs` / `notice-read.mjs` 已内置；版本号用浏览器真实的，别硬写）。
- **页面内请求必须 `pauseWatcher()`**：哨兵会把页面导航回 `/chat`，一旦导航，页面里的 `fetch` 永远不 resolve —— 表现是"卡住不动"，既不报错也不超时。

## 架构（2026-10-24 定稿）

**单浏览器**：所有工具都走**同一个插件自己的 Chrome**（`chrome.mjs` 通过 CDP 拉起；默认无头、可在设置页切有头；端口自动选，记在家目录的 `runtime.json` 里），**不依赖 DSH 的 browser 服务**。所以切 DSH 浏览器有头/无头不会再「移除工具」。

- 读私信（哨兵）→ `chat-read-once.mjs`
- @ → `comment-mention-ui.mjs`（CDP 真 @）
- 评论/回评 → `comment-api.mjs`；删评 → `comment-delete.mjs`；通知 → `notice-read.mjs`
- 发私信 → `im-send.mjs`；分享卡片 → `card-share.mjs`；刷候选 → `feed-pick.mjs`
- 登录备份/恢复 → `cookie-save.mjs` / `cookie-load.mjs`；关闭时停靠页面 → `park.mjs`

## 文件

- `index.js` —— 插件本体（watcher + 14 个工具）
- `cordis.patch.yml` —— 挂载声明（bundle patch）
- `locale/*.json`、`icon.svg` —— 插件列表里的中文名/描述/图标
- `tools/*.mjs` —— 动作脚本（纯 Node；媒体链路靠 `media-urls.mjs` 截直链 + ffmpeg + **Paraformer** 纯 CPU 转写，转写脚本是 `tools/py/douyin_downloader.py`）
- `tools/comment-thread.mjs` —— 楼中楼：**先试签名直连**（`_deps\scripts\douyin-signer\signed_get.py`），拿不到再点开页面收响应，最后兜底读 DOM
- `tools/video-thread.mjs` —— 读任意视频（含别人的）评论区：顶层评论 + 可选楼中楼（楼中楼委托给上一个脚本）
- `tools/*.py`（`forward-pick.py` / `notice-read.py` 这些老脚本）—— **已弃用**，仅历史参考；⚠️ 但 **`tools/py/douyin_downloader.py` 仍在用**，是视频分析（转写/抽帧）的核心，别当垃圾删

## 维护：清浏览器缓存（2026-10-24 加）

设置页「维护 → 清理浏览器缓存」= POST /api/douyin-watch/cleanup → `tools/clean-cache.mjs`。

- **只删白名单目录**（共 14 个）：Default/Cache、Default/Code Cache、Default/GPUCache、Default/DawnWebGPUCache、Default/DawnGraphiteCache、Default/GrShaderCache、Default/ShaderCache、Default/Service Worker、GrShaderCache、ShaderCache、component_crx_cache、Safe Browsing、CertificateRevocation、WasmTtsEngine（删了 Chrome 会重建）
- **绝不碰**：Default/Network/Cookies、Preferences、Local State、Default/Local Storage、Default/IndexedDB —— 脚本清完会**再自检一遍**这些文件是否还在，丢了直接报错
- 先 Browser.close 再删（不然 EPERM），并等 CDP 端口真的死掉；删不掉的目录会二次重试
- 顺带清 $HOME/inbox 里 7 天前的聊天图片（表情/封面）
- 实测：profile 608.7 MB → 40.4 MB；清完浏览器自动重启，30 秒内恢复读取

## 人设库（2026-10-28 改，替代旧的「短人设 + 完整人设」）

一套人设 = 一段正文 + 一个名字，存在插件家目录的 `personas.json`（家目录规则见「本机私有配置」），跟着插件走。

| 来源 | 能不能改 | 说明 |
|---|---|---|
| 内置三套（大肥鱼 / 阿茶 / 听澜） | 只读 | 不能删、不能改名；想改就导入一份副本 |
| 自己导入 | 随便改 | 改名、停用、删除都在设置页点 |

**怎么生效**：选中的那套会挂进「被唤醒的那条会话」的系统提示词（section `douyin:persona`），每轮都在；
换人设后下一条消息立刻用新的，不用重启、不用注入。**只影响那一条会话**，别的 Bot 和主会话看不到。

为什么不再用「注入一次」：那样要人手动点，而且注入的内容会永远留在会话历史里越滚越长。

设置页能做：选当前、看全文（按需拉，列表只显示字数）、导入（打字或选 `.md` 直接读）、改名、停用、删除。

接口：`GET /api/douyin-watch/personas` 拿列表（`?id=` 拿单条正文）；
`POST /api/douyin-watch/personas`，body `{ action, ... }`，action 取 `set-current | import | rename | remove | set-enabled`。

- **清缓存会短暂断读**：`clean-cache.mjs` 先关浏览器再删（否则 EPERM），重启后有概率撞「验证码中间页」，那 30–60 秒读不到私信，期间的消息会推迟到下一轮唤醒。看着像装死，其实没丢；碰上就切有头过验证。

---

## 被抖音拦住之后：停手，等主人（2026-11-13）

以前遇到验证码只写一行日志、跳过这一轮，下一轮十分钟后照旧去撞——验证码不会自己消失，撞十次还是十次。现在改成**闸门**：

| 页面真实状态 | 插件怎么做 | 主人怎么知道 |
|---|---|---|
| 看得见的滑块 / 验证码中间页 / 二次验证 | **停手**，不再自动发起任何会触发拦截的动作 | 设置页顶部红色横幅 + 私信提醒；处理完点「我已处理，继续」 |
| 登录态失效（有登录入口且一条聊天都没有） | **停手**，等重新登录 | 同上 |
| 429 / 请求频繁 | 冷却 10 分钟，到点自动继续 | 面板黄色提示 |
| 页面没加载出来（拿不准） | 报「不确定」+ 看到的证据，短冷却 2 分钟后重试 | 面板黄色提示，**不会冒充验证码** |

- 挡住期间只做一件小事：每 3 分钟用 `tools/page-state.mjs` 只读探一次页面，恢复正常就自动解除。主人手动点按钮也会先探一次，页面还不正常就明确提示。
- 判据只看**页面真实停在哪**：滑块要「尺寸够大且真的在视口里」才算；页面正文里出现「验证码」三个字不算（聊天/评论里聊到这三个字很常见）。这条是为了不再犯 2026-10-25 那次误报——把主人骗去重新登录。

## 签名自检：一次打三次，分清哪一层坏了

`node tools/comment-probe.mjs`（或设置页「检查一下」里的「评论区接口能拿到评论」）会在同一时刻用三种签名打 `comment/list`：正常签名 / 随便编一个 / 不签名，然后交叉判断：

| 结论 | 判据 |
|---|---|
| 正常 | 正常签名拿到评论 |
| 签名过期 | 正常签名空、**假签名反而拿到数据** |
| 参数不对 | `status_code` 非 0，或 `status_msg` 有内容 |
| 被风控 | 429，或响应里是验证码页 |
| cookie 缺失 | 本地：没有 cookie 文件，或缺 `ttwid` |
| 说不清 | 三次全是 200 + 空 body —— 如实报「不确定」，不猜 |

**2026-11-13 实测（本机这套环境，别照抄别人的结论）：**

> ⚠️ **待核实**：下面几条是那一次的实测记录，之后接口可能变过，我没复测；要当下结论请先跑 `node tools/comment-probe.mjs`。

- 这个接口的门槛是「query 里有个 `a_bogus`」+ cookie 里有 `ttwid`；**a_bogus 的对错当前不被校验**（随便编一个也能拿到数据），**也不需要登录**（只留 `ttwid` 就能读）。
- 完全不签名 / 完全没有 cookie → `200` + **空 body**（不是 403、不是 429）。
- 缺 `aweme_id` → `status_code: 5`；缺 `count` → `status_code: 0` 但 `comments: null`（静默空）；不存在的作品 id → 也是 `comments: null`（和"这作品没评论"长得一样）。
- 参考项目那套 25 个指纹参数，在这条接口上**全部可省**：只留 `aweme_id` + `count` 也能拿到数据。保留它们只是"像真浏览器"，不是硬要求。
- cookie 里**没有 `msToken`**（110 个键里没有），请求照常；所以这套里 msToken 不是必带项，谈不上过期。

## 本机记录：这个账号「自己是谁」（`self.json`）

用来判断「一条评论是不是我发的」，避免自己回自己。

- **存的是什么**：这个抖音账号自己的 `uid` + 昵称 + 学到的时间。**不是主人的身份** —— 主人（能命令我的人）在 `owner.json`，两个文件、两个用途，不合并、不互相兜底。
- **存在哪**：插件家目录（配置 `home`；没配就按默认链落到 `~/.dsh/douyin-duty`）下的 `self.json`。
- **不存什么**：cookie、session、任何凭据，都不存。
- **规则**：一个账号一条，同 uid 覆盖更新、不追加；uid 或昵称对不上 → 旧记录作废重学，绝不沿用；历史最多留 3 条，超了删最旧的。
- **怎么清**：设置页「私信监听 → 这个账号自己是谁」右边 **「清除本机记录」**，点了就删掉 `self.json`（不碰 `owner.json`），下次扫到评论会重新学；也可以直接删文件。
- **拿不到时怎么办**：详情接口拿不到 uid 和昵称、本机也没有记录 → 判「分不清」，跳过不自动回，并在日志/状态里说明。**不会拿主人的身份去顶**。

## 定时体检（评论区接口）

- 默认 **6 小时**一次，设置项 `probeHours`（小时）：`0` = 关掉，范围 1–72。
- 一次体检跑一次 `tools/comment-probe.mjs`，它内部打 **3 个请求**（正常签名 / 假签名 / 不签名）做对照——这是它的判定方式，不是"连打"。
- **只在状态变化时说话**（正常→异常、异常→正常），同一类异常不反复吵。
- 体检失败只提示，**不拦主流程**：要不要停手由闸门决定，体检只负责"说清是哪一层坏了"。

## 更新日志

### 0.4.24（2026-11-12）
- **自己作品的作者识别不再借用主人昵称**：`selfNick` 只认「这个抖音账号自己」（详情接口或本机 `self.json`），
  以前会退化成 `cfg.owner`，等于把「能命令我的人」当成「我自己」——新用户两个都空时昵称过滤整个失效，
  会出现「Bot 在自己视频下面回自己」。
- **缺 uid 不再误判成「不是我」**：评论的 `user` 里没有 uid 时，`mine` 现在给 `null`（分不清）而不是 `false`，
  不再把账号自己的评论排进待回队列。
- **详情只给昵称也算作者身份**：以前 `res.author` 只在有 uid 时才赋值，只给昵称的响应会让身份学习白跑一趟。
- **冷却到点真摘闸门**：以前 `rate` 冷却到点活照干，但状态对象一直挂着，设置页和 doctor 永远显示「已暂停」。
- **扫描遇到 429 进冷却**：读评论的 `jget` 以前把 HTTP 状态丢了，429 看起来跟普通读失败一样，下一次照样撞。
- **探针只认抖音页**：`connectPage` 找不到抖音页会退到任意页面，探针可能拿别的页判「恢复正常」并误解除验证码/登录闸门。
- **签名器没装如实报**：新增 `probe_not_installed` —— 「没装」不再冒充「接口坏了」，并说明怎么配。
- **体检不挡私信**：签名自检改后台跑（带防重入），签名器慢或没装时不再拖慢私信轮询。
- **认领日志文案**：不再写「等他发消息验证」（0.4.14 起就是认领即生效）。
- `.gitignore` 补 `self.json`（里面有本机账号 uid 与昵称，公开仓库不该带出去）。

### 0.4.22（2026-11-07）
- **修「主人自己发的私信被当成陌生人」**：老配置遇到半截 `owner.json`（只有昵称、没有 sec_uid）时，
  身份判定不再只赌 sec_uid —— 页面明确说「这条会话已验证」却给不出 sec，也认主人。
- **读私信脚本补 sec 兜底**：页面 React 数据取不到对端 sec_uid、但右栏标题跟目标一致时，
  用本机 `peer.json` 里的 sec_uid 回填；不再硬编码任何账号昵称。
- **包内挂载模板改成占位**：`cordis.patch.yml` 里的 `peer` / `owner` / `home` / `cfgFile` 改成
  `[PLACEHOLDER_…]` / 留空，公开包不再带任何个人昵称与本机路径。**`peer` / `owner` 认领后会自动填；`home` / `cfgFile` / `logFile` 留空 = 用默认目录**（2026-11-28 起模板里连占位符都不留了）。

### 0.4.9（2026-10-28）
- **人设改成「人设库」**：内置三套（大肥鱼 / 阿茶 / 听澜）+ 自己导入的，选中哪套就挂进被唤醒的那条会话，
  按会话生效、换完下一条消息就生效。旧的「一行短人设 / 完整人设 + 注入到当前会话」整套删掉，
  `personaShort`、`personaFull` 两个字段和 `POST /persona/inject` 接口一起移除。
- **设置页人设卡片补齐**：列表（名字 / 来源 / 字数 + 设为当前 / 全文 / 改名 / 停用 / 删除）、
  导入区（打字或选 `.md` 直接读）、全文行内展开。内置三套只读，不能删也不能改名。
- 停用或删掉「正被选中」的那套时，配置里的选中 id 一起清空，避免界面写着"当前"、实际没挂人设。

### 0.4.5（2026-10-28）
- **签名直连读数据**：新增可选快路 `_deps\scripts\douyin-signer\signed_get.py`（vendored `cv-cat/DouYin_Spider` 的 a_bogus）。
  覆盖评论列表、楼中楼、搜索、通知；**视频详情/作品列表仍被 Argus 拦**（要 uifid + x-secsdk 第二层签名），继续走页面。
  没装/没依赖时全部自动退回原路，功能不受影响。
- **新工具 `douyin_video_comments`**：读任意视频（含别人的）评论区，可选连楼中楼；楼中楼由 `tools/comment-thread.mjs` 负责，
  三条路依次降级：签名直连 → 点开页面收响应 → 从已渲染节点挖 cid。
- **评论发送更保守**：发布接口回 200 但没给 cid 时，不再判失败 —— 先用签名直连把列表读回来按「文字 + 15 分钟内」核对，
  找到就补回 cid；核不到也先记账锁句，7 天内同一句发不出去（防重复评论事故）。
- **媒体链路修好**：`media-urls.mjs` 补上音轨（`music.play_url`）、码率选择优先 H.264。
  以前抽不到帧/没有声音，就是因为直链只有画面、音轨在另一条地址。
- **评论区自动回拆两类**：`commentAutoReplyWork`（自己作品下，默认开）/ `commentAutoReplyOthers`（别人视频下，默认关）。
- **设置页**：吸顶快捷跳转（按卡片固定锚点）、状态卡改四格（今日额度 / 最后读取 / 签名直连 / 最后唤醒）、
  「已记住作品：N 个」、结尾「去 GitHub 点个星」。

---

## 封存说明（2026-12-04）

- **封存版本**：`0.6.3`，最后一个 tag `v0.6.3-final`
- **仓库状态**：GitHub 已归档为只读；npm 上的历史版本仍可安装
- **为什么停**：抖音开放平台官方上线 `douyin-open-cli`，作品发布、评论、搜索、作品与账号数据查询这些能力交给官方通道——不依赖逆向接口，网页改版不会打断
- **官方没有、必须自己做的**：私信读写（官方三个分身场景明确不通过 CLI 发私信）、互动通知、推荐流挑视频、视频转写与画面分析
- **新版**：以官方 CLI 为基础重做，上述四项能力移植过去
- **还能用吗**：`npm i dsh-douyin-watch` 仍可安装，配置与登录态不变，但不再修复问题
