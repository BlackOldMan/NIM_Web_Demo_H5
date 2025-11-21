# H5 Demo 公共 API / 组件 / 函数手册

> 适用于 `src` 目录下的 Vue 2 + Vuex + VUX H5 Demo 及其配套的 Node 静态资源服务。本文覆盖所有对外可复用的 API、工具函数、插件、Vue 组件以及服务端接口，并附带使用示例，帮助二次开发者快速查阅。

---

## 1. 架构与入口

| 模块 | 说明 |
| --- | --- |
| `src/main.js` | Vue 入口，注册 `VueTouch` 手势插件，挂载全局 `store` 与 `router`。 |
| `src/App.vue` | 全局壳组件：包含导航栏、`<router-view>`、全屏图片与 Loading 蒙层。内置路由切换动效、刷新后自动重连逻辑。 |
| `src/router/index.js` | 声明式注册 20+ 个路由页面（聊天、系统消息、群管理、聊天室等）。 |
| `src/store` | Vuex 状态中心，拆分 `state` / `mutations` / `actions` 与多个语义化 action 子模块。 |
| `server.js` | Express + HTTP(S) 静态资源与 EJS 渲染服务器。 |

---

## 2. Node 服务端 API（`server.js`）

| Method & Path | 功能 | 备注 |
| --- | --- | --- |
| `GET /webdemo/h5/login.html` | 渲染登录页 | 使用 `login.html` + EJS。 |
| `GET /webdemo/h5/regist.html` | 渲染注册页 | 同上。 |
| `GET /webdemo/h5/index.html` | 渲染 SPA 入口 | 最终重定向入口 `/` → 该地址。 |
| `POST /webdemo/h5/getlogger` | 收集前端 SDK 日志 | 原样写入 `sdklog.log`。 |
| `GET /webdemo/h5/dist/*` | 静态 JS/CSS | 默认打包产物目录 `dist`。 |
| `GET /webdemo/h5/res/*` | 静态图片/资源 | 图片备份。 |

> **部署提示**：HTTPS 2000、HTTP 2001 双端口监听。生产部署需替换 `ssh/cert.pem`、`ssh/key.pem`。

---

## 3. 配置中心（`src/configs/index.js`）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `sdk` | `NIM_Web_SDK_v6.1.0` | Web IM SDK 版本，可切换 `v5.8.0`。 |
| `loginUrl` / `registUrl` / `homeUrl` | `/webdemo/h5/...` | 登录、注册、SPA 首页 URL。 |
| `resourceUrl` | 网易 NOS CDN | 所有静态图片基准地址。 |
| `logo` / `defaultUserIcon` / `defaultGroupIcon` 等 | CDN 地址 | 全局 UI 资源。 |
| `localMsglimit` | 36 | 每个会话在前端保存的最大消息数。 |
| `useDb` | `false` | 是否使用 SDK 本地 IndexedDB。 |
| `appkey` / `postUrl` | `online` 环境 | 默认线上配置，可切换 `test`。 |

**使用方式**

```js
import config from '@/configs'
axios.get(`${config.postUrl}/api/chatroom/homeList`, { headers: { appkey: config.appkey } })
```

---

## 4. 前端路由 & 页面组件

