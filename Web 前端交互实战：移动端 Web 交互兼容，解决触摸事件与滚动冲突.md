# Web 前端交互实战：移动端 Web 交互兼容，解决触摸事件与滚动冲突.md

## 前言

移动端H5页面的交互环境和PC浏览器完全不同。PC以鼠标事件`click`为主，而移动端底层是**触摸事件**。很多前端开发直接把PC端代码照搬至移动端，上线后会遇到一系列诡异问题：点击延迟、点击穿透、弹窗滚动穿透、拖拽卡顿、滑动和页面滚动打架、手势识别错乱。

这些问题并非代码语法错误，而是移动端浏览器触摸事件模型、浏览器默认行为带来的兼容性冲突。本文从移动端触摸事件底层原理入手，梳理高频兼容坑点，给出触摸事件、手势冲突、滚动穿透、点击穿透的完整解决方案，覆盖原生JS、框架通用实践，帮你稳定落地移动端Web交互。

## 一、移动端触摸事件基础：touch系列事件

移动端触摸操作，浏览器会触发`touch`系列事件，一次手指触摸生命周期包含：

1. `touchstart`：手指按下瞬间触发
2. `touchmove`：手指在屏幕滑动，持续高频触发
3. `touchend`：手指抬起
4. `touchcancel`：触摸中断（来电、页面滚动、弹窗弹出等，容易被忽略）

事件对象`TouchEvent`中，可以拿到触摸点信息：

- `touches`：当前屏幕上所有触摸点列表
- `targetTouches`：当前DOM元素上的触摸点
- `changedTouches`：本次事件新增/离开的触摸点

> 
> 经典知识点：移动端旧浏览器存在**300ms点击延迟**。历史原因是浏览器等待判断用户是否双击缩放。现代viewport设置`user-scalable=no`或`width=device-width`可消除该延迟。但仅靠viewport无法解决触摸与滚动冲突。

```
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
```

> 
> 重要提醒：不要混用`touchend`和`click`。同一个点击动作，会先后触发`touchend`、再触发`click`，容易造成事件执行两次，也就是**点击穿透**。

## 二、移动端最经典问题：点击穿透

### 现象

点击遮罩关闭弹窗，弹窗消失后，下方页面同一位置元素被触发点击。例如弹窗按钮在A标签上方，关闭弹窗后直接跳转链接。

### 产生原理

1. 手指抬起触发`touchend`，JS移除弹窗DOM；
2. 300ms后浏览器触发原生`click`事件；
3. 弹窗DOM已经不存在，click事件落到下层页面同坐标元素。

### 方案1：推荐方案 —— touchend + 阻止click

在`touchend`回调中使用`e.preventDefault()`阻止后续click触发，但要注意：**在touchend中preventDefault会禁止滚动**，不能直接全局使用。更稳妥做法：使用标记，在关闭弹窗场景延迟处理，或添加`pointer-events`。

### 方案2：简单兜底方案（快速落地）

弹窗关闭后，给底层页面短暂添加`pointer-events:none`，延迟几百毫秒恢复，屏蔽底层元素点击：

```
.prevent-click {
  pointer-events: none;
}
```

```
// 关闭弹窗时
document.body.classList.add('prevent-click');
setTimeout(() => {
  document.body.classList.remove('prevent-click');
}, 350);
```

### 方案3：使用pointer事件

现代浏览器支持`pointerdown/pointerup`，统一鼠标、触摸，天然规避touch和click混用问题，但低版本安卓webview需要降级。

> 
> 坑提醒：不要滥用`e.preventDefault()`在`touchstart`，会直接阻止页面滚动、缩放，页面卡死无法滑动。

## 三、滚动穿透（底层滚动）：移动端弹窗/抽屉高频Bug

### 现象

弹窗弹出，遮罩层显示，滑动弹窗内部滚动区域时，底层页面跟着滚动；或者滑动空白遮罩，页面背景跟着上下滚动。

