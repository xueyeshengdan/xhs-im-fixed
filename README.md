# 小红书 · IM 三合一样式（修复维护版）

基于 [czm15053/linuxdo-idea-ui](https://github.com/czm15053/linuxdo-idea-ui) 的 `xhs/xhs-im.user.js`（v0.1.0）做的 **bug 修复分支**：把小红书换成钉钉 / 飞书 / 企业微信三栏 IM 外观，只换皮、不碰业务数据。

原脚本的创意和样式全部来自上游；这个仓库只收录针对实际使用中发现的问题所做的修复，便于独立安装、更新和回滚。

## 修了什么

| 版本 | 问题 | 处理 |
| --- | --- | --- |
| 0.1.1 | 从推荐瀑布流点进帖子，返回后回到列表顶部，刷到的位置丢失 | 按路由保存 `scrollTop`（sessionStorage 持久化，15 分钟过期）；返回时带重试恢复，内容不足时驱动 `loadMoreFeed()` 回填；修复 `seen` 集合与 DOM 脱钩导致 feed 变空；重复 `pushState` 守卫 |
| 0.1.2 | 点赞显示「已点赞」，但退出重进状态丢失、手机上同账号看不到 | 移除伪造成功状态的 `!wasLiked` 兜底；接入 fetch / XHR 写操作审计，以服务端响应判成败，失败回滚 UI 并如实提示 |
| 0.1.3 | 0.1.2 变成「不假点赞了，但赞点不上」 | 触发顺序改回原生 `btn.click()` 优先，再是完整事件序列、Vue 组件方法；按钮候选扩到 8 个；全量写请求审计（fetch / XHR / sendBeacon）+ 按动作词识别接口；检测到请求即停止派发，避免重复点击互相抵消；失败时自动落盘诊断 |
| 0.1.4 | 下滑加载评论后位置漂移 | 加入「可见评论 + 视口偏移」的锚点恢复，屏蔽重建瞬间的连锁分页（后来证明只救单条评论，不够） |
| 0.1.5 | 加载完评论后评论显示错位 / 滚动条上滑 | **根治**：评论批次改为稳定顺序合并（已有评论保持原顺序原位置、只补字段，新评论追加末尾）；三处 `replies` 赋值统一走合并；恢复 `overflow-anchor: auto` 让浏览器补偿图片/字体高度变化；新增评论渲染诊断落盘 |

关键根因记录：

- 点赞链路原本用 `liked: isNowLiked !== wasLiked ? isNowLiked : !wasLiked`，原生状态没翻转时反而返回「已点赞」，属于静默假成功。XHS 点赞接口带 `x-s` / `x-s-common` / `x-t` 签名，必须复用页面自身的请求链，不能自己构造 `fetch`。
- 评论采集 `collectNoteComments` 按 Map 合并（`fromState` 优先、`fromDom` 追加），批次间顺序可能完全不同；配合 `detail.replies = replies` 全量替换和 `innerHTML` 整段重建，就会把用户正在看的评论挪到别处。0.1.4 的锚点补丁只能把一条评论拉回原位，救不了整个列表顺序。

## 安装

需要 Chrome / Edge / Firefox 上的 [Tampermonkey](https://www.tampermonkey.net/)（或其它用户脚本管理器）。

**安装 / 更新就点这个链接：**

https://raw.githubusercontent.com/xueyeshengdan/xhs-im-fixed/main/xhs-im.user.js

Tampermonkey 会弹出安装/更新确认页。装过上游版本也会识别为更新，不会出现两份并存。

> 更新脚本后请 **刷新小红书页面**（Cmd+R）：用户脚本更新不会作用于已加载的页面。

## 皮肤切换入口

三套皮肤的入口位置不一致，不是故障：

- **飞书 / 企业微信**：左侧栏底部有带文字的「切换外观」大按钮
- **钉钉**：只有列表顶部一排小图标里最右侧那个 32×32 纯图标按钮（悬停显示「切换外观」），左侧栏底部是「更多」

万一卡住，可在控制台执行后刷新：

```js
localStorage.setItem('xhs-im-skin', 'feishu');
location.reload();
```

## 诊断与排障

脚本会把诊断信息写入当前站点的 `localStorage`，方便在不方便贴控制台输出时定位问题：

- `xhs-im-diag` — 点赞完全没触发任何服务器请求时写入，包含按钮结构、Vue handler、近期请求
- `xhs-im-comment-diag` — 每次详情评论列表渲染时写入（最多 25 条），含 `stable`（顺序是否稳定）、`beforeTop → afterTop`、`beforeN → afterN`、`head`（前 8 条评论 id）、`anchor`

排查「评论错位」时重点看 `stable`：为 `false` 说明仍有顺序重排；为 `true` 但 `afterTop` 明显小于 `beforeTop` 则偏向高度变化或滚动钳制。

## 验证情况

使用 Playwright 构造仿 XHS 的 DOM / SPA 路由 / Vue 组件 / 带签名请求链路做回归：

- 评论场景 5/5（末尾追加、前面插入、全量重排、展开全部评论、用户主动滚动让位）
- 点赞链路 9/9（DOM click、Vue-only、XHR、1.5s 慢响应、非标准接口路径、服务端拒绝、完全静默、退出重进状态保持）
- 滚动位置修复回归 3/3（SPA 返回、feed 清空重建、硬导航整页重载）

**限制**：这些是本地 mock 实测，不是线上登录态的自动化测试；真实站点的最终表现依赖 XHS 当前的 DOM / Vue 结构和接口形态。脚本在 `document-start` 运行、依赖原生元素代理交互，若站点大改，需重新核对选择器与接口识别规则。

## 许可

上游为 MIT（`Copyright (c) 2026 czm15053`），本仓库沿用 MIT 并保留原版权声明，详见 [LICENSE](LICENSE)。