| 路径 | 组件 | 核心交互 / 依赖 |
| --- | --- | --- |
| `/session` | `Session.vue` | 列出最近会话，支持左滑删除、跳转聊天/系统消息。依赖 `state.sessionlist`、`deleteSession`。 |
| `/sysmsgs` | `SysMsgs.vue` | 系统与自定义通知列表，支持标记已读、清空、群邀请处理。调用 `markSysMsgRead`、`delegateTeamFunction`。 |
| `/chat/:sessionId` | `Chat.vue` | 单聊/群聊界面，组合 `ChatList` + `ChatEditor`，自动 `setCurrSession`、`sendMsg`、`sendRobotMsg`，检测禁言/退群状态。 |
| `/chathistory/:sessionId` | `ChatHistory.vue` | 历史消息独立页，支持下拉加载 (`getHistoryMsgs`)。 |
| `/room` | `Room.vue` | 聊天室列表，从 Demo 服务器获取房间并缓存 `chatroomInfos`。 |
| `/roomChat/:chatroomId` | `RoomChat.vue` | 聊天室三分页：互动、主播、在线成员，依赖 `initChatroomSDK`、`sendChatroomMsg`、`getChatroomMembers`。 |
| `/contacts` | `Contacts.vue` | 好友/群/机器人/黑名单入口，数据来自 `friendslist`、`teamlist`、`robotslist`。 |
| `/namecard/:userId` | `NameCard.vue` | 好友或机器人名片，可加/删/黑名单、进入聊天/历史。 |
| `/namecardremark/:userId` | `NameCardRemark.vue` | 设置好友备注，调用 `updateFriend`。 |
| `/searchuser/:searchType` | `SearchUser.vue` | 搜索用户/群，调用 `searchUsers`/`searchTeam`。 |
| `/teaminvite/:teamId` | `TeamInvite.vue` | 邀请好友入群或创建群，使用 `getPinyin`、`delegateTeamFunction`。 |
| `/general` | `General.vue` | 我的资料 + 注销（`logout`）。 |
| `/teamlist/:teamType` | `TeamList.vue` | 按类型列出有效群，跳转聊天。 |
| `/teamcard/:teamId` | `TeamCard.vue` | 申请入群，依据 `joinMode` 自动选择流程。 |
| `/teammanage/:teamId` | `TeamManage.vue` | 群设置（头像、名称、权限、退群/解散），大量使用 `delegateTeamFunction`。 |
| `/teamsetting` | `TeamSetting.vue` | 通用编辑页，由 `enterSettingPage` 注入配置。 |
| `/teammembers/:teamId` | `TeamMembers.vue` | 全量成员列表（复用 `TeamMember` 组件）。 |
| `/teammembercard/:member` | `TeamMemberCard.vue` | 群成员详情，支持设置昵称/身份/禁言/移除。 |
| `/teamSendMsgReceipt/:teamId` | `TeamSendMsgReceipt.vue` | 快速发送需要群回执的文本消息。 |
| `/msgReceiptDetail/:msgInfo` | `TeamMsgReceiptDetail.vue` | 查询群消息已读/未读成员。 |

> 路由均为懒加载（`require([...], resolve)`），方便自主拆分。

---

## 5. 共享 UI 组件（`src/pages/components`）

| 组件 | Props / 事件 | 说明 |
| --- | --- | --- |
| `ChatEditor` | `type` (`session`/`chatroom`)、`scene`、`to`、`isRobot`、`invalid`、`invalidHint`、`advancedTeam` | 消息输入工具栏，集成文本、贴图、文件、语音、机器人、群回执等功能。触发的 Vuex action：`sendMsg`、`sendRobotMsg`、`sendFileMsg`、`sendChatroomMsg`、`sendChatroomRobotMsg`、`sendChatroomFileMsg`、`showLoading`/`hideLoading`、`continueRobotMsg`。 |
| `ChatList` | `type`、`canLoadMore`、`msglist`、`userInfos`、`myInfo`、`isRobot`、`isHistory` | 渲染消息列表，内部逐条挂载 `ChatItem`，并在媒体加载完成后广播 `msgs-loaded`。 |
| `ChatItem` | `type`、`rawMsg`、`userInfos`、`myInfo`、`isRobot`、`isHistory` | 消息单元，处理文本、系统提示、图片/音视频、文件、机器人模版、时间标签、群回执入口、长按撤回、语音播放等。 |
| `ChatEmoji` | `type`、`scene`、`to` | 表情/贴图面板，`add-emoji` 事件将文本贴入 editor，贴图消息直接调度相关 action。 |
| `TeamMember` | `teamId`、`advanced`、`showAllMode`、`filterAccount` | 群成员宫格，支持添加/移除/禁言入口，自动补拉成员信息。 |
| `NavBar` | 无 | 顶部 Tab 栏，使用 `<router-link>` 切换主入口。 |
| `Loading` | 响应 `state.isLoading` | 全局 Loading Toast。 |
| `FullscreenImg` | 响应 `state.isFullscreenImgShow` | 图片预览蒙层，点击关闭触发 `hideFullscreenImg`。 |

---

## 6. 插件

