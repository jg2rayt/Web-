# Web前端交互实战：前端交互调试方法论，定位卡顿、点击失效问题.md
## 前言
在前端交互开发中，我们经常遇到两类棘手问题：**点击失效、交互无响应**，或是**页面卡顿、动画掉帧、操作延迟**。很多时候问题不是一眼就能定位：点击没反应，分不清是事件没绑定、元素被遮挡、事件冒泡阻止，还是 JS 主线程阻塞；页面卡顿，不知道是 DOM 频繁重绘、大量同步计算、内存持续上涨，还是第三方脚本抢占资源。

不少开发者调试时习惯靠 `console.log` 打日志，靠猜问题，效率很低。本文分享一套系统化的前端交互调试方法论，从问题现象分类、浏览器工具排查流程、常见根因、复现与稳定定位方案，再到线上问题捕获手段，覆盖**点击失效**和**交互卡顿**两大场景，配套可直接上手的调试操作，不局限框架，原生JS、Vue、React项目全部适用。

> 适用场景：本地开发调试、测试反馈偶现交互bug、线上环境复现卡顿/点击失效；
> 核心目标：建立标准化排查链路，减少盲目试错，快速定位交互类问题根因。

## 一、先做问题分类：区分两大交互故障类型
拿到bug反馈第一步，不要直接打开代码，先根据现象归类，不同类别对应的排查工具完全不一样。
### 1. 交互响应类：点击失效、触发异常
现象：点击按钮/元素无反应；偶尔点击才生效；双击才能触发；点击区域错位；移动端点击延迟、点击穿透。
根因方向：事件绑定异常、事件冒泡/捕获、元素遮挡、元素不存在、事件被阻止、触摸事件冲突、CSS 遮挡、元素z-index层级问题。

### 2. 性能卡顿类：交互延迟、动画掉帧、滚动卡顿
现象：点击后等待很久才响应；下拉、弹窗动画卡顿；滚动页面掉帧；多次操作后页面越来越卡，长时间使用后交互直接卡死。
根因方向：主线程阻塞、频繁重排重绘、大量DOM操作、内存泄漏、定时器/事件高频触发、大数据渲染、第三方脚本占用。

> 关键判断小技巧：打开开发者工具，切换到Console面板，点击元素。
> - 如果点击时报JS报错：优先看报错堆栈，属于代码异常；
> - 无报错但点击无效：属于事件/渲染/层级问题；
> - 无报错，点击有延迟：主线程性能问题。

## 二、点击失效问题：完整调试流程与工具实操
点击失效是交互最高频bug，我们按**从外到内**的顺序排查：DOM可视层 → 事件层 → JS逻辑层。

### 步骤1：检查元素本身，确认点击目标是否为预期DOM
打开Chrome DevTools，使用左上角**元素选择器（箭头图标）**，点击页面失效区域。
1. 看选中元素：是不是你要绑定事件的元素？
   - 若选中的是遮罩、上层div：**元素被遮挡（z-index问题）**，上层元素盖住按钮，点击事件被上层捕获，按钮自然点击无效。
2. 查看元素样式面板：
   - `pointer-events: none`：该元素会直接忽略所有鼠标/触摸事件，这是高频坑；
   - `visibility:hidden` / `display:none`：元素不可见，无法点击；
   - 元素宽高为0：DOM存在，但没有可点击区域。

### 步骤2：使用Event Listeners面板，查看事件绑定情况
选中目标DOM，切换到Elements面板右侧 **Event Listeners**：
- 查看`click`事件是否存在；
- 查看事件绑定的目标：确认事件是绑定在当前元素，还是委托在父级；
- 勾选`Ancestors`，查看父元素是否注册事件，是否存在`event.stopPropagation()`阻止冒泡。

> 常见场景：事件委托写的判断逻辑错误，点击子元素无法匹配，导致回调不执行；或者父元素阻止冒泡，子元素click事件无法向上传递。

