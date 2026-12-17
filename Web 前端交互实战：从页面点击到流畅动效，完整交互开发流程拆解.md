# Web 前端交互实战：从页面点击到流畅动效，完整交互开发流程拆解.md

## 前言

很多前端开发者写页面时，重心大多放在布局还原、样式适配上，很容易忽略**交互**。一个页面结构完整、样式精美，但点击无反馈、弹窗卡顿、滚动抖动、动效生硬，用户体验会大打折扣。

Web 前端交互不只是写一个点击事件、加一段 CSS 动画，它是一套完整链路：**事件捕获与响应 → 状态管理 → 反馈设计 → 动效实现 → 兼容与性能优化 → 异常兜底**。本文就从最基础的页面点击开始，一步步拆解完整交互开发流程，同时结合实战案例，讲解常见坑点和落地思路，不管是原生 JS 项目还是 Vue/React 框架项目，这套流程都适用。

## 一、交互需求拆解：先定义交互行为，再写代码

开发交互的第一步不是上手写 JS，而是**拆解需求**，很多交互 bug 根源就是需求考虑不全。拿到一个交互需求，需要回答这几个问题：

1. **触发源是什么**：鼠标点击、hover、移动端触摸、键盘回车/ESC、滚动触发？
2. **触发后页面状态变化**：弹窗弹出？菜单展开？表单显示隐藏？数据加载？
3. **用户反馈**：点击时要不要加载态、禁用按钮、光标变化？成功/失败提示？
4. **动效规则**：动画时长、缓动函数、是否支持中断、动画是否需要异步等待？
5. **边界场景**：重复点击怎么办？快速连续点击会不会触发多次请求？ESC 是否可以关闭弹窗？滚动时会不会和手势冲突？

举个简单例子：点击按钮弹出弹窗。
很多人只写 `click` 事件控制弹窗显示隐藏，忽略边界：连续快速点击会重复创建弹窗；弹窗打开后点击背景关闭；按ESC关闭；弹窗打开时页面禁止滚动；加载中按钮置灰不可点击。这些都属于交互需求拆解环节。

> 
> 核心原则：**交互优先考虑人的感知，其次才是代码实现**。

## 二、底层原理：浏览器事件模型，交互的基础载体

所有Web交互，底层都依赖浏览器DOM事件机制，页面点击就是最典型的事件。

### 2.1 事件流：捕获 → 目标 → 冒泡

点击页面元素时，事件会先从顶层document向下捕获，到达目标元素，再向上冒泡。

- 事件冒泡：最常用，事件委托就是利用冒泡，适合大量列表项点击场景，减少DOM事件绑定，节省内存。
- 事件捕获：从外到内触发，适合需要优先拦截事件的场景。

实战示例：事件委托（列表点击）

```
<ul id="list">
  <li>选项1</li>
  <li>选项2</li>
  <li>选项3</li>
</ul>
<script>
const list = document.getElementById('list');
list.addEventListener('click', function(e) {
  if(e.target.tagName === 'LI'){
    console.log('点击了：', e.target.textContent);
  }
})
</script>
```

不用给每一个li绑定click事件，新增li节点也无需重新绑定，是列表交互最优方案。

### 2.2 高频交互痛点：重复点击，防抖与节流

- **防抖 debounce**：多次触发，等停止触发一段时间后才执行。适合输入框搜索、窗口resize。
- **节流 throttle**：固定时间内只执行一次。适合滚动、拖拽、鼠标移动。

按钮提交场景，最常用**短时节流**，防止用户连续点击多次提交接口，造成重复请求、重复创建数据。

```
// 节流简单实现
function throttle(fn, delay = 500){
  let flag = false;
  return function(...args){
    if(flag) return;
    flag = true;
    fn.apply(this, args);
    setTimeout(()=> flag = false, delay);
  }
}
// 绑定按钮点击
const submitBtn = document.querySelector('#submit');
submitBtn.onclick = throttle(()=>{
  console.log('提交表单');
}, 800);
```

> 
> 注意：移动端不要直接使用click事件，click存在300ms延迟，优先使用`touchstart`；同时要处理触摸事件穿透问题。