| 插件 | 用途 | 使用示例 |
| --- | --- | --- |
| `toastPlugin` (`src/plugins/toastPlugin.js`) | 注入 `this.$toast(text)`，底层包裹 VUX `ToastPlugin`，在缺失 VUX 时 fallback 到 `alert`。 | `Vue.use(ToastPlugin)` |
| 手势指令 `v-touch` (`src/plugins/touchEvent.js`) | 解决 Vue 2 无官方 `vue-touch` 的缺口，支持 `hold`、`tap`、`swipeleft/right/up/down`。 | `<li v-touch:swipeleft="onSwipe">` |
| `Recorder` (`src/plugins/recorder.js`) | Web Audio 流录音器，支持 `record/stop/clear/getBuffer/exportWAV`，带降级与 `navigator.mediaDevices` polyfill。被 `ChatEditor` 的语音功能使用。 | `const recorder = new Recorder(source, { numChannels: 1 })` |
| `inline-worker` | Worker 兼容层，允许把函数直接转成前端 Worker 或模拟 Worker 行为。被 `Recorder` 内部引用。 |

---

## 7. 工具函数

### 7.1 `src/utils/index.js`

| 函数 | 说明 | 典型场景 |
| --- | --- | --- |
| `encode(map, content)` / `escape(content)` | HTML 及特殊字符转义，`escape` 还会处理 `<br/>`。 | 富文本消息渲染。 |
| `object2query(obj)` | 将对象拼接为 URL Query 字符串。 | 注册页 `XMLHttpRequest` 请求。 |
| `mergeObject(dest, src)` / `mergeVueObject(dest, src)` | 普通 Object 合并 / 使用 `Vue.set` 保持响应式。 | 合并名片、机器人、群信息字典。 |
| `mapMsgType(msg)` | 返回人类可读的消息类型标签。 | 会话列表 lastMsg 显示。 |
| `stringifyDate(datetime, simple)` / `formatDate(datetime, simple)` | 生成 `withYear/withMonth/...` 结构并据时间间隔返回最合适的格式。 | 消息时间戳。 |
| `parseSession(sessionId)` | 解析 `p2p-xxx` / `team-xxx`，返回 `{scene,to}`。 | 聊天、历史、已读回执逻辑。 |
| `parseCustomMsg(msg)` | 针对 `type==='custom'` 的消息返回 `[猜拳消息]` 等提示。 | 会话列表/历史。 |
| `getFriendAlias(userInfo)` | 统一获取好友显示名（备注优先）。 | 多处 UI。 |
| `generateChatroomSysMsg(data)` / `generateTeamSysmMsg(data)` | 将聊天室/群系统通知结构化为中文描述。 | `ChatItem`、`Session`。 |
| `getNickNames(users)` / `getTeamUpdateInfo(msg)` | 群系统辅助函数，被 `generateTeamSysmMsg` 调用。 |
| `teamConfigMap` | 群配置文案（验证/邀请/权限等）。供设置页展示。 |

### 7.2 其他工具

| 文件 | API | 用途 |
| --- | --- | --- |
| `src/utils/page.js` | `turnPage(message, url)`、`showNav(path)`、`scrollChatListDown(pos)`、`getChatListHeight`、`getChatListScroll` | 页面跳转、是否显示底部导航、滚动聊天列表到底部。 |
| `src/utils/cookie.js` | `setCookie`、`readCookie`、`delCookie` | 登录态 `uid` / `sdktoken` 本地持久化。 |
| `src/utils/md5.js` | `MD5(string)` | 登录/注册伪加密。 |
| `src/utils/pinyin.js` | `getPinyin(text, splitter=' ')` | 群邀请页按拼音分组好友。 |
| `src/utils/polyfill.js` | 为老设备补齐 `Array.prototype.find / findIndex`。 |

---

## 8. Vuex 状态与 Action API

### 8.1 关键状态分组（`state.js`）

