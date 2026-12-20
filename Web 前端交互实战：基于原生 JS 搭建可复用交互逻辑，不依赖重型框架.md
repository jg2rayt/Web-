# Web 前端交互实战：基于原生 JS 搭建可复用交互逻辑，不依赖重型框架.md

## 前言

当下很多前端项目习惯直接引入 Vue、React 等框架快速开发交互组件，框架确实提升业务迭代速度，但也带来额外成本：打包体积增大、框架版本升级维护、学习门槛，在简单活动页、H5 营销页、轻量后台模块、嵌入式页面场景下，引入重型框架属于“杀鸡用牛刀”。

很多开发者写原生 JS 交互时，容易写出大量耦合 DOM、全局变量满天飞的代码：事件绑定散在页面各处、组件状态和 DOM 写死在一起、销毁逻辑缺失，页面多次渲染后出现重复事件监听、内存泄漏，代码只能在当前页面一次性使用，无法复用。

本篇实战目标：**使用原生 JavaScript + CSS，不依赖任何重型前端框架，封装一套可复用的交互逻辑**。核心思路是把「状态、DOM 操作、事件、销毁方法」封装在独立模块，实现组件实例化、隔离作用域、可配置、可销毁，适用于弹窗、下拉菜单、Tab 切换、轮播、表单校验这类通用交互组件。

> 
> 适用场景：静态官网、移动端H5、嵌入第三方的小页面、低代码自定义组件、简单多页面项目；
> 不适用：超大型单页应用、状态极度复杂的企业级后台。

## 一、原生JS可复用交互模块的设计原则

想要脱离框架依然能写出健壮可复用交互逻辑，先定下4条编码规范，规避原生开发最常见的坑：

1. **实例隔离，拒绝全局污染**
不要把变量挂在window上。每个交互组件生成独立实例，实例拥有自己的DOM引用、状态、配置，多个实例互不干扰。
2. **数据与DOM分离，状态驱动视图**
模仿框架核心思想：**优先修改状态，状态变更后更新页面DOM**，而不是直接操作DOM来记录状态。不要靠DOM的class或者文本去判断当前状态。
3. **事件自主管理，提供销毁接口**
实例创建时绑定事件，销毁时移除事件监听，清除定时器。防止页面元素删除后，事件还在内存中，造成内存泄漏。
4. **配置项可覆盖，预留钩子函数**
内置默认参数，业务使用时支持自定义配置（动画时长、文案、回调），提供打开/关闭/切换成功等生命周期钩子，方便业务扩展。

## 二、基础封装范式：以弹窗组件为例完整实现

弹窗是前端最常用交互组件，我们基于上面原则封装原生JS弹窗，可实例化、支持回调、可销毁。

### 2.1 基础类结构

采用ES6 Class实现组件封装，Class天然适合实例管理。

```
class Modal {
  // 构造函数：接收挂载节点 + 用户配置
  constructor(container, options = {}) {
    // 挂载容器
    this.container = document.querySelector(container);
    // 默认配置，用户传入配置覆盖默认配置
    this.options = {
      title: '提示',
      content: '',
      maskClose: true, // 点击遮罩关闭弹窗
      duration: 250,
      onOpen: () => {}, // 打开钩子
      onClose: () => {}, // 关闭钩子
      ...options
    };
    // 组件内部状态（数据驱动）
    this.state = {
      visible: false
    };
    // DOM缓存，一次性查询DOM，避免反复querySelector
    this.el = null;
    this.maskEl = null;
    // 绑定this，保证事件回调内部this指向实例
    this.handleMaskClick = this.handleMaskClick.bind(this);
  }

  // 创建DOM结构
  createDom() {
    const html = `
      <div class="modal-mask" style="opacity:0;transition:opacity ${this.options.duration}ms ease;">
        <div class="modal-box">
          <div class="modal-header">${this.options.title}</div>
          <div class="modal-body">${this.options.content}</div>
          <button class="modal-close">关闭</button>
        </div>
      </div>
    `;
    const wrap = document.createElement('div');
    wrap.innerHTML = html;
    this.el = wrap.firstElementChild;
    this.maskEl = this.el;
    this.container.appendChild(this.el);

    // 绑定关闭按钮事件
    this.el.querySelector('.modal-close').addEventListener('click', () => this.close());
    // 遮罩点击事件
    if(this.options.maskClose) {
      this.maskEl.addEventListener('click', this.handleMaskClick);
    }
  }

  handleMaskClick(e) {
    if(e.target === this.maskEl) {
      this.close();
    }
  }

  // 打开弹窗，修改state，更新视图
  open() {
    if(this.state.visible) return;
    if(!this.el) this.createDom();
    this.state.visible = true;
    // 触发打开回调钩子
    this.options.onOpen();
    // 触发动画
    setTimeout(()=>{
      this.maskEl.style.opacity = 1;
    },0)
  }

  // 关闭弹窗
  close() {
    if(!this.state.visible) return;
    this.state.visible = false;
    this.maskEl.style.opacity = 0;
    setTimeout(()=>{
      this.options.onClose();
    }, this.options.duration)
  }

  // 销毁组件：移除DOM + 解绑事件，核心！防止内存泄漏
  destroy() {
    // 移除事件监听
    this.maskEl?.removeEventListener('click', this.handleMaskClick);
    // 删除DOM
    if(this.el && this.el.parentNode) {
      this.el.parentNode.removeChild(this.el);
    }
    // 清空引用
    this.el = null;
    this.maskEl = null;
  }
}
```