## 三、交互状态管理：所有交互本质都是状态切换

任何前端交互，本质就是**状态变更驱动页面视图变化**。
状态分类：

1. 静态状态：弹窗打开/关闭、下拉菜单展开收起、开关选中/未选中
2. 异步状态：加载中、请求成功、请求失败
3. 临时交互状态：按钮hover、点击按下、禁用状态

### 实战：弹窗交互状态设计

弹窗至少维护4种状态：

- `visible`：是否显示弹窗
- `loading`：弹窗内部接口加载状态
- `canClose`：是否允许点击遮罩/ESC关闭（提交中不允许关闭）
- `animate`：控制入场/出场动画

❌ 错误写法：直接操作DOM `style.display='block'` 控制弹窗，状态散落在DOM操作里，不好维护，容易出现动画冲突。
✅ 推荐思路：**状态驱动视图**，状态变更后，自动触发视图更新与动画。原生JS可用变量维护状态，Vue/React直接使用响应式状态。

```
// 弹窗状态示例
const popupState = {
  visible: false,
  loading: false,
  canClose: true
}
function openPopup(){
  popupState.visible = true;
  // 触发入场动画
}
function closePopup(){
  if(!popupState.canClose || popupState.loading) return;
  popupState.visible = false;
  // 触发出场动画
}
```

> 
> 最佳实践：**不要把交互逻辑散落在多处，统一管理状态，所有动作都通过修改状态触发**。

## 四、动效实现：从简单过渡到流畅交互动画

交互的流畅感，很大程度由动效决定。Web前端动效主要两条路线：CSS Animation / Transition，Web Animation API。优先CSS实现简单动效，复杂可控动画使用Web Animation API，尽量避开JS高频操作样式（容易引发重排重绘）。

### 4.1 优先使用 transform + opacity

浏览器对 transform 和 opacity 可以开启GPU加速，不会触发页面重排（reflow）。
不要去修改 `top / left / width / height` 做动画，每次修改都会触发页面布局计算，元素一多就会卡顿。

弹窗入场动画示例：

```
.popup-mask{
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s ease, visibility 0.3s ease;
}
.popup-mask.show{
  opacity: 1;
  visibility: visible;
}
.popup-content{
  transform: translateY(-20px) scale(0.95);
  transition: transform 0.3s cubic-bezier(0.22,1,0.36,1);
}
.popup-mask.show .popup-content{
  transform: translateY(0) scale(1);
}
```

缓动函数推荐：`cubic-bezier(0.22,1,0.36,1)`，弹性柔和，适合弹窗、菜单展开，比默认`ease`更有高级感。

### 4.2 动画生命周期控制

动画不是一开一关就完事：

1. 入场动画：状态变为显示，播放进入动画
2. 出场动画：点击关闭，**先播放退场动画，动画结束后再把DOM隐藏/销毁**
3. 动画中断：动画播放中再次触发开关，需要取消上一次动画，防止动画冲突、闪烁

很多新手踩坑：直接把display:none，动画来不及播放就消失。解决方案：使用`visibility`配合transition，监听`transitionend`事件，动画结束后再操作DOM。

### 4.3 动效体验原则

1. 动画时长控制：页面微交互 150~~200ms；弹窗/面板 250~~350ms；超过500ms用户会觉得缓慢
2. 减少大面积动画，只做关键元素动效
3. 支持系统减少动画偏好：`prefers-reduced-motion`，给有前庭障碍用户关闭动画选项

```
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
  }
}
```

## 五、交互反馈：用户操作必须得到即时响应

交互设计最重要准则：**用户操作之后，必须立刻收到反馈，不能让用户怀疑点击有没有生效**。
常见反馈类型：

1. 点击反馈：按钮按下态样式，移动端触摸高亮；禁用按钮置灰，禁止重复点击
2. 加载反馈：接口请求时显示loading，骨架屏，进度提示
3. 结果反馈：操作成功toast，错误提示，表单校验红字
4. 状态反馈：开关切换、下拉展开，视觉上明确区分开/关

反面案例：用户点击提交按钮，页面无任何变化，用户反复点击，多次提交请求。
解决方案：点击后立刻将按钮置灰+显示loading，请求完成（成功/失败）再恢复按钮状态。