### 步骤3：捕获事件执行流程，断点调试
两种断点方式：
1. **事件断点（Event breakpoint）**
Sources面板 → Event Listener breakpoints → Mouse → 勾选`click`。
页面点击目标元素，JS会自动断点在点击事件触发的代码位置，一步步单步调试，看回调有没有进入，在哪里中断。
2. **DOM断点**
如果元素是动态渲染（接口返回后生成），不确定元素何时被移除/修改：
Elements面板，右键目标元素 → Break on → subtree modifications / attribute modifications。
元素被删除、属性变化时自动断下，排查动态渲染后事件丢失。

### 步骤4：排查event相关代码
断点过程重点检查：
- `event.preventDefault()`、`event.stopPropagation()`、`event.stopImmediatePropagation()`，是否误阻止事件；
- 异步渲染：接口请求完成后才渲染DOM，但事件绑定写在接口请求前，DOM还不存在，事件绑定失败；
- 重复销毁/重建：组件销毁没有解绑事件，或者重建后事件绑定错乱；
- 移动端特有：触摸事件冲突，`touchstart`阻止默认行为，导致click不触发，出现点击失效。

### 点击失效常见根因清单
1. 上层元素z-index更高，遮挡目标元素；
2. CSS `pointer-events: none`；
3. DOM动态生成，事件绑定时机过早；
4. 事件冒泡被stopPropagation阻断；
5. 事件委托判断条件错误；
6. 元素在点击瞬间被移除（弹窗、列表快速刷新）；
7. 移动端touch事件和click冲突，点击穿透；
8. 元素宽高为0，点击区域不存在。

## 三、交互卡顿问题：调试方法论，定位主线程瓶颈
交互卡顿本质：**用户交互触发的任务，阻塞浏览器主线程**。浏览器主线程同时负责：JS执行、DOM样式计算、布局、绘制。一旦任务执行时间过长，用户操作得不到及时响应，就会出现延迟、掉帧。
目标指标：单次交互任务耗时 **<50ms**；流畅动画要求一帧 <16ms（60帧）。

### 步骤1：Performance性能录制，全链路追踪（核心工具）
1. 打开DevTools → Performance；
2. 点击录制按钮，**复现卡顿操作**（点击按钮、打开弹窗、滚动页面）；
3. 停止录制，分析火焰图：
- 查看Main主线程长条：长条越长，阻塞越严重；
- 任务标红：长任务（Long Task，执行超过50ms），就是交互卡顿元凶；
- 点击长任务，查看堆栈，定位到对应的JS代码文件和行数。

火焰图几个关键色块含义：
- JS（黄色）：JS脚本执行、函数调用；
- Recalculate Style（紫色）：样式重计算；
- Layout（蓝色）：重排（布局）；
- Paint（绿色）：重绘。

> 典型问题：循环中频繁读取DOM布局属性（offsetTop、clientWidth），紧接着修改DOM样式，触发强制同步布局，大量Layout任务，页面点击/滚动卡顿。

### 步骤2：排查内存泄漏：多次操作后越来越卡
现象：第一次操作流畅，反复打开关闭弹窗、切换列表后，页面越来越卡，最终交互卡死。
使用Memory面板：
1. 拍摄堆快照Heap snapshot，查看对象数量；
2. 多次执行交互操作，对比快照：如果DOM对象、事件处理函数持续增长，没有被GC回收，就是内存泄漏。
> 最常见：组件销毁没有解绑window/scroll/document事件、定时器没有清除、闭包持有DOM引用。

### 步骤3：Rendering面板，查看重绘区域
DevTools → More tools → Rendering
- 勾选`Paint flashing`：页面重绘区域闪烁绿色；
- 交互时大面积持续闪烁绿色，代表每次操作都触发全局重绘，严重消耗性能。
优化方向：使用`will-change`、`transform`/`opacity`做动画，这两个属性触发合成层，不触发重排重绘。

