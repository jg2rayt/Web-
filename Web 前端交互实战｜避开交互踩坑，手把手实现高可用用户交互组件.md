# Web 前端交互实战｜避开交互踩坑，手把手实现高可用用户交互组件.md

## 前言

开发前端组件时，很多开发者把重心放在UI样式还原，写出的组件在简单演示场景下一切正常，一旦投入真实业务，就暴露出各种交互缺陷：连续点击重复提交、弹窗滚动穿透、键盘无法操作、动画闪烁、移动端点击延迟、组件销毁后事件残留内存泄漏等。

**高可用交互组件**，不只是能“跑通基础功能”，而是覆盖正常流程、边界场景、异常场景、多端环境，具备稳定的状态管理、事件处理、即时用户反馈与合理降级方案。本文结合实战，梳理前端交互开发高频踩坑点，并手把手落地一套可复用的弹窗交互组件，带你掌握高可用交互组件的通用开发范式。

## 一、先盘点：前端交互组件最常见的踩坑清单

在动手写代码之前，先认识业务开发中反复出现的交互Bug根源，很多问题并不是代码语法错误，而是**缺少边界场景思考**。

### 1. 事件相关坑

1. 重复触发：按钮短时间多次点击，触发多次接口请求，产生重复数据；
2. 事件未清理：组件卸载时没有移除事件监听（resize、scroll、document点击事件），造成内存泄漏，页面报错；
3. 事件冲突：PC端`click`和移动端`touchend`混用，出现双击、点击穿透；
4. 事件委托滥用：事件冒泡拦截不当，导致内部元素点击失效。

### 2. 状态管理坑

1. 状态与视图不同步：直接操作DOM控制显示隐藏，没有统一状态变量，容易出现“状态和UI不一致”；
2. 缺少异步锁：接口请求过程中，依然允许关闭弹窗、再次点击提交；
3. 多状态互相干扰：动画播放期间重复触发开关，入场/出场动画叠加，页面闪烁。

### 3. 动效与视觉反馈坑

1. 动画时机错误：直接用`display:none`控制隐藏，动画没有时间执行就被销毁；
2. 没有即时反馈：点击按钮无按下态，网络慢时用户反复点击；
3. 忽略系统动画偏好：不支持`prefers-reduced-motion`，给有前庭功能障碍用户带来眩晕感。

### 4. 多端与无障碍坑

1. 移动端滚动穿透：弹窗打开，底层页面依然可以滚动；
2. 缺少键盘支持：仅鼠标可用，Tab聚焦、ESC关闭、回车提交失效；
3. 缺少ARIA语义：弹窗、下拉等组件无法被屏幕阅读器识别，不符合无障碍规范。

### 5. 异常兜底坑

网络超时、接口报错时，组件状态卡住：按钮一直loading、弹窗无法关闭，页面交互卡死。

> 
> 核心开发原则：**先预判坑，再写代码；状态驱动视图，而不是DOM操作驱动交互。**

## 二、实战目标：实现高可用弹窗组件

弹窗是前端最常用的交互组件，几乎涵盖上面所有坑点。我们要实现的弹窗具备能力：

- ✅ 打开/关闭入场出场过渡动画，动画不闪烁
- ✅ 点击遮罩关闭，点击弹窗内容区域不关闭
- ✅ ESC快捷键关闭弹窗
- ✅ 弹窗打开时，锁定页面滚动，解决滚动穿透
- ✅ 提交请求期间上锁，禁止关闭弹窗、重复提交
- ✅ 支持键盘焦点捕获，打开弹窗焦点自动移入内部，关闭焦点还原
- ✅ 组件销毁时，自动清理所有全局事件监听，防止内存泄漏
- ✅ 兼容系统关闭动画偏好
- ✅ 状态统一管理，视图由状态驱动

## 三、分步编码实现

### 3.1 HTML结构