## 六、兼容性与冲突处理：移动端、键盘、无障碍

交互开发不能只在PC Chrome调试，还要覆盖多端场景：

1. **PC端键盘交互**：支持Tab聚焦、Enter确认、ESC关闭弹窗。很多页面只支持鼠标点击，键盘无法操作，不符合无障碍规范。弹窗打开时，焦点移入弹窗内第一个可输入控件；关闭弹窗焦点回到触发按钮。
2. **移动端触摸冲突**：下拉菜单、弹窗滚动，容易出现页面底层滚动穿透。解决方案：打开弹窗时禁止body滚动，关闭后恢复滚动。
3. 浏览器兼容：旧浏览器事件差异，事件对象、动画事件前缀；优先使用标准API，必要时做降级。
4. 无障碍（a11y）：交互组件补充`aria`属性，弹窗`aria-modal="true"`，按钮`aria-expanded`，屏幕阅读器可以识别交互组件状态。

## 七、性能调优：避免交互卡顿

交互卡顿，一般来自高频DOM操作、大量重排、长任务阻塞主线程。
优化清单：

1. 事件回调内部逻辑轻量化，不要在scroll、mousemove回调里做大量DOM查询、复杂计算；搭配节流防抖。
2. 动画使用 transform、opacity，避免触发reflow。
3. 事件委托减少全局事件监听数量，页面销毁时移除事件监听，防止内存泄漏。
4. 长任务拆分：复杂计算用 `requestIdleCallback` 放到浏览器空闲时间执行，防止阻塞主线程，造成点击延迟、动画掉帧。
5. 减少DOM节点频繁创建销毁，弹窗可以DOM复用，而不是每次open都createElement。

## 八、交互异常兜底：健壮性设计

真实场景总会出现异常：接口超时、网络断开、快速连续操作、用户非法输入。
交互兜底策略：

1. 请求超时：设置超时时间，超时自动终止请求，给出错误提示，恢复按钮状态。
2. 网络异常：捕获网络错误，友好提示，允许重试。
3. 状态锁：异步操作期间上锁，禁止二次触发交互。
4. 错误边界：避免一次异常JS报错，导致页面所有交互全部失效。

## 九、完整实战流程总结

一套标准Web前端交互开发完整流程：

1. 需求拆解：明确触发方式、状态、反馈、动效、边界场景
2. 方案选型：原生JS / 框架组件，CSS动画还是Web Animation API
3. 状态建模：定义交互全部状态，状态驱动视图
4. 事件绑定：事件委托，防抖节流，处理PC/移动端事件差异
5. 动效开发：transform动画，控制入场出场生命周期，兼容减少动画
6. 反馈实现：点击态、loading、成功失败提示
7. 边界与无障碍：ESC关闭、焦点管理、滚动穿透、aria属性
8. 性能优化：减少重排、事件清理、长任务拆分
9. 异常兜底：请求锁、超时处理、错误提示
10. 多端测试：PC、移动端不同浏览器验证交互效果

## 结语

Web前端交互不是锦上添花的“附加动画”，而是产品体验的核心骨架。优秀的交互，用户使用时感知不到代码存在，只会觉得页面响应及时、操作顺滑；而糟糕的交互，会直接打断用户操作流程。

从最简单的页面点击事件入手，理解浏览器事件模型，建立**状态驱动交互**的开发思路，再叠加动效、反馈、边界和性能优化，就能高质量落地各类复杂交互组件。不管是简单按钮、下拉菜单，还是弹窗、拖拽、手势交互，都可以复用这套完整开发流程。

---