- **全局 UI**：`isLoading`、`isRefresh`、`isFullscreenImgShow`、`fullscreenImgSrc`、`transitionName`。
- **用户与好友**：`nim` 实例、`userUID`、`myInfo`、`userInfos`、`userSubscribes`、`friendslist`、`robotslist`、`robotInfos`、`blacklist`。
- **会话与消息**：`msgs`、`msgsMap`、`sessionlist`、`sessionMap`、`currSessionId`、`currSessionMsgs`、`currSessionLastMsg`、`noMoreHistoryMsgs`。
- **系统消息**：`sysMsgs`、`customSysMsgs`、`sysMsgUnread`、`customSysMsgUnread`。
- **群相关**：`teamlist`、`teamMembers`、`muteTeamIds`、`teamSettingConfig`、群消息回执相关 `sentReceipedMap`、`receiptQueryList`、`teamMsgReads`、`teamMsgReadsDetail`。
- **聊天室**：`chatroomInsts`、`chatroomInfos`、`currChatroom`、`currChatroomId`、`currChatroomMsgs`、`currChatroomInfo`、`currChatroomMembers`。

### 8.2 通用 Action（按功能分组）

| Action | 触发方式与参数 | 功能 |
| --- | --- | --- |
| `showLoading` / `hideLoading` | `this.$store.dispatch('showLoading')` | 控制全局 Loading。 |
| `showFullscreenImg({src})` / `hideFullscreenImg` | 图片点击放大 / 关闭。 |
| `updateRefreshState` | 内部调用，标记刷新完成。 |
| `connect({type='nim', chatroomId, force})` | 自动检测 cookie / nim 实例，`type==='chatroom'` 时调用 `nim.getChatroomAddress`。 |
| `initNimSDK({uid, sdktoken})` | 手动重连；封装 SDK 各类回调。 |
| `logout` | 清除 cookie，断开 nim，并跳转登录。 |

**联系人 / 搜索**

| Action | Payload | 说明 |
| --- | --- | --- |
| `searchUsers({ accounts, done })` | 支持单个或数组账号，成功后写入 `searchedUsers`。 |
| `searchTeam({ teamId, done })` | 查询群资料写入 `searchedTeams`。 |
| `resetSearchResult` | 清空搜索缓存。 |
| `addFriend(account)` / `deleteFriend(account)` / `updateFriend({account, alias})` | 透传 SDK `nim.addFriend/updateFriend/deleteFriend`。 |
| `updateBlack({ account, isBlack })` | 加入/移除黑名单。 |

**会话 / 消息**

| Action | Payload | 说明 |
| --- | --- | --- |
| `setCurrSession(sessionId)` | 将会话设为当前、发送 P2P 已读回执、初始化 `currSessionMsgs`。 |
| `resetCurrSession` | 离开聊天页后调用。 |
| `deleteSession(sessionId)` | 先删服务器 Session，再删本地缓存。 |
| `sendMsg({ type, scene, to, text, content, pushContent, needMsgReceipt })` | 文本/自定义消息发送。 |
| `sendFileMsg({ scene, to, type?, fileInput?, blob?, uploadprogress })` | 自动识别图片/视频/文件/音频。 |
| `sendRobotMsg({ type, scene, to, robotAccid, content, params, target, body })` | 机器人文案/欢迎/模板交互。 |
| `revocateMsg({ idClient })` | SDK 撤回，自动插入 `tip`。 |
| `updateLocalMsg(msg)` | 写入 `localCustom`，用于本地语音未读状态。 |
| `getHistoryMsgs({ scene, to })` | 拉取更多历史，会自动 `setNoMoreHistoryMsgs`。 |
| `resetNoMoreHistoryMsgs` | 回到聊天后重置。 |
| `sendMsgReceipt` | P2P 会话发送已读。 |

**系统消息**

| Action | 说明 |
| --- | --- |
| `markSysMsgRead({ sysMsgs? })` / `markCustomSysMsgRead` | 标记系统/自定义消息为已读。 |
| `resetSysMsgs({ type: 0|1 })` / `deleteSysMsgs({ type, idServer })` | 清空或删除单条系统消息。 |

**聊天室**

| Action | 说明 |
| --- | --- |
| `initChatroomSDK({ chatroomId, address })` / `resetChatroomSDK(chatroomId?)` | 连接/断开聊天室实例。 |
| `sendChatroomMsg({ type, text, content })` / `sendChatroomRobotMsg` / `sendChatroomFileMsg` | 聊天室消息发送。 |
| `getChatroomHistoryMsgs({ timetag })` | 拉取聊天室历史。 |
| `initChatroomInfos(obj)` / `getChatroomInfo()` / `getChatroomMembers()` / `clearChatroomMembers()` | Demo 房间信息与在线成员维护。 |