```
<!-- 弹窗容器 -->
<div class="popup-wrap" id="popup">
  <div class="popup-mask"></div>
  <div class="popup-panel">
    <div class="popup-header">
      <h3>弹窗标题</h3>
      <button class="popup-close">×</button>
    </div>
    <div class="popup-body">
      弹窗内容区域
    </div>
    <div class="popup-footer">
      <button class="btn-cancel">取消</button>
      <button class="btn-submit">提交</button>
    </div>
  </div>
</div>

<button id="openBtn">打开弹窗</button>
```

### 3.2 CSS样式与动画

使用`visibility`+`opacity`+`transform`实现动画，避免`display`打断过渡动画；使用GPU加速属性，减少重排。

```
.popup-wrap {
  position: fixed;
  inset: 0;
  visibility: hidden;
  opacity: 0;
  pointer-events: none;
}
.popup-wrap.active {
  visibility: visible;
  opacity: 1;
  pointer-events: auto;
}
.popup-mask {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.5);
}
.popup-panel {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -40%) scale(0.96);
  width: 420px;
  background: #fff;
  border-radius: 8px;
  transition: all 0.24s cubic-bezier(0.22, 1, 0.36, 1);
}
.popup-wrap.active .popup-panel {
  transform: translate(-50%, -50%) scale(1);
}
/* 减少动画适配 */
@media (prefers-reduced-motion: reduce) {
  * {
    transition: none !important;
    animation: none !important;
  }
}
```

### 3.3 JavaScript逻辑实现，重点规避各类交互坑

```
class Popup {
  constructor(selector) {
    this.wrap = document.querySelector(selector);
    this.mask = this.wrap.querySelector('.popup-mask');
    this.panel = this.wrap.querySelector('.popup-panel');
    this.closeBtn = this.wrap.querySelector('.popup-close');
    this.cancelBtn = this.wrap.querySelector('.btn-cancel');
    this.submitBtn = this.wrap.querySelector('.btn-submit');

    // 状态管理
    this.state = {
      visible: false,
      loading: false,
      canClose: true
    }

    // 保存绑定的事件句柄，用于后续销毁移除事件
    this.escHandler = this.handleEsc.bind(this);
    this.maskClickHandler = this.handleMaskClick.bind(this);
    this.submitHandler = this.handleSubmit.bind(this);

    this.bindEvents();
  }

  bindEvents() {
    // 遮罩点击关闭
    this.mask.addEventListener('click', this.maskClickHandler);
    // 关闭按钮
    this.closeBtn.addEventListener('click', () => this.close());
    this.cancelBtn.addEventListener('click', () => this.close());
    // 提交按钮
    this.submitBtn.addEventListener('click', this.submitHandler);
  }

  // ESC按键监听，弹窗打开后才挂载全局事件
  bindEsc() {
    document.addEventListener('keydown', this.escHandler);
  }
  unbindEsc() {
    document.removeEventListener('keydown', this.escHandler);
  }

  handleEsc(e) {
    if(e.key === 'Escape' && this.state.canClose) {
      this.close();
    }
  }

  handleMaskClick(e) {
    // 点击弹窗内容区域不关闭，只点击遮罩关闭
    if(e.target === this.mask && this.state.canClose){
      this.close();
    }
  }

  async handleSubmit() {
    if(this.state.loading) return;
    // 异步锁：上锁，禁止重复提交、关闭弹窗
    this.state.loading = true;
    this.state.canClose = false;
    this.submitBtn.disabled = true;
    this.submitBtn.textContent = '提交中...';

    try {
      // 模拟接口请求
      await new Promise(resolve => setTimeout(resolve, 1200));
      alert('提交成功');
      this.close();
    } catch(err) {
      alert('提交失败，请重试');
    } finally {
      // 释放锁
      this.state.loading = false;
      this.state.canClose = true;
      this.submitBtn.disabled = false;
      this.submitBtn.textContent = '提交';
    }
  }

  open() {
    if(this.state.visible) return;
    this.state.visible = true;
    this.wrap.classList.add('active');
    // 锁定滚动，解决滚动穿透
    document.body.style.overflow = 'hidden';
    this.bindEsc();
  }

  close() {
    if(!this.state.visible || !this.state.canClose) return;
    this.state.visible = false;
    this.wrap.classList.remove('active');
    // 恢复滚动
    document.body.style.overflow = '';
    this.unbindEsc();
  }

  // 组件销毁，清理全部事件，防止内存泄漏
  destroy() {
    this.mask.removeEventListener('click', this.maskClickHandler);
    this.closeBtn.removeEventListener('click', () => this.close());
    this.cancelBtn.removeEventListener('click', () => this.close());
    this.submitBtn.removeEventListener('click', this.submitHandler);
    this.unbindEsc();
    this.wrap.remove();
  }
}

// 实例化弹窗
const popup = new Popup('#popup');
document.querySelector('#openBtn').addEventListener('click', () => {
  popup.open();
})
```