### 步骤4：Lighthouse辅助定位综合交互性能
Lighthouse可以抓取交互指标：INP（交互下一次绘制延迟），INP差，代表用户点击、触摸交互响应慢，直接反映页面交互体验。

### 卡顿高频根因清单
1. JS长任务：同步循环处理大量数据、大列表遍历、复杂计算阻塞主线程；
2. 强制同步布局：循环读写DOM布局属性，反复触发Layout；
3. 高频事件：scroll、resize、mousemove没有防抖节流；
4. 内存泄漏：事件、定时器未解绑，DOM引用无法释放；
5. 动画使用top/left/margin，频繁触发重排；
6. 一次性渲染大量DOM节点；
7. 第三方埋点、广告、统计脚本占用主线程。

## 四、偶现交互Bug的调试难点与解决方案
最难调试的不是必现bug，而是**偶现**：偶尔点击失效，偶尔卡顿，本地很难复现。
1. **稳定复现：记录触发路径**
记录操作顺序、网络环境（弱网）、设备、浏览器版本。很多偶现bug和异步时序有关：接口返回顺序不确定，竞态条件。
> 弱网调试：Network面板限制网络速度，模拟弱网，复现异步时序问题。

2. **日志埋点，捕获线上交互事件**
线上无法打开DevTools，提前埋交互日志：
记录点击触发、事件回调开始/结束时间、元素信息、JS报错，上报到监控平台。重点记录：
- 点击触发时间；
- 回调执行耗时；
- 是否发生JS异常；
- 当前页面DOM关键状态。

3. **录制用户会话（会话回放）**
线上会话回放工具，可以录制用户真实操作、DOM变化，复现用户端偶现交互问题，不用本地复现。

4. **断点条件调试**
对于特定数据才触发的bug，使用条件断点：Sources面板，断点右键Edit breakpoint，填写条件表达式，只有条件成立才暂停代码，避免大量无效断点。

## 五、调试避坑：新手容易踩的调试误区
1. 只靠console.log调试
console.log会带来时序偏差，异步场景下日志打印顺序不一定等于真实执行顺序；断点、Performance录制才是可靠手段。
2. 只看JS报错，忽略渲染层问题
点击失效不一定是JS报错，很多是CSS层级、pointer-events、DOM布局问题，控制台无任何报错，很容易漏掉。
3. 录制Performance时，打开很多插件
浏览器扩展程序会污染性能数据，录制性能时建议无痕模式，关闭插件。
4. 混淆“点击事件”和“触摸事件”
PC端正常，移动端偶现失效：只绑定click，没有处理touch事件，存在300ms延迟或触摸冲突。
5. 忽略异步竞态
连续多次点击，多个异步请求并发，返回顺序错乱，导致状态异常。解决方案：请求防抖、锁状态，请求期间禁用按钮。

## 六、标准化交互问题排查流程图（可直接用于团队）
1. 收集bug现象：PC/移动端、浏览器版本、必现/偶现、操作步骤；
2. 现象归类：点击失效 / 交互卡顿；
3. 点击失效：元素检查 → Event Listeners查看事件绑定 → 事件断点调试 → 排查冒泡/阻止事件；
4. 卡顿问题：Performance录制，定位长任务 → Rendering查看重绘 → Memory检查内存泄漏；
5. 定位根因，编写最小复现demo；
6. 修复代码，复测，补充单元测试或e2e交互用例；
7. 复盘：同类问题提前增加防护（状态锁、事件销毁、防抖节流）。

## 七、交互问题前置预防：减少调试成本
调试是事后补救，更好的方案是开发阶段规避：
1. 交互组件统一增加状态锁：异步请求执行中，按钮置灰，防止重复点击；
2. 所有全局事件、定时器，配套销毁逻辑；
3. 动画优先使用transform、opacity，减少重排；
4. 高频交互事件（scroll、input）默认增加防抖节流；
5. 复杂交互，开发阶段就录制Performance验证INP；
6. 线上增加交互监控，捕获点击异常、长任务告警。

