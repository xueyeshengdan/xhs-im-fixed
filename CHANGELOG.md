# 更新记录

基线：上游 `czm15053/linuxdo-idea-ui` 的 `xhs/xhs-im.user.js` v0.1.0。

## 0.1.10

点评论用户名/头像时改为**在新标签页打开个人主页**，当前帖子页完全不动（不用再返回、不会丢瀑布流位置）。

- `goUserProfile()` 用 `pageWindow().open(full, "_blank")` 打开主页 URL；弹窗被浏览器拦截时降级为当前页整页导航，保证至少能进主页；全程仍不碰 SPA 路由与 history。
- 新增 `profileUidFromNative()`：采集阶段 Vue 组件数据可能还没挂上，点击瞬间再从原生评论项的组件数据提一次 `userId`（兼容 `user_id` / `id`），拼出可打开的 URL，减少「只有 Vue click handler、只能在当前页跳」的情况。
- 诊断 `mode` 取值更新为 `tab` / `assign-fallback` / `native-click-current` / `none`。
- 验证：更新 `test-profile-nav.js` 与 `test-profile-link.js` 监听 popup，要求当前页仍停在 `/explore/`、恰好 1 个新标签命中主页 URL；新增 N6「点击瞬间才挂上 Vue 用户 ID」场景。0.1.9 基线 1/6（会在当前页跳走），0.1.10 为 6/6；主页链接 3/3、评论 5/5、返回延迟 3/3、滚动 3/3、点赞 9/9、隐藏媒体 3/3 全部通过。

## 0.1.9

修复 0.1.8 实机上的「点评论用户名延迟很久才跳、跳过去主页空白、返回后瀑布流也不显示，必须刷新」。

- 根因：`openUserProfile()` 自行调用 `findVueRouter().push()`，找不到 router 时用 `history.pushState()` + 伪造 `PopStateEvent("popstate")` 操纵小红书 SPA 路由；800ms 后再补一次原生链接点击。这会打乱站点 Vue Router 的历史栈与页面状态：地址栏先变但组件数据没加载（空白主页），返回时 SPA 也不再渲染瀑布流，且补点击带来明显延迟。旧测试把「地址栏变成 /user/profile/...」误判为跳转成功，没覆盖真实渲染。
- 跳转层：删掉 `openUserProfile()`，改为 `goUserProfile()` —— 一律走真实整页导航 `location.assign()`，完全不碰 SPA 路由和 history。优先复用原生评论链接的完整 `href`（含 `xsec_token` / `xsec_source`），否则用合法 hex 用户 ID 拼 `/user/profile/<id>`，token 退用当前笔记 URL 的值；只有「无 ID 且无 href、仅原生 Vue click handler」时才 `dispatchClick()` 交给站点自己处理。
- 采集层：`commentFromRaw()` / `parseCommentItem()` 兼容 snake_case 字段（`user_info.user_id`、`user_id`、`xsec_token`）并校验 ID 必须 16–32 位 hex，避免把昵称或非法值拼进 URL；`nativeCommentAuthorLink()` 扩大评论项与用户名元素匹配范围。
- 诊断：点击时把 `name` / `id` / `profile` / `nativeHref` / `dest` / `mode` 落入站点 `localStorage['xhs-im-profile-diag']`（保留最近 12 条），便于实机定位。
- 验证：新增 `test-profile-nav.js`，覆盖「假 Vue router 只改 URL 不渲染」「无 router」「原生 href 带 token」「state 用 snake_case userId」「仅有原生 click handler」五种场景，验证真实导航在 ~10ms 内发生且没有 `router.push` / `pushState`。0.1.8 基线 1/5（有 ID 的四种场景全部没有真实导航），0.1.9 为 5/5；既有回归主页链接 3/3、评论 5/5、返回延迟 3/3、滚动 3/3、点赞 9/9、隐藏媒体 3/3 全部通过。

## 0.1.8

修复「在评论区点用户名（或头像）不能进入个人主页」。