配套基础CSS，独立样式，可直接复用

```
.modal-mask {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.55);
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal-box {
  width: 420px;
  background: #fff;
  border-radius: 8px;
  padding: 20px;
}
.modal-header {
  font-size:18px;
  font-weight: bold;
  margin-bottom:12px;
}
.modal-close {
  margin-top:16px;
  padding:6px 16px;
  cursor:pointer;
}
```

### 2.2 业务页面调用示例

```
// 实例1
const tipModal = new Modal('#app',{
  title: '操作提示',
  content: '确定提交本次数据？',
  onOpen: () => {
    console.log('弹窗打开');
  },
  onClose: () => {
    console.log('弹窗关闭');
  }
});

// 按钮点击唤起弹窗
document.querySelector('#openBtn').addEventListener('click', ()=>{
  tipModal.open();
})

// 需要销毁时（页面卸载）
// tipModal.destroy();
```

可以同时创建多个Modal实例，互不干扰，完全不需要引入框架。

## 三、通用交互组件的提取思路（Tab、下拉、开关）

这套Class封装范式可以直接平移到其他交互组件：

1. Tab切换：state维护activeIndex，点击切换索引，根据索引更新激活项，提供onChange回调；
2. 下拉菜单：state控制展开状态，监听document点击做“点击外部关闭”，记得在destroy移除全局document事件；
3. 自定义开关：state保存checked布尔值，点击切换状态，触发change回调。

> 
> 重点提醒：全局事件（document、window的resize、click、scroll）是原生开发内存泄漏重灾区！
> ✅ 做法：组件挂载时addEventListener，destroy里removeEventListener
> ❌ 错误做法：直接`document.addEventListener`，页面销毁不解绑，事件一直存在。

示例：下拉组件外部点击关闭的事件管理片段

```
// 在构造函数绑定this
this.docClickHandler = this.docClickHandler.bind(this);

// 打开下拉时绑定
open(){
  this.state.show = true;
  document.addEventListener('click', this.docClickHandler)
}
// 外部点击关闭
docClickHandler(e){
  if(!this.el.contains(e.target)){
    this.close()
  }
}
// 关闭时解绑
close(){
  this.state.show = false;
  document.removeEventListener('click', this.docClickHandler)
}
```

## 四、原生可复用交互逻辑的状态管理方案

脱离框架，没有虚拟DOM，如何管理复杂交互状态？

- 简单组件：直接在实例`this.state`存放基础数据（布尔、索引）；
- 多联动复杂交互（多表单联动）：可以简易发布订阅模式，实现状态变更通知。

极简发布订阅（事件总线，原生JS，可嵌入项目）

```
class EventBus {
  constructor() {
    this.events = {};
  }
  on(name, fn) {
    if(!this.events[name]) this.events[name] = [];
    this.events[name].push(fn);
  }
  emit(name, ...args) {
    this.events[name]?.forEach(fn => fn(...args))
  }
  off(name, fn) {
    if(!this.events[name]) return;
    this.events[name] = this.events[name].filter(item => item !== fn)
  }
}
```

可以把EventBus挂载到组件实例，实现组件间通信，不需要框架的pinia/vuex。

## 五、开发避坑清单（原生JS交互高频问题）

1. **重复绑定事件**
每次open都addEventListener，多次打开后事件重复触发。解决方案：事件只在创建DOM绑定一次，不在open里重复绑定。
2. **忘记销毁全局监听**
scroll、resize、document点击、定时器setInterval，页面组件移除不解绑，内存持续上涨，SPA页面尤为明显。所有定时器要存到实例属性，destroy中clearTimeout/clearInterval。