## 结语
前端交互调试不是靠经验猜测，而是一套可落地的标准化方法论。**点击失效优先查DOM和事件链路，卡顿优先抓主线程长任务**。熟练使用Performance、Event断点、Memory、Rendering这几个核心工具，可以快速定位绝大多数交互疑难bug。

很多交互问题，代码语法本身没有错误，而是事件管理、浏览器渲染原理、异步时序带来的隐性问题。掌握这套调试思路，不管是原生JS项目还是框架项目，面对卡顿、点击失效类问题，都可以有条不紊定位根因，大幅缩短bug排查耗时。

---
https://www.lediaocha.com/r/5owgry
https://www.lediaocha.com/r/xor1pq
https://www.lediaocha.com/r/pw6r5o
https://www.lediaocha.com/r/mpmvx5
https://www.lediaocha.com/r/oxov1m
https://www.lediaocha.com/r/97lqzo
https://www.lediaocha.com/r/2gpxz8
https://www.lediaocha.com/r/gp5nw0
https://www.lediaocha.com/r/vx186k
https://www.lediaocha.com/r/z98pk4
https://www.lediaocha.com/r/4wmknr
https://www.lediaocha.com/r/nqw4g9
https://www.lediaocha.com/r/5owgqy
https://www.lediaocha.com/r/xor1lq
https://www.lediaocha.com/r/pw6rvo
https://www.lediaocha.com/r/mpmvk5
https://www.lediaocha.com/r/pw6r2x
https://www.lediaocha.com/r/mpmv69
https://www.lediaocha.com/r/oxovlq
https://www.lediaocha.com/r/97lq5e
https://www.lediaocha.com/r/2gpx5k
https://www.lediaocha.com/r/gp5nrk
https://www.lediaocha.com/r/vx18p5
https://www.lediaocha.com/r/z98poo
https://www.lediaocha.com/r/4wmk5y
https://www.lediaocha.com/r/nqw49p
https://www.lediaocha.com/r/5owg56
https://www.lediaocha.com/r/xor1mk
https://www.lediaocha.com/r/pw6rnx
https://www.lediaocha.com/r/mpmvz9
https://www.lediaocha.com/r/oxovnq
https://www.lediaocha.com/r/97lq4e
https://www.lediaocha.com/r/2gpx4k
https://www.lediaocha.com/r/gp5n2k
https://www.lediaocha.com/r/vx18n5
https://www.lediaocha.com/r/z98pno
https://www.lediaocha.com/r/4wmk4y
https://www.lediaocha.com/r/nqw4np
https://www.lediaocha.com/r/5owg46
https://www.lediaocha.com/r/xor1nk
https://www.lediaocha.com/r/pw6rqx
https://www.lediaocha.com/r/mpmvn9
https://www.lediaocha.com/r/oxoveq
https://www.lediaocha.com/r/97lqye
https://www.lediaocha.com/r/2gpxyk
https://www.lediaocha.com/r/gp5nek
https://www.lediaocha.com/r/vx18o5
https://www.lediaocha.com/r/z98p2o
https://www.lediaocha.com/r/4wmkyy
https://www.lediaocha.com/r/nqw4ep
https://www.lediaocha.com/r/5owgy6
https://www.lediaocha.com/r/xor19k
https://www.lediaocha.com/r/pw6rzx
https://www.lediaocha.com/r/mpmvq9
https://www.lediaocha.com/r/oxovrq
https://www.lediaocha.com/r/97lqge
https://www.lediaocha.com/r/2gpxwk
https://www.lediaocha.com/r/gp5n6k
https://www.lediaocha.com/r/vx18w5
https://www.lediaocha.com/r/z98plo
https://www.lediaocha.com/r/4wmk6y
https://www.lediaocha.com/r/nqw4vp
https://www.lediaocha.com/r/5owg96
https://www.lediaocha.com/r/xor16k
https://www.lediaocha.com/r/pw6rmx
https://www.lediaocha.com/r/mpmve9
https://www.lediaocha.com/r/pw6rm8
https://www.lediaocha.com/r/mpmvel
https://www.lediaocha.com/r/oxov0y
https://www.lediaocha.com/r/97lq0w
https://www.lediaocha.com/r/2gpxvr
https://www.lediaocha.com/r/gp5n1r
https://www.lediaocha.com/r/vx182o
https://www.lediaocha.com/r/z98pvv
https://www.lediaocha.com/r/4wmkzo
https://www.lediaocha.com/r/nqw4p7
https://www.lediaocha.com/r/5owgwx
https://www.lediaocha.com/r/xor1r7
https://www.lediaocha.com/r/pw6r68
https://www.lediaocha.com/r/mpmvml
https://www.lediaocha.com/r/oxovoy
https://www.lediaocha.com/r/97lqlw
https://www.lediaocha.com/r/2gpxpr
https://www.lediaocha.com/r/gp5n5r
https://www.lediaocha.com/r/vx181o
https://www.lediaocha.com/r/z98p8v
https://www.lediaocha.com/r/4wmkmo
https://www.lediaocha.com/r/nqw4w7
https://www.lediaocha.com/r/5owg6x
https://www.lediaocha.com/r/xor1v7
https://www.lediaocha.com/r/pw6ro8
https://www.lediaocha.com/r/mpmv0l
https://www.lediaocha.com/r/oxovwy
https://www.lediaocha.com/r/97lqkw
https://www.lediaocha.com/r/2gpxmr
https://www.lediaocha.com/r/gp5n8r
https://www.lediaocha.com/r/vx18go
https://www.lediaocha.com/r/z98pqv
https://www.lediaocha.com/r/4wmkoo
https://www.lediaocha.com/r/nqw4m7
https://www.lediaocha.com/r/5owg1x
https://www.lediaocha.com/r/xor187
https://www.lediaocha.com/r/pw6rl8
https://www.lediaocha.com/r/mpmvol
https://www.lediaocha.com/r/oxov9y
https://www.lediaocha.com/r/97lq8w
https://www.lediaocha.com/r/2gpxqr
https://www.lediaocha.com/r/gp5nyr
https://www.lediaocha.com/r/vx18ro
https://www.lediaocha.com/r/z98pev
https://www.lediaocha.com/r/4wmkgo
https://www.lediaocha.com/r/nqw467
https://www.lediaocha.com/r/5owg2x
https://www.lediaocha.com/r/xor1k7
https://www.lediaocha.com/r/pw6r08
https://www.lediaocha.com/r/mpmv5l
https://www.lediaocha.com/r/pw6r0y
https://www.lediaocha.com/r/mpmv58
https://www.lediaocha.com/r/oxovp5
https://www.lediaocha.com/r/97lqv5
https://www.lediaocha.com/r/2gpx6y
https://www.lediaocha.com/r/gp5nz1
https://www.lediaocha.com/r/vx18lg
https://www.lediaocha.com/r/z98p11
https://www.lediaocha.com/r/4wmkv7
https://www.lediaocha.com/r/nqw4rx
https://www.lediaocha.com/r/5owgzn
https://www.lediaocha.com/r/xor1g5
https://www.lediaocha.com/r/pw6rey
https://www.lediaocha.com/r/mpmv18
https://www.lediaocha.com/r/oxov85
https://www.lediaocha.com/r/97lqx5
https://www.lediaocha.com/r/2gpx2y
https://www.lediaocha.com/r/gp5nx1
https://www.lediaocha.com/r/vx189g
https://www.lediaocha.com/r/z98pz1
https://www.lediaocha.com/r/4wm077
https://www.lediaocha.com/r/nqwy0x
https://www.lediaocha.com/r/5owmxn
https://www.lediaocha.com/r/xorxy5
https://www.lediaocha.com/r/pw6yxy
https://www.lediaocha.com/r/mpmy78
https://www.lediaocha.com/r/oxoym5
https://www.lediaocha.com/r/97l9m5
https://www.lediaocha.com/r/2gpk0y
https://www.lediaocha.com/r/gp5oq1
https://www.lediaocha.com/r/vx1k7g
https://www.lediaocha.com/r/z98r01
https://www.lediaocha.com/r/4wm0w7
https://www.lediaocha.com/r/nqwyqx
https://www.lediaocha.com/r/5owmon
https://www.lediaocha.com/r/xorxo5
https://www.lediaocha.com/r/pw6ywy
https://www.lediaocha.com/r/mpmyp8
https://www.lediaocha.com/r/oxoyx5
https://www.lediaocha.com/r/97l975
https://www.lediaocha.com/r/2gpkgy
https://www.lediaocha.com/r/gp5op1
https://www.lediaocha.com/r/vx1kxg
https://www.lediaocha.com/r/z98r91
https://www.lediaocha.com/r/4wm0e7
https://www.lediaocha.com/r/nqwyxx
https://www.lediaocha.com/r/5owmen
https://www.lediaocha.com/r/qo9q7v
https://www.lediaocha.com/r/0nek76
https://www.lediaocha.com/r/wwv8yl
https://www.lediaocha.com/r/0nek74
https://www.lediaocha.com/r/wwv8yn
https://www.lediaocha.com/r/66ow8l
https://www.lediaocha.com/r/ln0x90
https://www.lediaocha.com/r/kgp5om
https://www.lediaocha.com/r/1pnk29
https://www.lediaocha.com/r/r6lyr6
https://www.lediaocha.com/r/8v96nn
https://www.lediaocha.com/r/e85mgq
https://www.lediaocha.com/r/ypz8m5
https://www.lediaocha.com/r/7p6omw
https://www.lediaocha.com/r/qo9qr0
https://www.lediaocha.com/r/0nek24
https://www.lediaocha.com/r/wwv8pn
https://www.lediaocha.com/r/66ow0l
https://www.lediaocha.com/r/ln0x60
https://www.lediaocha.com/r/kgp5rm
https://www.lediaocha.com/r/1pnkg9
https://www.lediaocha.com/r/r6lyq6
https://www.lediaocha.com/r/8v968n
https://www.lediaocha.com/r/e85m4q
https://www.lediaocha.com/r/ypz8y5
https://www.lediaocha.com/r/7p6o9w
https://www.lediaocha.com/r/qo9q40
https://www.lediaocha.com/r/0nek14
https://www.lediaocha.com/r/wwv87n
https://www.lediaocha.com/r/66ow7l
https://www.lediaocha.com/r/ln0xq0
https://www.lediaocha.com/r/kgp54m
https://www.lediaocha.com/r/1pnky9
https://www.lediaocha.com/r/r6ly16
https://www.lediaocha.com/r/8v96ln
https://www.lediaocha.com/r/e85mqq
https://www.lediaocha.com/r/ypz8o5
https://www.lediaocha.com/r/7p6ovw
https://www.lediaocha.com/r/qo9q10
https://www.lediaocha.com/r/0neky4
https://www.lediaocha.com/r/wwv8mn
https://www.lediaocha.com/r/66owel
https://www.lediaocha.com/r/ln0x80
https://www.lediaocha.com/r/kgp52m
https://www.lediaocha.com/r/1pnke9
https://www.lediaocha.com/r/r6lyz6
https://www.lediaocha.com/r/8v96xn
https://www.lediaocha.com/r/e85mxq
https://www.lediaocha.com/r/ypz8q5
https://www.lediaocha.com/r/7p6oxw
https://www.lediaocha.com/r/qo9qg0
https://www.lediaocha.com/r/0nekv4
https://www.lediaocha.com/r/wwv8gn
https://www.lediaocha.com/r/0nekv0
https://www.lediaocha.com/r/wwv8gv
https://www.lediaocha.com/r/66owgv
https://www.lediaocha.com/r/ln0x1k
https://www.lediaocha.com/r/kgp5xg
https://www.lediaocha.com/r/1pnkxg
https://www.lediaocha.com/r/r6lyv1
https://www.lediaocha.com/r/8v96ee
https://www.lediaocha.com/r/e85mzo
https://www.lediaocha.com/r/ypz85k
https://www.lediaocha.com/r/7p6o1z
https://www.lediaocha.com/r/qo9qvn
https://www.lediaocha.com/r/0nekx0
https://www.lediaocha.com/r/wwv8xv
https://www.lediaocha.com/r/66owxv
https://www.lediaocha.com/r/ln0xvk
https://www.lediaocha.com/r/kgp55g
https://www.lediaocha.com/r/1pnkkg
https://www.lediaocha.com/r/r6lyy1
https://www.lediaocha.com/r/8v966e
https://www.lediaocha.com/r/e85mmo
https://www.lediaocha.com/r/ypz88k
https://www.lediaocha.com/r/7p6ooz
https://www.lediaocha.com/r/qo9qqn
https://www.lediaocha.com/r/0nekk0
https://www.lediaocha.com/r/wwv88v
https://www.lediaocha.com/r/66owwv
https://www.lediaocha.com/r/ln0xxk
https://www.lediaocha.com/r/kgp50g
https://www.lediaocha.com/r/1pnkqg
https://www.lediaocha.com/r/r6ly21
https://www.lediaocha.com/r/8v96oe
https://www.lediaocha.com/r/e85moo
https://www.lediaocha.com/r/ypz8ek
https://www.lediaocha.com/r/7p6owz
https://www.lediaocha.com/r/qo9qln
https://www.lediaocha.com/r/0nek60
https://www.lediaocha.com/r/wwv8ev
https://www.lediaocha.com/r/66owmv
https://www.lediaocha.com/r/ln0xmk
https://www.lediaocha.com/r/kgp5zg
https://www.lediaocha.com/r/1pnk6g
https://www.lediaocha.com/r/r6lye1
https://www.lediaocha.com/r/8v96me
https://www.lediaocha.com/r/e85mlo
https://www.lediaocha.com/r/ypz87k
https://www.lediaocha.com/r/7p6o0z
https://www.lediaocha.com/r/qo9qzn
https://www.lediaocha.com/r/0nekq0
https://www.lediaocha.com/r/wwv84v
https://www.lediaocha.com/r/0nekq9
https://www.lediaocha.com/r/wwv842
https://www.lediaocha.com/r/66ow26
https://www.lediaocha.com/r/ln0xl6
https://www.lediaocha.com/r/kgp592
https://www.lediaocha.com/r/1pnkwx
https://www.lediaocha.com/r/r6lym2
https://www.lediaocha.com/r/8v96gg
https://www.lediaocha.com/r/e85mp0
https://www.lediaocha.com/r/ypz8kn
https://www.lediaocha.com/r/7p6ok2
https://www.lediaocha.com/r/qo9q09
https://www.lediaocha.com/r/0nekm9
https://www.lediaocha.com/r/wwv8l2
https://www.lediaocha.com/r/66owr6
https://www.lediaocha.com/r/ln0x56
https://www.lediaocha.com/r/kgp512
https://www.lediaocha.com/r/1pnkrx
https://www.lediaocha.com/r/r6ly52
https://www.lediaocha.com/r/8v96rg
https://www.lediaocha.com/r/e85m60
https://www.lediaocha.com/r/ypz80n
https://www.lediaocha.com/r/7p6o72
https://www.lediaocha.com/r/qo9q59
https://www.lediaocha.com/r/0nek89
https://www.lediaocha.com/r/wwv852
https://www.lediaocha.com/r/66owz6
https://www.lediaocha.com/r/ln0x26
https://www.lediaocha.com/r/kgp5q2
https://www.lediaocha.com/r/1pnk4x
https://www.lediaocha.com/r/r6ly02
https://www.lediaocha.com/r/8v967g
https://www.lediaocha.com/r/e85m00