### 原理

浏览器默认滚动行为，不会因为上层固定定位弹窗而阻止body滚动。

### 方案一：body锁定方案（常用）

弹窗打开，禁止body滚动；弹窗关闭恢复滚动。

```
.body-lock {
  overflow: hidden;
  height: 100%;
}
```

```
// 打开弹窗
function openPopup() {
  document.body.classList.add('body-lock');
}
// 关闭弹窗
function closePopup() {
  document.body.classList.remove('body-lock');
}
```

> 
> 缺陷：iOS部分webview中，`overflow:hidden`不能完全阻止滚动，手指在遮罩滑动依然能拉动页面，需要配合touch事件拦截。

### 方案二：touchmove拦截（兼容iOS）

监听遮罩`touchmove`事件，如果触摸目标是遮罩本身，阻止默认行为，禁止滚动。**弹窗内部滚动区域不阻止**，保证弹窗内容可滚动。

```
mask.addEventListener('touchmove', function(e){
  // 只有点击遮罩本身才阻止滚动，弹窗内容区域允许滚动
  if(e.target === mask){
    e.preventDefault();
  }
})
```

⚠️ 注意：不能直接全局阻止touchmove，会导致整个页面无法滚动。只在遮罩元素局部拦截。

## 四、触摸与滚动冲突：拖拽、侧滑、下拉刷新场景

开发移动端手势交互（侧滑菜单、拖拽排序、轮播滑动、下拉刷新），核心难点：**区分用户意图：是页面滚动，还是手势拖拽**。
用户手指按下后，浏览器无法第一时间判断用户想横向滑动还是纵向滚动。如果直接拦截touchmove，会影响正常页面纵向滚动。

### 通用判断思路

1. `touchstart`：记录起始坐标 `startX`、`startY`；
2. `touchmove`：实时计算偏移距离 `deltaX`、`deltaY`；
3. 判断滑动方向：横向位移大于纵向位移 → 判断为手势操作；纵向位移更大，则交给原生滚动，不拦截。

```
let startX = 0, startY = 0;
const slideWrap = document.querySelector('.slide-wrap');

slideWrap.addEventListener('touchstart', (e) => {
  const touch = e.changedTouches[0];
  startX = touch.clientX;
  startY = touch.clientY;
})

slideWrap.addEventListener('touchmove', (e) => {
  const touch = e.changedTouches[0];
  const deltaX = touch.clientX - startX;
  const deltaY = touch.clientY - startY;
  // 横向滑动为主，拦截默认滚动，执行自定义手势
  if(Math.abs(deltaX) > Math.abs(deltaY)){
    e.preventDefault();
    console.log('横向手势操作');
  }
})
```

> 
> 核心原则：**纵向滚动交给浏览器原生，横向手势才接管**，避免强行阻止页面滚动带来负面体验。

## 五、触摸事件开发高频坑汇总

1. touchcancel 被忽略
来电、弹窗弹出、滚动时会触发touchcancel。如果只监听touchstart/touchend，touchcancel发生时，状态不会重置，会出现拖拽卡住、手势锁无法释放。开发手势组件必须监听touchcancel，重置状态。

```
slideWrap.addEventListener('touchcancel', () => {
  // 重置手势状态
})
```

2. 触摸目标丢失
滚动时DOM位置变动，touch目标发生变化，`targetTouches`失效，优先使用`changedTouches`。
3. 低版本安卓webview兼容性差异
部分安卓内嵌webview，touch事件触发顺序异常、事件丢失，尽量简化touch回调，不要在touchmove中执行复杂计算，防止卡顿。
4. 手势冲突叠加
页面同时存在下拉刷新 + 轮播 + 侧滑菜单，多个touch事件互相干扰。建议手势组件内部增加状态锁：正在执行手势时，禁止触发其他手势。
5. 点击反馈缺失
移动端没有鼠标hover，点击缺少视觉反馈。可使用`-webkit-tap-highlight-color`控制点击高亮：