```
// 示例存储定时器
this.timer = setTimeout(()=>{},1000);
// destroy中清除
clearTimeout(this.timer);
```

3. **硬编码DOM选择器**
不要在组件内部写死`document.querySelector('.xxx')`，允许外部传入挂载容器，组件不要强依赖页面固定DOM结构。
4. **直接操作DOM判断状态**
不要写 `if(this.el.classList.contains('open'))` 判断是否打开；优先使用this.state.visible，class只作为视图表现，状态源保存在JS。
5. **缺少防抖节流**
滚动、resize、输入框实时搜索交互，原生JS高频触发，一定要自己手写防抖节流，无框架可用原生工具函数。

```
function debounce(fn, delay = 200) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(()=>fn.apply(this, args), delay)
  }
}
```

6. 样式污染
组件CSS尽量使用class命名空间，如`.modal-xxx`，防止和页面其他样式冲突；如果需要更强隔离，可使用Shadow DOM，适合高度隔离的原生组件。

## 六、原生JS组件 vs 重型框架组件：取舍对比

| 维度 | 原生JS封装组件 | React/Vue组件 |
| --- | --- | --- |
| 打包体积 | 极小，无运行时开销 | 框架本体+运行时，体积更大 |
| 上手成本 | 需要掌握DOM、事件、内存管理 | 框架语法、生命周期、hooks |
| 适用场景 | 轻页面、H5、嵌入页面、独立小组件 | 大型SPA，复杂状态业务 |
| 复用能力 | 合理封装后跨页面复用 | 同框架项目复用，跨框架无法直接使用 |
| 维护难点 | 手动管理事件、销毁、内存泄漏 | 框架自动管理DOM，减少原生DOM坑 |

**选型建议**：
页面交互不复杂、页面数量不多、追求加载速度，优先原生封装交互组件；
多页面大量组件联动、状态流转复杂，再考虑引入框架。

## 七、落地开发完整流程

1. 需求分析：明确交互组件功能、状态、回调事件；
2. 设计状态：梳理组件所有内部状态（显示隐藏、激活索引、选中值）；
3. 编写Class类，定义constructor、state、配置项；
4. DOM渲染：createDom方法生成DOM，缓存DOM引用；
5. 事件绑定：统一管理事件，保存事件处理函数用于解绑；
6. 编写方法：open/close/change等业务方法，修改state驱动视图；
7. 实现destroy销毁函数：清除事件、定时器、移除DOM；
8. 编写CSS，命名空间隔离样式；
9. 多实例测试：同时创建多个实例，验证实例隔离；
10. 内存检测：Chrome DevTools Memory面板检测销毁后内存是否释放。

## 结语

很多人误以为脱离框架就只能写“一次性、耦合严重”的原生代码。实际上，**框架的核心思想（状态驱动、组件隔离、生命周期）完全可以用原生JS落地**。

这套不依赖重型框架的交互逻辑，适合轻量页面快速开发，组件打包后体积极小，加载速度快，没有框架版本升级的负担。它同样支持实例复用、生命周期回调、多实例隔离，唯一要求是开发者手动管好事件、定时器和销毁逻辑，规避内存泄漏问题。

在项目中把弹窗、Tab、下拉、开关这类通用交互组件，统一用原生JS封装成独立模块，后续H5、活动页可以直接复制复用，大幅减少重复开发成本。

---