- 根因：评论采集 `parseCommentItem()` 只从 `a[href*="/user/profile/"]` 取用户 ID；小红书评论区的用户名常是无有效 href 的 Vue handler，ID 只存在于组件数据（`__vueParentComponent` 的 `comment.userInfo.userId`）。于是 `profileHref = ""`、`handle` 退化成中文昵称，渲染出的 `data-profile=""` / `data-handle="评论者0"` 让 `openUserProfile()` 拼出 `/user/profile/评论者0` 这类无效地址。另外 `collectNoteComments()` 里 fromDom 会覆盖 fromState，把 state 里已有的真实 `profileHref` 擦成空值；`mergeRepliesStable()` 也会用后续批次的空值擦掉旧字段。
- 采集层：`parseCommentItem()` 增加从 Vue 评论数据提取 `userId`，生成 `profileHref` 与合法 `handle`；`normalizeReplyProfile()` 统一校准（有 ID 就补 `profileHref`，`handle` 是昵称就换成 ID），在 `collectNoteComments()` 与 `renderDetailThread()` 两处生效；`collectNoteComments()` 合并时保留 fromState 的用户 ID，`mergeRepliesStable()` 不再用空字符串覆盖已有非空字段。
- 跳转层：`openUserProfile()` 用 `isUserId()` 校验 ID（16–32 位 hex），昵称不再被拼进 URL；`xsec_source` 改为沿用原生链接的值（如 `pc_note`）而非固定 `pc_feed`。
- 兜底：新增 `nativeCommentAuthorLink()`，按评论 id / 昵称找到原生评论区的用户名链接；`openUserProfile()` 失败时（或 router.push 800ms 后仍未落到个人主页）直接复用原生链接的点击行为，交给站点自己的 Vue 路由处理。
- 验证：新增 `test-profile-link.js`，构造「原生用户名无有效 href + Vue 组件数据带 userId」「只有原生 Vue click handler」「原生链接带 xsec_token」三种场景。0.1.7 基线 1/3（前两种都跳到 `/user/profile/评论者0`），0.1.8 为 3/3；既有回归评论 5/5、滚动 3/3、返回延迟 3/3、点赞 9/9、隐藏媒体 3/3 全部通过。

## 0.1.7

修复「从帖子返回瀑布流时先跳到顶部、过一会才跳回进入前位置」的延迟与可见跳变。

- 根因：0.1.1 的 `tryRestoreFeedScroll()` 是 150ms 定时轮询，只有等 `scrollHeight` 攒够高度才一次性设 `scrollTop`；期间容器被清空/重建后显示的是瀑布流顶部。内容不足时还要靠 `loadMoreFeed()`（400ms 节流）和 `scheduleFeedSync()`（700ms 防抖）分多轮补齐，于是出现「先到顶 → 等一会 → 明显一跳」。
- 新增 `presetFeedScrollForBack()`：点击详情返回按钮、路由尚未变化时，DOM 仍完整，直接把 `scrollTop` 预置回保存值，多数场景零等待。
- 新增 `xim-feed-restoring` 遮罩（`visibility: hidden`，不影响布局与 `scrollHeight`）：恢复未完成前不展示顶部内容，完成/超时/用户主动滚动时立即揭开。
- 用单一恢复控制器 `beginFeedRestore()` 取代轮询：`restoreSeq` 取消旧循环避免并发抢滚动条，MutationObserver + 首轮 0ms 调度在内容一就绪就校准，内容不足时同步调用 `syncChatMessages()` 主动补渲染；`wheel` / `touchstart` / `keydown` 让用户随时接管滚动条，4 秒硬上限兜底。
- `applyTheme` 的返回分支与 `bootstrap` 改为统一的 `setPendingFeedRestore()` / `consumePendingFeedRestore()`，去掉 `resetChatMessages` 的 200ms 和 bootstrap 的 800ms 固定延迟。
- 验证：新增 `test-restore-latency.js`，逐帧采样返回后的 `scrollTop` 与遮罩状态。0.1.6 在「feed 重建为 15 条」「加载被拖慢」两个场景出现可见顶部帧与跳变（1/3 通过），0.1.7 三个场景均无可见顶部帧、无跳变（3/3 通过）；既有回归滚动 3/3、点赞 9/9、评论 5/5、隐藏媒体 3/3 全部通过。

## 0.1.6

修复「隐藏媒体：纯文本摸鱼模式」把飞书皮肤中栏会话头像一起隐藏。

- 根因：`CSS_CORE_EXTRA` 的 `im-hide-media` 规则里混入了 `.im-conv-avatar img` 与 `.im-msg-avatar img`，而 `im-hide-media` 挂在 `<html>` 上全局生效，没有区分「小红书内容媒体」与「IM 皮肤 UI 装饰头像」。用 `<img>` 的头像和群组九宫格头像被 `display: none !important`，文字/格子 mask 头像（`<span>`）不受影响，所以表现为「部分群组、人的头像消失」。
- 隐藏规则统一限定在 `.im-chat-panel`（右栏内容区 + 详情抽屉）作用域内，中栏/左栏不再受影响；移除两条头像隐藏规则。
- 新增显式保护规则：摸鱼模式下 `.im-conv-avatar img` / `.im-msg-avatar img` / `.im-chat-avatar img` / `.im-rail-avatar img` / `.im-rail-me-ava img` / `.im-thread-pin-avatar img` 强制 `display: block !important`。
- 验证：Playwright 加载真实脚本 + 真实按钮，5 类头像探针在开启后全部保持显示，7 类内容媒体探针全部隐藏，关闭后全部恢复；旧版同样用例可稳定复现 FAIL。

## 0.1.5

修复「下滑加载更多评论后，评论显示错位 / 滚动条上滑」。