**群与消息回执**

| Action | 说明 |
| --- | --- |
| `delegateTeamFunction({ functionName, options })` | 统一代理 `nim` 群相关方法（创建/邀请/禁言/退群等）。 |
| `onTeamNotificationMsg(msg)` | 处理 `notification` 消息更新 `teamInfo`。 |
| `enterSettingPage(config)` | 写入 `teamSettingConfig` 并跳到 `/teamsetting`。 |
| `getTeamMembers(teamId)` | 主动拉取群成员，含重试。 |
| `checkTeamMsgReceipt(msgs)` | 针对高级群发已读回执并维护查询列表。 |
| `getTeamMsgReads(needQuery[])` | 查询已读统计并写入 `teamMsgReads`。 |

### 8.3 Action 调用示例

```js
// 发送需要群已读回执的文本
this.$store.dispatch('sendMsg', {
  type: 'text',
  scene: 'team',
  to: teamId,
  text: this.inputMsg,
  needMsgReceipt: true
})
```

```js
// 创建高级群
this.$store.dispatch('delegateTeamFunction', {
  functionName: 'createTeam',
  options: {
    type: 'advanced',
    name: '产品讨论组',
    accounts: selectedAccounts,
    done: handleDone
  }
})
```

```js
// 自定义 Loading 场景
this.$store.dispatch('showLoading')
await apiCall()
this.$store.dispatch('hideLoading')
```

---

## 9. 登录 / 注册脚本

| 文件 | 重点逻辑 |
| --- | --- |
| `src/login.js` | 使用 `FastClick` 消除 300ms 延迟，`VueTouch` 支持手势。表单校验后将 `uid`、`sdktoken = md5(password)` 写入 cookie 并跳转 `config.homeUrl`。 |
| `src/regist.js` | 同上，额外调用 `POST ${config.postUrl}/api/createDemoUser`（`application/x-www-form-urlencoded`）注册 Demo 账号，成功后与登录同流程。 |

> 真实场景下应替换为自己服务端的注册/鉴权接口，只需在登录成功后写入 cookie 并触发 `connect()` 即可。

---

## 10. 常用开发示例

1. **在任意页面强制重连 IM**

```js
this.$store.dispatch('connect', { force: true })
```

2. **跳转到系统消息并清空未读**

```js
this.$router.push('/sysmsgs')
this.$store.dispatch('markSysMsgRead')
this.$store.dispatch('markCustomSysMsgRead')
```

3. **在自定义组件里发送自定义贴图**

```js
this.$store.dispatch('sendMsg', {
  type: 'custom',
  scene: 'p2p',
  to: account,
  pushContent: '[贴图表情]',
  content: {
    type: 3,
    data: { catalog: 'emoji', chartlet: '001' }
  }
})
```

4. **调用工具函数格式化时间**

```js
import utils from '@/utils'
const readable = utils.formatDate(Date.now())
```

5. **使用 `TeamMember` 过滤已读/未读账号**

```html
<team-member :teamId="teamId" :advanced="true" :filterAccount="readAccounts" />
```

---

## 11. 版本建议与扩展

- **SDK 升级**：若需更新 IM SDK 版本，可在 `src/configs/index.js` 切换 `sdk` 指向，并确认 `src/sdk` 目录存在对应文件。
- **多端登录提醒**：`initNimSDK` 已留有 `onwillreconnect`、`kicked` 处理，二次开发可在 `pageUtil.turnPage` 前增加自定义弹窗。
- **Plug-in 扩展**：`Recorder` 和 `touchEvent` 插件均为独立模块，可提取到独立 npm 包复用。
- **安全性**：当前登录/注册逻辑只做演示，生产环境务必替换为 HTTPS + 真正的后端鉴权与 Token 管理。

---

> 如需进一步扩展（例如增加新业务路由、定制消息渲染），建议遵循本手册中已有组件/Action 的入参、事件与状态约定，以保证与现有数据流兼容。