https://www.v-tianjin.com/user/5296
https://www.v-tianjin.com/user/9614
https://www.v-tianjin.com/user/8387
https://www.v-tianjin.com/user/8529
https://www.v-tianjin.com/user/2984
https://www.v-tianjin.com/user/7148
https://www.v-tianjin.com/user/9998
https://www.v-tianjin.com/user/6475
https://www.v-tianjin.com/user/33801
https://www.v-tianjin.com/user/1828
https://www.v-tianjin.com/user/8193
https://www.v-tianjin.com/user/3733
https://www.v-tianjin.com/user/4951
https://www.v-tianjin.com/user/9217
https://www.v-tianjin.com/user/30941
https://www.v-tianjin.com/user/9855
https://www.v-tianjin.com/user/9548
https://www.v-tianjin.com/user/1051
https://www.v-tianjin.com/user/7799
https://www.v-tianjin.com/user/7412
https://www.v-tianjin.com/user/5504
https://www.v-tianjin.com/user/7652
https://www.v-tianjin.com/user/7581
https://www.v-tianjin.com/user/19111
https://www.v-tianjin.com/user/9981
https://www.v-tianjin.com/user/4116
https://www.v-tianjin.com/user/3991
https://www.v-tianjin.com/user/4015
https://www.v-tianjin.com/user/2885
https://www.v-tianjin.com/user/3596
https://www.v-tianjin.com/user/4287
https://www.v-tianjin.com/user/8552
https://www.v-tianjin.com/user/5383
https://www.v-tianjin.com/user/3831
https://www.v-tianjin.com/user/9465
https://www.v-tianjin.com/user/6584
https://www.v-tianjin.com/user/2531
https://www.v-tianjin.com/user/5901
https://www.v-tianjin.com/user/1917
https://www.v-tianjin.com/user/3272
https://www.v-tianjin.com/user/6179
https://www.v-tianjin.com/user/2728
https://www.v-tianjin.com/user/9076
https://www.v-tianjin.com/user/2193
https://www.v-tianjin.com/user/9158
https://www.v-tianjin.com/user/2118
https://www.v-tianjin.com/user/5100
https://www.v-tianjin.com/user/4114
https://www.v-tianjin.com/user/1770
https://www.v-tianjin.com/user/9816
https://www.v-tianjin.com/user/5823
https://www.v-tianjin.com/user/7031
https://www.v-tianjin.com/user/2034
https://www.v-tianjin.com/user/3641
https://www.v-tianjin.com/user/9154
https://www.v-tianjin.com/user/4578
https://www.v-tianjin.com/user/3946
https://www.v-tianjin.com/user/7171
https://www.v-tianjin.com/user/3784
https://www.v-tianjin.com/user/5232
https://www.v-tianjin.com/user/25801
https://www.v-tianjin.com/user/90781
https://www.v-tianjin.com/user/6815
https://www.v-tianjin.com/user/1719
https://www.v-tianjin.com/user/6150
https://www.v-tianjin.com/user/6771
https://www.v-tianjin.com/user/5826
https://www.v-tianjin.com/user/9423
https://www.v-tianjin.com/user/2790
https://www.v-tianjin.com/user/9991
https://www.v-tianjin.com/user/9892
https://www.v-tianjin.com/user/9130
https://www.v-tianjin.com/user/9225
https://www.v-tianjin.com/user/8306
https://www.v-tianjin.com/user/1089
https://www.v-tianjin.com/user/63121
https://www.v-tianjin.com/user/5436
https://www.v-tianjin.com/user/5084
https://www.v-tianjin.com/user/6268
https://www.v-tianjin.com/user/7628
https://www.v-tianjin.com/user/8994
https://www.v-tianjin.com/user/5310
https://www.v-tianjin.com/user/9345
https://www.v-tianjin.com/user/1071
https://www.v-tianjin.com/user/6617
https://www.v-tianjin.com/user/4798
https://www.v-tianjin.com/user/7954
https://www.v-tianjin.com/user/9862
https://www.v-tianjin.com/user/7603
https://www.v-tianjin.com/user/7398
https://www.v-tianjin.com/user/1200
https://www.v-tianjin.com/user/3977
https://www.v-tianjin.com/user/8921
https://www.v-tianjin.com/user/4530
https://www.v-tianjin.com/user/8655
https://www.v-tianjin.com/user/5296/questions
https://www.v-tianjin.com/user/9614/follows
https://www.v-tianjin.com/user/8387/favorites
https://www.v-tianjin.com/user/8529/questions
https://www.v-tianjin.com/user/2984/follows
https://www.v-tianjin.com/user/7148/favorites
https://www.v-tianjin.com/user/9998/questions
https://www.v-tianjin.com/user/6475/follows
https://www.v-tianjin.com/user/33801/favorites
https://www.v-tianjin.com/user/1828/questions
https://www.v-tianjin.com/user/8193/follows
https://www.v-tianjin.com/user/3733/favorites
https://www.v-tianjin.com/user/4951/questions
https://www.v-tianjin.com/user/9217/follows
https://www.v-tianjin.com/user/30941/favorites
https://www.v-tianjin.com/user/9855/questions
https://www.v-tianjin.com/user/9548/follows
https://www.v-tianjin.com/user/1051/favorites
https://www.v-tianjin.com/user/7799/questions
https://www.v-tianjin.com/user/7412/follows
https://www.v-tianjin.com/user/5504/favorites
https://www.v-tianjin.com/user/7652/questions
https://www.v-tianjin.com/user/7581/follows
https://www.v-tianjin.com/user/19111/favorites
https://www.v-tianjin.com/user/9981/questions
https://www.v-tianjin.com/user/4116/follows
https://www.v-tianjin.com/user/3991/favorites
https://www.v-tianjin.com/user/4015/questions
https://www.v-tianjin.com/user/2885/follows
https://www.v-tianjin.com/user/3596/favorites
https://www.v-tianjin.com/user/4287/questions
https://www.v-tianjin.com/user/8552/follows
https://www.v-tianjin.com/user/5383/favorites
https://www.v-tianjin.com/user/3831/questions
https://www.v-tianjin.com/user/9465/follows
https://www.v-tianjin.com/user/6584/favorites
https://www.v-tianjin.com/user/2531/questions
https://www.v-tianjin.com/user/5901/follows
https://www.v-tianjin.com/user/1917/favorites
https://www.v-tianjin.com/user/3272/questions
https://www.v-tianjin.com/user/6179/follows
https://www.v-tianjin.com/user/2728/favorites
https://www.v-tianjin.com/user/9076/questions
https://www.v-tianjin.com/user/2193/follows
https://www.v-tianjin.com/user/9158/favorites
https://www.v-tianjin.com/user/2118/questions
https://www.v-tianjin.com/user/5100/follows
https://www.v-tianjin.com/user/4114/favorites
https://www.v-tianjin.com/user/1770/questions
https://www.v-tianjin.com/user/9816/follows
https://www.v-tianjin.com/user/5823/favorites
https://www.v-tianjin.com/user/7031/questions
https://www.v-tianjin.com/user/2034/follows
https://www.v-tianjin.com/user/3641/favorites
https://www.v-tianjin.com/user/9154/questions
https://www.v-tianjin.com/user/4578/follows
https://www.v-tianjin.com/user/3946/favorites
https://www.v-tianjin.com/user/7171/questions
https://www.v-tianjin.com/user/3784/follows
https://www.v-tianjin.com/user/5232/favorites
https://www.v-tianjin.com/user/25801/questions
https://www.v-tianjin.com/user/90781/follows
https://www.v-tianjin.com/user/6815/favorites
https://www.v-tianjin.com/user/1719/questions
https://www.v-tianjin.com/user/6150/follows
https://www.v-tianjin.com/user/6771/favorites
https://www.v-tianjin.com/user/5826/questions
https://www.v-tianjin.com/user/9423/follows
https://www.v-tianjin.com/user/2790/favorites
https://www.v-tianjin.com/user/9991/questions
https://www.v-tianjin.com/user/9892/follows
https://www.v-tianjin.com/user/9130/favorites
https://www.v-tianjin.com/user/9225/questions
https://www.v-tianjin.com/user/8306/follows
https://www.v-tianjin.com/user/1089/favorites
https://www.v-tianjin.com/user/63121/questions
https://www.v-tianjin.com/user/5436/follows
https://www.v-tianjin.com/user/5084/favorites
https://www.v-tianjin.com/user/6268/questions
https://www.v-tianjin.com/user/7628/follows
https://www.v-tianjin.com/user/8994/favorites
https://www.v-tianjin.com/user/5310/questions
https://www.v-tianjin.com/user/9345/follows
https://www.v-tianjin.com/user/1071/favorites
https://www.v-tianjin.com/user/6617/questions
https://www.v-tianjin.com/user/4798/follows
https://www.v-tianjin.com/user/7954/favorites
https://www.v-tianjin.com/user/9862/questions
https://www.v-tianjin.com/user/7603/follows
https://www.v-tianjin.com/user/7398/favorites
https://www.v-tianjin.com/user/1200/questions
https://www.v-tianjin.com/user/3977/follows
https://www.v-tianjin.com/user/8921/favorites
https://www.v-tianjin.com/user/4530/questions
https://www.v-tianjin.com/user/8655/follows
https://www.v-tianjin.com/user/5296/favorites
https://www.v-tianjin.com/user/9614/questions
https://www.v-tianjin.com/user/8387/follows
https://www.v-tianjin.com/user/8529/favorites
https://www.v-tianjin.com/user/2984/questions
https://www.v-tianjin.com/user/7148/follows
https://www.v-tianjin.com/user/9998/favorites
https://www.v-tianjin.com/user/6475/questions
https://www.v-tianjin.com/user/33801/follows
https://www.v-tianjin.com/user/1828/favorites
https://www.v-tianjin.com/user/8193/questions
https://www.v-tianjin.com/user/3733/follows
https://www.v-tianjin.com/user/4951/favorites
https://www.v-tianjin.com/user/9217/questions
https://www.v-tianjin.com/user/30941/follows
https://www.v-tianjin.com/user/9855/favorites
https://www.v-tianjin.com/user/9548/questions
https://www.v-tianjin.com/user/1051/follows
https://www.v-tianjin.com/user/7799/favorites
https://www.v-tianjin.com/user/7412/questions
https://www.v-tianjin.com/user/5504/follows
https://www.v-tianjin.com/user/7652/favorites
https://www.v-tianjin.com/user/7581/questions
https://www.v-tianjin.com/user/19111/follows
https://www.v-tianjin.com/user/9981/favorites
https://www.v-tianjin.com/user/4116/questions
https://www.v-tianjin.com/user/3991/follows
https://www.v-tianjin.com/user/4015/favorites
https://www.v-tianjin.com/user/2885/questions
https://www.v-tianjin.com/user/3596/follows
https://www.v-tianjin.com/user/4287/favorites
https://www.v-tianjin.com/user/8552/questions
https://www.v-tianjin.com/user/5383/follows
https://www.v-tianjin.com/user/3831/favorites
https://www.v-tianjin.com/user/9465/questions
https://www.v-tianjin.com/user/6584/follows
https://www.v-tianjin.com/user/2531/favorites
https://www.v-tianjin.com/user/5901/questions
https://www.v-tianjin.com/user/1917/follows
https://www.v-tianjin.com/user/3272/favorites
https://www.v-tianjin.com/user/6179/questions
https://www.v-tianjin.com/user/2728/follows
https://www.v-tianjin.com/user/9076/favorites
https://www.v-tianjin.com/user/2193/questions
https://www.v-tianjin.com/user/9158/follows
https://www.v-tianjin.com/user/2118/favorites
https://www.v-tianjin.com/user/5100/questions
https://www.v-tianjin.com/user/4114/follows
https://www.v-tianjin.com/user/1770/favorites
https://www.v-tianjin.com/user/9816/questions
https://www.v-tianjin.com/user/5823/follows
https://www.v-tianjin.com/user/7031/favorites
https://www.v-tianjin.com/user/2034/questions
https://www.v-tianjin.com/user/3641/follows
https://www.v-tianjin.com/user/9154/favorites
https://www.v-tianjin.com/user/4578/questions
https://www.v-tianjin.com/user/3946/follows
https://www.v-tianjin.com/user/7171/favorites
https://www.v-tianjin.com/user/3784/questions
https://www.v-tianjin.com/user/5232/follows
https://www.v-tianjin.com/user/25801/favorites
https://www.v-tianjin.com/user/90781/questions
https://www.v-tianjin.com/user/6815/follows
https://www.v-tianjin.com/user/1719/favorites
https://www.v-tianjin.com/user/6150/questions
https://www.v-tianjin.com/user/6771/follows
https://www.v-tianjin.com/user/5826/favorites
https://www.v-tianjin.com/user/9423/questions
https://www.v-tianjin.com/user/2790/follows
https://www.v-tianjin.com/user/9991/favorites
https://www.v-tianjin.com/user/9892/questions
https://www.v-tianjin.com/user/9130/follows
https://www.v-tianjin.com/user/9225/favorites
https://www.v-tianjin.com/user/8306/questions
https://www.v-tianjin.com/user/1089/follows
https://www.v-tianjin.com/user/63121/favorites
https://www.v-tianjin.com/user/5436/questions
https://www.v-tianjin.com/user/5084/follows
https://www.v-tianjin.com/user/6268/favorites
https://www.v-tianjin.com/user/7628/questions
https://www.v-tianjin.com/user/8994/follows
https://www.v-tianjin.com/user/5310/favorites
https://www.v-tianjin.com/user/9345/questions
https://www.v-tianjin.com/user/1071/follows
https://www.v-tianjin.com/user/6617/favorites
https://www.v-tianjin.com/user/4798/questions
https://www.v-tianjin.com/user/7954/follows
https://www.v-tianjin.com/user/9862/favorites
https://www.v-tianjin.com/user/7603/questions
https://www.v-tianjin.com/user/7398/follows
https://www.v-tianjin.com/user/1200/favorites
https://www.v-tianjin.com/user/3977/questions
https://www.v-tianjin.com/user/8921/follows
https://www.v-tianjin.com/user/4530/favorites
https://www.v-tianjin.com/user/8655/questions
https://www.v-tianjin.com/user/5296/follows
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