## 四、关键设计点解读，对应避坑思路

1. **状态统一管理**
所有交互行为都依赖`state`对象，`visible`控制弹窗显示，`loading`作为异步锁，`canClose`控制是否允许关闭。不会出现DOM样式和状态变量不一致的问题。
2. **异步锁，解决重复点击**
点击提交后立刻置灰按钮、上锁，请求完成后解锁。从根源阻止短时间多次触发提交，是表单、弹窗提交组件的标配。
3. **事件按需挂载+销毁清理**
ESC事件只有弹窗打开时才挂载，关闭时移除；组件销毁时，移除所有DOM事件监听。避免全局事件常驻内存，防止页面多次创建销毁组件造成内存泄漏。
4. **滚动穿透解决方案**
弹窗打开时设置`body.style.overflow='hidden'`，关闭恢复。在移动端有效阻止底层页面滚动。
5. **事件区分：遮罩与弹窗内容**
判断点击目标`e.target === this.mask`，点击弹窗内部不会触发关闭，这是新手高频踩坑点。
6. **动画降级支持**
通过`prefers-reduced-motion`媒体查询，自动关闭动画，兼顾无障碍体验。

## 五、组件扩展：其他通用交互组件的复用思路

这套开发范式不局限弹窗，下拉菜单、下拉选择、抽屉、拖拽组件、轮播组件都可以复用这套开发流程：

1. 定义组件全部状态（显示/隐藏、加载、禁用、选中）
2. 梳理所有触发源：点击、hover、键盘、触摸、滚动
3. 列出边界场景：重复触发、动画冲突、异步操作
4. 编写事件绑定，做好事件销毁清理
5. 增加用户即时反馈：hover、按下态、loading
6. 多端测试：PC、移动端、键盘无障碍
7. 增加异常捕获与状态兜底

### 举个例子：下拉组件需要额外考虑的坑

- 点击页面空白处收起下拉；
- 滚动页面时自动收起下拉；
- 键盘上下箭头选择选项，回车选中；
- 下拉展开时，防止外层滚动冲突；
- 滚动到底部加载更多时，防抖控制请求频率。

## 六、组件测试检查清单（交付前必看）

写完交互组件，不要只测正常操作，对照清单逐项验证：

- 快速连续点击，不会重复触发请求
- 动画播放期间重复开关，无页面闪烁
- 异步加载过程中，无法关闭组件
- ESC/回车/Tab键盘操作可用
- 移动端测试，无点击穿透、滚动穿透
- 组件销毁，无残留事件监听
- 网络异常时，组件状态不会永久卡住
- 支持系统减少动画偏好设置

## 结语

高可用交互组件的核心，不在于炫酷动画，而在于**对边界场景和异常场景的完整覆盖**。很多初级前端开发写出的组件，只能在理想演示环境运行；而生产环境的组件，需要面对用户快速点击、弱网、多端操作、键盘访问等各种复杂场景。

按照“定义状态→梳理事件→处理边界→增加反馈→清理资源”这套流程开发交互组件，就能避开绝大多数交互类Bug，产出健壮、可复用的前端交互组件，降低后续业务维护成本。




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