```
* {
  -webkit-tap-highlight-color: rgba(0,0,0,0);
}
```

按需设置，完全清除灰色点击蒙层。

## 六、框架项目的兼容注意事项

Vue/React项目开发移动端H5，同样会遇到触摸冲突：

1. 框架事件：`@touchstart`本质还是原生touch事件，坑点完全一致；
2. UI组件库（Vant、NutUI）底层已经封装滚动穿透、手势处理；但自定义弹窗、自定义拖拽组件依然需要手动处理；
3. 不要混用框架封装click和原生touch事件；
4. 页面销毁时，记得移除touch系列事件监听，防止内存泄漏。

## 七、移动端交互自测清单（上线前必测）

- iOS /安卓不同机型测试弹窗滚动穿透，滑动遮罩背景不会滚动
- 关闭弹窗，不存在点击穿透问题
- 横向手势（侧滑、轮播）不会阻止页面正常纵向滚动
- 触摸中断场景（来电、页面滚动），手势状态可以正常重置（touchcancel）
- 快速滑动、连续点击无事件重复触发
- 长页面滚动流畅，无卡顿
- 双指缩放行为符合预期，禁止缩放页面不可以缩放
- 弱网场景下，触摸交互不会卡死

## 八、移动端Web交互开发流程总结

1. 基础配置：设置正确viewport，消除300ms延迟；
2. 事件选型：手势交互使用touch事件，避免touch+click混用；
3. 冲突预判：区分页面原生滚动 和 自定义手势；通过坐标判断滑动方向；
4. 滚动穿透处理：body锁定 + 局部touchmove拦截，区分遮罩与内容区域；
5. 点击穿透处理：pointer-events 或者控制事件执行顺序；
6. 完善事件生命周期：touchstart / touchmove / touchend / touchcancel，做好状态重置；
7. 多机型测试：iOS Safari、安卓内置webview、微信浏览器。

## 结语

移动端Web交互的难点，不是实现手势动画，而是**协调浏览器原生行为与自定义交互逻辑**。PC端开发习惯直接监听click，不需要关心浏览器滚动行为；移动端浏览器自带一套触摸、滚动、点击的默认机制，一旦自定义交互和浏览器默认行为冲突，就会出现各种偶现Bug。

理解touch事件生命周期、点击穿透、滚动穿透的底层成因，在开发弹窗、抽屉、轮播、拖拽、侧滑组件时提前做好兼容处理，就能大幅度降低移动端H5交互bug。这套方案在原生JS和各大前端框架中都适用，是移动端Web交互开发的基础能力。