- 新增 `replyKeyOf()` / `mergeRepliesStable()`：已有评论按 key 保持原顺序与原位置，仅用新数据补字段；本次采集到的新评论按相对顺序追加到末尾
- `applyCommentBatch()` 改用稳定合并，并重写「是否有实质变化」判定（新增评论、头像补齐、文本变化才重建），避免无谓的 `innerHTML` 全量重建
- 「展开全部评论」与 `syncDetailDrawer()` 兜底渲染里两处直接 `replies = ...` 赋值也改走稳定合并
- `CSS_CORE_EXTRA` 从 `overflow-anchor: none` 改回 `auto`，恢复浏览器原生 scroll anchoring 来补偿图片/字体加载导致的高度变化
- 新增 `saveCommentDiag()`：每次 `renderDetailThread()` 落盘 `localStorage['xhs-im-comment-diag']`（最多 25 条），记录 `stable` / `sameNote` / `beforeTop` → `afterTop` / `beforeN` → `afterN` / `head` / `anchor`

实测：全量重排场景从 0.1.4 的 `scrollTop 1609 → 906`、评论序列交错，变为 `1609 → 1609` 且前 20 条顺序完全不变。

## 0.1.4

尝试修复评论加载后的位置漂移。

- 新增 `captureDetailAnchor()` / `restoreDetailAnchor()`：按「视口里第一条可见评论 + 视口内偏移」恢复位置，而不是按 `scrollTop` 数值；分 6 次延迟校正
- `detailAnchorGuardUntil`：重建派发 scroll 事件期间屏蔽 `pageMoreComments()`，避免加载→重建→再加载抖动；用户在此期间主动滚动时让位
- `renderDetailThread()` 用 `sameNote`（`pinKey` 与 `dataset.pinId` 一致）区分同笔记更新与新笔记打开
- 当时把 `.im-detail-body` 设为 `overflow-anchor: none`

后来在真实使用中确认不够：锚点只保证单条评论回到原位，列表整体重排仍会造成错位，且关闭原生锚定是帮倒忙。0.1.5 从数据层根治。

## 0.1.3

修复 0.1.2 之后「不假点赞了，但赞点不上」。

- 触发顺序改回原生 `btn.click()` 优先 → 完整 pointer/mouse 事件序列（从最内层叶子派发，一次冒泡经过整条链）→ Vue 组件方法（扫描 `proxy` / `exposed` / `type.methods` / 所有 `on*`，支持多种参数形态）
- 按钮候选从 1 个扩到最多 8 个（详情容器 / 弹层 / 原生 feed 卡片 / 全文档兜底），逐个尝试
- 全量写请求审计：fetch / XHR / sendBeacon 在请求发出时即记为 pending，响应后结算；接口识别放宽为按动作词匹配，另有 `netFallback` 兜底
- 一旦检测到任何请求发出就停止继续派发，杜绝重复触发把 like 抵消成 dislike；失败上限 7 秒
- 失败时把完整诊断写入 `localStorage['xhs-im-diag']`

0.1.2 的三个叠加问题：把能用的 `btn.click()` 换成了自定义事件序列；审计只认固定接口路径（请求成功发出也会被判「没请求」）；多目标连续派发、每个只等 360ms，签名计算慢时重复点赞互相抵消。

## 0.1.2

修复点赞假成功：点击后 UI 立即变红心并提示「已点赞」，但退出详情再进来状态就丢、手机同账号看不到。

- `toggleLike` / `toggleRetweet` / `toggleFollowOnProfile` 改写为以服务端响应为准
- 新增 `installActionCapture()`：被动拦截 fetch / XHR 的写操作，解析响应判定成败
- 移除伪造成功状态的 `liked: isNowLiked !== wasLiked ? isNowLiked : !wasLiked`
- 新增 `saveActionState()` / `applyActionState()`：把已确认的状态写回数据模型，避免退出重进被重新采集的原生状态覆盖
- 乐观 UI 改为「提交中…」，失败回滚并展示服务端原因
- 加入重复点击 / pending 防护

## 0.1.1

修复「推荐瀑布流点进帖子，点返回不回到进入前的位置，直接回到顶部」。

- 进帖前按路由 key 保存 `scrollTop`，持久化到 sessionStorage（15 分钟过期、最多 8 个 key）
- 返回 feed 时带重试恢复（最多 80 次 × 150ms）；内容高度不够就驱动 `loadMoreFeed()` 回填
- 修复 `seen` 集合与 DOM 脱钩：DOM 元素被清掉后 id 仍在 `seen` 里，`syncChatMessages` 会跳过重建导致 feed 变空；现在元素不存在时从 `seen` 移除
- `resetChatMessages()` 后挂恢复、bootstrap 时读 sessionStorage（覆盖整页重载路径）
- 点刷新 / 切会话时主动清除保存，避免和「主动回顶部」打架
- `clickNativeNoteCard` 加重复 `pushState` 守卫：直接打开 note URL 时会压入同 URL 的重复历史条目，导致 `back()` 先落在重复条目上，表现为「点返回没反应」