https://yuanzhuo.bnu.edu.cn/user/8153823cf4c97536d34db76f8fd84ecf7b2fd348/about
https://yuanzhuo.bnu.edu.cn/user/95305e719a5d0c22f33dc1aa52d9bf29ba90b1e9/learn
https://yuanzhuo.bnu.edu.cn/user/1f09833cba01e798367e7bb7df348f1ffecb3e41/favorited
https://yuanzhuo.bnu.edu.cn/user/827d3840aecb428278a64b150043f6f90119eae5/group
https://yuanzhuo.bnu.edu.cn/user/7af1678adc785f8572c8a6c4a237016d42107a09/following
https://yuanzhuo.bnu.edu.cn/user/d630f0da8dcaa312d7ce5a52a93b0d06c96f3598/about
https://yuanzhuo.bnu.edu.cn/user/b8ce4d0eb5890e4e84ff235383ccf00eaaf7eee1/learn
https://yuanzhuo.bnu.edu.cn/user/b8ba7fcf9c56cdd82d2df9a65a3fbd62c134c58a/favorited
https://yuanzhuo.bnu.edu.cn/user/c9b06a405d57fa50347610b9171e55ff27fab3bf/group
https://yuanzhuo.bnu.edu.cn/user/f0bf464ac3d6cb0783c5691b9ca3dd8355a34fee/following
https://yuanzhuo.bnu.edu.cn/user/b6d4895ed68fdf98cb1cf185dfac75324f9908b7/about
https://yuanzhuo.bnu.edu.cn/user/a325c2e3468e02e0edc88b8792c4bb1f74ea1eee/learn
https://yuanzhuo.bnu.edu.cn/user/b81bc1d5687488bb3966f04e12f3c4b076f27abe/favorited
https://yuanzhuo.bnu.edu.cn/user/ff2387c6de34b51bcffa90a292d710a0a46f4de2/group
https://yuanzhuo.bnu.edu.cn/user/a2a8d0f53feb2aa6e903b6464e4104304ab58179/following
https://yuanzhuo.bnu.edu.cn/user/30af17566c6750d4a7407ccef9f120c64d5b15a9/about
https://yuanzhuo.bnu.edu.cn/user/ddad24431b357e86ba26ac2d58ea4faeb928c8b1/learn
https://yuanzhuo.bnu.edu.cn/user/c7a47d8f0685653a7cdb0269bcf69ce80408fea5/favorited
https://yuanzhuo.bnu.edu.cn/user/b7fd18c0870de571c67705c0491a71d301a783c7/group
https://yuanzhuo.bnu.edu.cn/user/d41d816eca71f26ec71d444abfd05382efb4a8be/following
https://yuanzhuo.bnu.edu.cn/user/f45584f039710e1775331edbead24b2a222ef3db/about
https://yuanzhuo.bnu.edu.cn/user/8153823cf4c97536d34db76f8fd84ecf7b2fd348/learn
https://yuanzhuo.bnu.edu.cn/user/95305e719a5d0c22f33dc1aa52d9bf29ba90b1e9/favorited
https://yuanzhuo.bnu.edu.cn/user/1f09833cba01e798367e7bb7df348f1ffecb3e41/group
https://yuanzhuo.bnu.edu.cn/user/827d3840aecb428278a64b150043f6f90119eae5/following
https://yuanzhuo.bnu.edu.cn/user/7af1678adc785f8572c8a6c4a237016d42107a09/about
https://yuanzhuo.bnu.edu.cn/user/d630f0da8dcaa312d7ce5a52a93b0d06c96f3598/learn
https://yuanzhuo.bnu.edu.cn/user/b8ce4d0eb5890e4e84ff235383ccf00eaaf7eee1/favorited
https://yuanzhuo.bnu.edu.cn/user/b8ba7fcf9c56cdd82d2df9a65a3fbd62c134c58a/group
https://yuanzhuo.bnu.edu.cn/user/c9b06a405d57fa50347610b9171e55ff27fab3bf/following
https://yuanzhuo.bnu.edu.cn/user/f0bf464ac3d6cb0783c5691b9ca3dd8355a34fee/about
https://yuanzhuo.bnu.edu.cn/user/b6d4895ed68fdf98cb1cf185dfac75324f9908b7/learn
https://yuanzhuo.bnu.edu.cn/user/a325c2e3468e02e0edc88b8792c4bb1f74ea1eee/favorited
https://yuanzhuo.bnu.edu.cn/user/b81bc1d5687488bb3966f04e12f3c4b076f27abe/group
https://yuanzhuo.bnu.edu.cn/user/ff2387c6de34b51bcffa90a292d710a0a46f4de2/following
https://yuanzhuo.bnu.edu.cn/user/a2a8d0f53feb2aa6e903b6464e4104304ab58179/about
https://yuanzhuo.bnu.edu.cn/user/30af17566c6750d4a7407ccef9f120c64d5b15a9/learn
https://yuanzhuo.bnu.edu.cn/user/ddad24431b357e86ba26ac2d58ea4faeb928c8b1/favorited
https://yuanzhuo.bnu.edu.cn/user/c7a47d8f0685653a7cdb0269bcf69ce80408fea5/group
https://yuanzhuo.bnu.edu.cn/user/b7fd18c0870de571c67705c0491a71d301a783c7/following
https://yuanzhuo.bnu.edu.cn/user/d41d816eca71f26ec71d444abfd05382efb4a8be/about
https://yuanzhuo.bnu.edu.cn/user/f45584f039710e1775331edbead24b2a222ef3db/learn
https://yuanzhuo.bnu.edu.cn/user/8153823cf4c97536d34db76f8fd84ecf7b2fd348/favorited
https://yuanzhuo.bnu.edu.cn/user/95305e719a5d0c22f33dc1aa52d9bf29ba90b1e9/group
https://yuanzhuo.bnu.edu.cn/user/1f09833cba01e798367e7bb7df348f1ffecb3e41/following
https://yuanzhuo.bnu.edu.cn/user/827d3840aecb428278a64b150043f6f90119eae5/about
https://yuanzhuo.bnu.edu.cn/user/7af1678adc785f8572c8a6c4a237016d42107a09/learn
https://yuanzhuo.bnu.edu.cn/user/d630f0da8dcaa312d7ce5a52a93b0d06c96f3598/favorited
https://yuanzhuo.bnu.edu.cn/user/b8ce4d0eb5890e4e84ff235383ccf00eaaf7eee1/group
https://yuanzhuo.bnu.edu.cn/user/b8ba7fcf9c56cdd82d2df9a65a3fbd62c134c58a/following
https://yuanzhuo.bnu.edu.cn/user/c9b06a405d57fa50347610b9171e55ff27fab3bf/about
https://yuanzhuo.bnu.edu.cn/user/f0bf464ac3d6cb0783c5691b9ca3dd8355a34fee/learn
https://yuanzhuo.bnu.edu.cn/user/b6d4895ed68fdf98cb1cf185dfac75324f9908b7/favorited
https://yuanzhuo.bnu.edu.cn/user/a325c2e3468e02e0edc88b8792c4bb1f74ea1eee/group
https://yuanzhuo.bnu.edu.cn/user/b81bc1d5687488bb3966f04e12f3c4b076f27abe/following
https://yuanzhuo.bnu.edu.cn/user/ff2387c6de34b51bcffa90a292d710a0a46f4de2/about
https://yuanzhuo.bnu.edu.cn/user/a2a8d0f53feb2aa6e903b6464e4104304ab58179/learn
https://yuanzhuo.bnu.edu.cn/user/30af17566c6750d4a7407ccef9f120c64d5b15a9/favorited
https://yuanzhuo.bnu.edu.cn/user/ddad24431b357e86ba26ac2d58ea4faeb928c8b1/group
https://yuanzhuo.bnu.edu.cn/user/c7a47d8f0685653a7cdb0269bcf69ce80408fea5/following
https://yuanzhuo.bnu.edu.cn/user/b7fd18c0870de571c67705c0491a71d301a783c7/about
https://yuanzhuo.bnu.edu.cn/user/d41d816eca71f26ec71d444abfd05382efb4a8be/learn
https://yuanzhuo.bnu.edu.cn/user/f45584f039710e1775331edbead24b2a222ef3db/favorited
https://yuanzhuo.bnu.edu.cn/user/8153823cf4c97536d34db76f8fd84ecf7b2fd348/group
https://yuanzhuo.bnu.edu.cn/user/95305e719a5d0c22f33dc1aa52d9bf29ba90b1e9/following
https://yuanzhuo.bnu.edu.cn/user/1f09833cba01e798367e7bb7df348f1ffecb3e41/about
https://yuanzhuo.bnu.edu.cn/user/827d3840aecb428278a64b150043f6f90119eae5/learn
https://yuanzhuo.bnu.edu.cn/user/7af1678adc785f8572c8a6c4a237016d42107a09/favorited
https://yuanzhuo.bnu.edu.cn/user/d630f0da8dcaa312d7ce5a52a93b0d06c96f3598/group
https://yuanzhuo.bnu.edu.cn/user/b8ce4d0eb5890e4e84ff235383ccf00eaaf7eee1/following
https://yuanzhuo.bnu.edu.cn/user/b8ba7fcf9c56cdd82d2df9a65a3fbd62c134c58a/about
https://yuanzhuo.bnu.edu.cn/user/c9b06a405d57fa50347610b9171e55ff27fab3bf/learn
https://yuanzhuo.bnu.edu.cn/user/f0bf464ac3d6cb0783c5691b9ca3dd8355a34fee/favorited
https://yuanzhuo.bnu.edu.cn/user/b6d4895ed68fdf98cb1cf185dfac75324f9908b7/group
https://yuanzhuo.bnu.edu.cn/user/a325c2e3468e02e0edc88b8792c4bb1f74ea1eee/following
https://yuanzhuo.bnu.edu.cn/user/b81bc1d5687488bb3966f04e12f3c4b076f27abe/about
https://yuanzhuo.bnu.edu.cn/user/ff2387c6de34b51bcffa90a292d710a0a46f4de2/learn
https://yuanzhuo.bnu.edu.cn/user/a2a8d0f53feb2aa6e903b6464e4104304ab58179/favorited
https://yuanzhuo.bnu.edu.cn/user/30af17566c6750d4a7407ccef9f120c64d5b15a9/group
https://yuanzhuo.bnu.edu.cn/user/ddad24431b357e86ba26ac2d58ea4faeb928c8b1/following
https://yuanzhuo.bnu.edu.cn/user/c7a47d8f0685653a7cdb0269bcf69ce80408fea5/about
https://yuanzhuo.bnu.edu.cn/user/b7fd18c0870de571c67705c0491a71d301a783c7/learn
https://yuanzhuo.bnu.edu.cn/user/d41d816eca71f26ec71d444abfd05382efb4a8be/favorited
https://yuanzhuo.bnu.edu.cn/user/f45584f039710e1775331edbead24b2a222ef3db/group
https://yuanzhuo.bnu.edu.cn/user/8153823cf4c97536d34db76f8fd84ecf7b2fd348/following
https://yuanzhuo.bnu.edu.cn/user/95305e719a5d0c22f33dc1aa52d9bf29ba90b1e9/about
https://yuanzhuo.bnu.edu.cn/user/1f09833cba01e798367e7bb7df348f1ffecb3e41/learn
https://yuanzhuo.bnu.edu.cn/user/827d3840aecb428278a64b150043f6f90119eae5/favorited
https://yuanzhuo.bnu.edu.cn/user/7af1678adc785f8572c8a6c4a237016d42107a09/group
https://yuanzhuo.bnu.edu.cn/user/d630f0da8dcaa312d7ce5a52a93b0d06c96f3598/following
https://yuanzhuo.bnu.edu.cn/user/b8ce4d0eb5890e4e84ff235383ccf00eaaf7eee1/about
https://yuanzhuo.bnu.edu.cn/user/b8ba7fcf9c56cdd82d2df9a65a3fbd62c134c58a/learn
https://yuanzhuo.bnu.edu.cn/user/c9b06a405d57fa50347610b9171e55ff27fab3bf/favorited
https://yuanzhuo.bnu.edu.cn/user/f0bf464ac3d6cb0783c5691b9ca3dd8355a34fee/group
https://yuanzhuo.bnu.edu.cn/user/b6d4895ed68fdf98cb1cf185dfac75324f9908b7/following
https://yuanzhuo.bnu.edu.cn/user/a325c2e3468e02e0edc88b8792c4bb1f74ea1eee/about
https://yuanzhuo.bnu.edu.cn/user/b81bc1d5687488bb3966f04e12f3c4b076f27abe/learn
https://yuanzhuo.bnu.edu.cn/user/ff2387c6de34b51bcffa90a292d710a0a46f4de2/favorited
https://yuanzhuo.bnu.edu.cn/user/a2a8d0f53feb2aa6e903b6464e4104304ab58179/group
https://yuanzhuo.bnu.edu.cn/user/30af17566c6750d4a7407ccef9f120c64d5b15a9/following
https://yuanzhuo.bnu.edu.cn/user/ddad24431b357e86ba26ac2d58ea4faeb928c8b1/about
https://yuanzhuo.bnu.edu.cn/user/c7a47d8f0685653a7cdb0269bcf69ce80408fea5/learn
https://yuanzhuo.bnu.edu.cn/user/b7fd18c0870de571c67705c0491a71d301a783c7/favorited
https://yuanzhuo.bnu.edu.cn/user/d41d816eca71f26ec71d444abfd05382efb4a8be/group
https://yuanzhuo.bnu.edu.cn/user/f45584f039710e1775331edbead24b2a222ef3db/following
https://yuanzhuo.bnu.edu.cn/user/8153823cf4c97536d34db76f8fd84ecf7b2fd348
https://yuanzhuo.bnu.edu.cn/user/95305e719a5d0c22f33dc1aa52d9bf29ba90b1e9
https://yuanzhuo.bnu.edu.cn/user/1f09833cba01e798367e7bb7df348f1ffecb3e41
https://yuanzhuo.bnu.edu.cn/user/827d3840aecb428278a64b150043f6f90119eae5
https://yuanzhuo.bnu.edu.cn/user/7af1678adc785f8572c8a6c4a237016d42107a09
https://yuanzhuo.bnu.edu.cn/user/d630f0da8dcaa312d7ce5a52a93b0d06c96f3598
https://yuanzhuo.bnu.edu.cn/user/b8ce4d0eb5890e4e84ff235383ccf00eaaf7eee1
https://yuanzhuo.bnu.edu.cn/user/b8ba7fcf9c56cdd82d2df9a65a3fbd62c134c58a
https://yuanzhuo.bnu.edu.cn/user/c9b06a405d57fa50347610b9171e55ff27fab3bf
https://yuanzhuo.bnu.edu.cn/user/f0bf464ac3d6cb0783c5691b9ca3dd8355a34fee
https://yuanzhuo.bnu.edu.cn/user/b6d4895ed68fdf98cb1cf185dfac75324f9908b7
https://yuanzhuo.bnu.edu.cn/user/a325c2e3468e02e0edc88b8792c4bb1f74ea1eee
https://yuanzhuo.bnu.edu.cn/user/b81bc1d5687488bb3966f04e12f3c4b076f27abe
https://yuanzhuo.bnu.edu.cn/user/ff2387c6de34b51bcffa90a292d710a0a46f4de2
https://yuanzhuo.bnu.edu.cn/user/a2a8d0f53feb2aa6e903b6464e4104304ab58179
https://yuanzhuo.bnu.edu.cn/user/30af17566c6750d4a7407ccef9f120c64d5b15a9
https://yuanzhuo.bnu.edu.cn/user/ddad24431b357e86ba26ac2d58ea4faeb928c8b1
https://yuanzhuo.bnu.edu.cn/user/c7a47d8f0685653a7cdb0269bcf69ce80408fea5
https://yuanzhuo.bnu.edu.cn/user/b7fd18c0870de571c67705c0491a71d301a783c7
https://yuanzhuo.bnu.edu.cn/user/d41d816eca71f26ec71d444abfd05382efb4a8be
https://yuanzhuo.bnu.edu.cn/user/f45584f039710e1775331edbead24b2a222ef3db
https://www.720yuntu.com/author?pk=131982
https://www.720yuntu.com/author?pk=131983
https://www.720yuntu.com/tour/c9016279bfaf442d
https://www.720yuntu.com/tour/6edc57c0aab085fb
https://www.720yuntu.com/tour/3dc6889d045e9c34
https://www.720yuntu.com/tour/5d166a65b4e68941
https://www.720yuntu.com/tour/8c3e262a8b835376
https://www.720yuntu.com/tour/912b969915aa9ef8
https://www.720yuntu.com/tour/1fd09a827fc57e6b
https://www.720yuntu.com/tour/740e8de741ef8dea
https://www.720yuntu.com/tour/3bb1fbd7c8ee48ef
https://www.720yuntu.com/tour/f357d1ea0d8f90c3
https://www.720yuntu.com/tour/1154b5ecadc79f50
https://www.720yuntu.com/tour/f48ea964e60a2892
https://www.720yuntu.com/tour/f41b21f5cf2e7d4f
https://www.720yuntu.com/tour/ff69c052b0a5edb4
https://www.720yuntu.com/tour/6b6d766c00d5cd35
https://www.720yuntu.com/tour/e8b65383188204df
https://www.720yuntu.com/tour/63b9a32979ad1c69
https://www.720yuntu.com/tour/2694a24d2f1b9fa7
https://www.720yuntu.com/tour/2c9154b3f39940e4
https://www.720yuntu.com/tour/32e11252104cd0ca
https://www.720yuntu.com/tour/65a72f5a0d59b6fb
https://www.720yuntu.com/tour/3fc4cae551fd47fb
https://www.720yuntu.com/tour/7bcb7120bcba79b1
https://www.720yuntu.com/tour/d09c344289830976
https://www.720yuntu.com/tour/be64dabc9ac42525
https://www.720yuntu.com/tour/0ff03a1008e3e2a0
https://www.720yuntu.com/tour/1ffd7dd2a49194fc
https://www.720yuntu.com/tour/96a67d2d8eec4f4d
https://www.720yuntu.com/tour/683bee2336e86f8a
https://www.720yuntu.com/tour/0112f7fb733f48ec
https://www.720yuntu.com/tour/914e1a2bc91d791b
https://www.720yuntu.com/tour/2c1596e54e830f7e
https://www.720yuntu.com/tour/f4af52820b450895
https://www.720yuntu.com/tour/19c1be3e41fced85
https://www.720yuntu.com/tour/e65c78cbee8bd4b7
https://www.720yuntu.com/tour/e37dc9d69f1fd6bc
https://www.720yuntu.com/tour/7321511210993917
https://www.720yuntu.com/tour/e236f4a7b2ee6d46
https://www.720yuntu.com/tour/3fd743fbd09e3534
https://www.720yuntu.com/tour/5e957410546ee252
https://www.720yuntu.com/tour/2746c1e2e81a54b9
https://www.720yuntu.com/tour/ea97572d6f9946ce
https://www.720yuntu.com/tour/1f40139818cdddec
https://www.720yuntu.com/tour/a6316ed0b5e060fb
https://www.720yuntu.com/tour/9a08f48bd624a44e
https://www.720yuntu.com/tour/a45805766a21ddf0
https://www.720yuntu.com/tour/550ca5332547e04f
https://www.720yuntu.com/tour/4acb358047cbd66d
https://www.720yuntu.com/tour/c74ab0ca189856c3
https://www.720yuntu.com/tour/7388806e7c5a1ab8
https://www.720yuntu.com/tour/6824dbee79b17da9
https://www.720yuntu.com/tour/6188a69cda4a45af
https://www.720yuntu.com/tour/8680d83b9e6bd20e
https://www.720yuntu.com/tour/7593c369aa0722b5
https://www.720yuntu.com/tour/6eec000706d45d73
https://www.720yuntu.com/tour/2156c28911f81088
https://www.720yuntu.com/tour/e180f32ac095d219
https://www.720yuntu.com/tour/bfb2c2b59c4892d7
https://www.720yuntu.com/tour/ea9b54382bde2358
https://www.720yuntu.com/tour/bba73c325a4375a9
https://www.720yuntu.com/tour/b2a3475b6bfef20b
https://www.720yuntu.com/tour/3d05cda73e5a4030
https://www.720yuntu.com/tour/ced677a1882d6aa8
https://www.720yuntu.com/tour/ee90b26a0e1e898d
https://www.720yuntu.com/tour/ec078f280c71a946
https://www.720yuntu.com/tour/30ad8498dae627d2
https://www.720yuntu.com/tour/6338a881fd0110a0
https://www.720yuntu.com/tour/981d471899426a03
https://www.720yuntu.com/tour/bfb7716f130a2432