https://www.v-tianjin.com/user/9614/favorites
https://www.v-tianjin.com/user/8387/questions
https://www.v-tianjin.com/user/8529/follows
https://www.v-tianjin.com/user/2984/favorites
https://www.v-tianjin.com/user/7148/questions
https://www.v-tianjin.com/user/9998/follows
https://www.v-tianjin.com/user/6475/favorites
https://www.v-tianjin.com/user/33801/questions
https://www.v-tianjin.com/user/1828/follows
https://www.v-tianjin.com/user/8193/favorites
https://www.v-tianjin.com/user/3733/questions
https://www.v-tianjin.com/user/4951/follows
https://www.v-tianjin.com/user/9217/favorites
https://www.v-tianjin.com/user/30941/questions
https://www.v-tianjin.com/user/9855/follows
https://www.v-tianjin.com/user/9548/favorites
https://www.v-tianjin.com/user/1051/questions
https://www.v-tianjin.com/user/7799/follows
https://www.v-tianjin.com/user/7412/favorites
https://www.v-tianjin.com/user/5504/questions
https://www.v-tianjin.com/user/7652/follows
https://www.v-tianjin.com/user/7581/favorites
https://www.v-tianjin.com/user/19111/questions
https://www.v-tianjin.com/user/9981/follows
https://www.v-tianjin.com/user/4116/favorites
https://www.v-tianjin.com/user/3991/questions
https://www.v-tianjin.com/user/4015/follows
https://www.v-tianjin.com/user/2885/favorites
https://www.v-tianjin.com/user/3596/questions
https://www.v-tianjin.com/user/4287/follows
https://www.v-tianjin.com/user/8552/favorites
https://www.v-tianjin.com/user/5383/questions
https://www.v-tianjin.com/user/3831/follows
https://www.v-tianjin.com/user/9465/favorites
https://www.v-tianjin.com/user/6584/questions
https://www.v-tianjin.com/user/2531/follows
https://www.v-tianjin.com/user/5901/favorites
https://www.v-tianjin.com/user/1917/questions
https://www.v-tianjin.com/user/3272/follows
https://www.v-tianjin.com/user/6179/favorites
https://www.v-tianjin.com/user/2728/questions
https://www.v-tianjin.com/user/9076/follows
https://www.v-tianjin.com/user/2193/favorites
https://www.v-tianjin.com/user/9158/questions
https://www.v-tianjin.com/user/2118/follows
https://www.v-tianjin.com/user/5100/favorites
https://www.v-tianjin.com/user/4114/questions
https://www.v-tianjin.com/user/1770/follows
https://www.v-tianjin.com/user/9816/favorites
https://www.v-tianjin.com/user/5823/questions
https://www.v-tianjin.com/user/7031/follows
https://www.v-tianjin.com/user/2034/favorites
https://www.v-tianjin.com/user/3641/questions
https://www.v-tianjin.com/user/9154/follows
https://www.v-tianjin.com/user/4578/favorites
https://www.v-tianjin.com/user/3946/questions
https://www.v-tianjin.com/user/7171/follows
https://www.v-tianjin.com/user/3784/favorites
https://www.v-tianjin.com/user/5232/questions
https://www.v-tianjin.com/user/25801/follows
https://www.v-tianjin.com/user/90781/favorites
https://www.v-tianjin.com/user/6815/questions
https://www.v-tianjin.com/user/1719/follows
https://www.v-tianjin.com/user/6150/favorites
https://www.v-tianjin.com/user/6771/questions
https://www.v-tianjin.com/user/5826/follows
https://www.v-tianjin.com/user/9423/favorites
https://www.v-tianjin.com/user/2790/questions
https://www.v-tianjin.com/user/9991/follows
https://www.v-tianjin.com/user/9892/favorites
https://www.v-tianjin.com/user/9130/questions
https://www.v-tianjin.com/user/9225/follows
https://www.v-tianjin.com/user/8306/favorites
https://www.v-tianjin.com/user/1089/questions
https://www.v-tianjin.com/user/63121/follows
https://www.v-tianjin.com/user/5436/favorites
https://www.v-tianjin.com/user/5084/questions
https://www.v-tianjin.com/user/6268/follows
https://www.v-tianjin.com/user/7628/favorites
https://www.v-tianjin.com/user/8994/questions
https://www.v-tianjin.com/user/5310/follows
https://www.v-tianjin.com/user/9345/favorites
https://www.v-tianjin.com/user/1071/questions
https://www.v-tianjin.com/user/6617/follows
https://www.v-tianjin.com/user/4798/favorites
https://www.v-tianjin.com/user/7954/questions
https://www.v-tianjin.com/user/9862/follows
https://www.v-tianjin.com/user/7603/favorites
https://www.v-tianjin.com/user/7398/questions
https://www.v-tianjin.com/user/1200/follows
https://www.v-tianjin.com/user/3977/favorites
https://www.v-tianjin.com/user/8921/questions
https://www.v-tianjin.com/user/4530/follows
https://www.v-tianjin.com/user/8655/favorites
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

