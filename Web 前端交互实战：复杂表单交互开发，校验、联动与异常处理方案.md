# Web 前端交互实战：复杂表单交互开发，校验、联动与异常处理方案.md

## 前言

表单是Web产品最核心的交互载体之一。简单表单只需要输入框+提交按钮，而业务里的**复杂表单**往往包含多级联动、动态增删表单项、实时校验、异步校验、分支显示隐藏、网络异常兜底等能力。

很多开发者开发表单时，只实现基础提交逻辑，忽略交互细节：输入框失去焦点才校验、联动逻辑混乱、错误提示位置杂乱、重复提交、接口失败后表单状态卡死、动态新增表单项校验失效。当表单字段变多、联动关系复杂后，bug会集中爆发，用户填写体验急剧下降。

本文从复杂表单需求拆解入手，讲解**实时校验、字段联动、动态表单项、异步校验、异常兜底**全套落地方案，同时给出可运行原生JS示例，这套思路同样适用于Vue、React框架表单库（Element Plus、Ant Design等），帮你构建健壮、用户友好的复杂表单交互。

## 一、复杂表单需求拆解：先梳理字段关系，再写代码

复杂表单开发，最忌讳上来直接写输入框和校验函数。第一步是梳理字段之间的依赖关系。
拿到表单需求，梳理下面5类信息：

1. **字段基础规则**：必填、长度限制、格式校验（手机号、邮箱、数字）、自定义业务规则；区分**前端轻量校验**和**后端强校验**。
2. **校验触发时机**：输入时实时校验（`input`）、失焦校验（`blur`）、提交时全局校验；不同场景选择不同触发策略。
3. **字段联动规则**：A字段修改，B/C字段是否显示/隐藏、是否置灰、是否重置值、是否修改校验规则。
4. **动态表单项**：是否支持新增/删除一组字段（比如多联系人、多地址），每组独立校验。
5. **异常场景**：重复提交、网络超时、接口返回业务错误、后端返回字段级错误，如何映射到表单提示。

> 
> 设计原则：**校验分层，前端做体验，后端做最终数据校验；前端校验不能替代后端校验。**

### 校验时机选型参考

| 触发时机 | 使用场景 | 优缺点 |
| --- | --- | --- |
| input（实时输入） | 格式类校验：手机号、邮箱、字符长度 | 即时反馈，体验好；高频执行，复杂校验慎用 |
| blur（失去焦点） | 复杂自定义校验，异步校验 | 减少频繁校验，避免页面抖动 |
| submit（提交时全局校验） | 一次性兜底，检查所有必填项 | 适合用户一次性填完表单场景 |

## 二、表单状态建模：统一管理表单数据、错误信息、UI状态

复杂表单最大的坑：表单数据、错误提示、输入框禁用状态分散在DOM中，字段联动时不同步。
推荐思路：**单一数据源，状态驱动视图**，把表单的值、错误信息、加载状态统一维护在JS对象中，视图从状态读取。

表单状态至少包含三块：

1. `formData`：表单所有字段值；
2. `errors`：每个字段对应的错误文案，无错误为空字符串；
3. `uiState`：全局UI状态，提交loading、是否已经触发表单校验（用于控制是否展示错误）。

基础示例：

```
// 表单状态
const formState = {
  formData: {
    name: '',
    phone: '',
    type: '1', // 类型：1个人 2企业
    companyName: '' // 企业类型才显示
  },
  errors: {
    name: '',
    phone: '',
    companyName: ''
  },
  uiState: {
    submitLoading: false,
    touched: {} // 标记字段是否被触碰过，未触碰不展示错误
  }
}
```

`touched` 是提升体验很关键的状态：用户还没点击/输入过的字段，不展示红色错误，避免表单一打开就铺满报错信息。

## 三、表单校验方案：同步校验 + 异步校验

### 3.1 同步校验规则封装

把校验规则抽成独立的校验函数，每个字段配置规则数组，支持多条校验。

```
// 校验规则
const validators = {
  name: [
    val => {
      if(!val) return '姓名不能为空';
      if(val.length < 2) return '姓名至少2个字符';
      return '';
    }
  ],
  phone: [
    val => {
      if(!val) return '手机号不能为空';
      if(!/^1[3-9]\d{9}$/.test(val)) return '手机号格式错误';
      return '';
    }
  ],
  companyName: [
    val => {
      // 联动：只有type=企业时才校验
      if(formState.formData.type === '2' && !val) return '企业名称不能为空';
      return '';
    }
  ]
}

// 单个字段校验函数
function validateField(fieldName) {
  const value = formState.formData[fieldName];
  const rules = validators[fieldName];
  for(const rule of rules){
    const errMsg = rule(value);
    if(errMsg){
      formState.errors[fieldName] = errMsg;
      return false;
    }
  }
  formState.errors[fieldName] = '';
  return true;
}

// 全局表单校验（提交时执行）
function validateAllForm() {
  let pass = true;
  Object.keys(validators).forEach(key => {
    // 标记所有字段为已触碰，展示错误
    formState.uiState.touched[key] = true;
    if(!validateField(key)) pass = false;
  })
  return pass;
}
```

### 3.2 异步校验：后端查重、唯一值校验

常见场景：用户名、手机号查重。异步校验不能阻塞表单输入，需要处理竞态问题（连续输入，多个异步请求先后返回，结果错乱）。
解决方案：使用**请求标识+取消上一次请求**。

```
let asyncCheckAbort = null;
async function checkPhoneExist(phone) {
  if(asyncCheckAbort) asyncCheckAbort.abort();
  const controller = new AbortController();
  asyncCheckAbort = controller;
  // 模拟接口查重
  await new Promise(resolve => setTimeout(resolve, 600));
  // 模拟：手机号13800138000已存在
  if(phone === '13800138000'){
    return '该手机号已被注册';
  }
  return '';
}
```

> 
> 注意：异步校验推荐在`blur`时机触发，不要input实时调用，否则短时间大量请求。

## 四、字段联动交互开发：分支显示、置灰、重置字段

联动是复杂表单的核心难点。联动类型分为：

1. **显隐联动**：选择企业类型，才展示企业名称输入框；
2. **禁用联动**：勾选协议后，提交按钮才启用；
3. **值联动**：选择省，下拉列表自动加载对应城市；
4. **规则联动**：切换选项，字段校验规则动态变化。

### 实战：单选框联动显隐企业名称

```
<div class="form-item">
  <label>类型</label>
  <label><input type="radio" name="type" value="1" checked>个人</label>
  <label><input type="radio" name="type" value="2">企业</label>
</div>
<div class="form-item" id="companyWrap">
  <label>企业名称</label>
  <input type="text" name="companyName">
  <span class="error-text"></span>
</div>
```

监听type字段变化，触发联动：

```
function handleTypeChange(newVal) {
  formState.formData.type = newVal;
  // 联动：切换类型，重置企业名称的值和错误信息
  formState.formData.companyName = '';
  formState.errors.companyName = '';
  // 控制DOM显隐
  const companyWrap = document.querySelector('#companyWrap');
  companyWrap.style.display = newVal === '2' ? 'block' : 'none';
}
```

联动开发避坑：**字段切换隐藏时，建议清空字段值与错误信息**，否则隐藏字段残留的值会参与表单提交，产生脏数据。

### 动态增减表单项（数组表单）

例如添加多个联系人，数组类型表单：

```
formState.formData.contactList = [
  {name:'', phone:''}
];
// 新增一行
function addContact(){
  formState.formData.contactList.push({name:'', phone:''});
}
// 删除一行
function delContact(index){
  formState.formData.contactList.splice(index,1);
}
```

数组表单校验要点：循环校验数组每一项；删除条目时同步删除对应错误信息，防止错误提示错乱。

## 五、提交交互：锁状态、防重复提交、异常处理

表单提交环节是异常高发区，需要一套完整交互流程：

1. 点击提交按钮 → 执行全局前端校验；校验不通过，自动滚动到第一个错误字段；
2. 校验通过 → 开启提交loading锁，禁用提交按钮，禁止重复点击；
3. 发起接口请求；
4. 分支处理：成功 / 业务错误 / 网络异常 / 请求超时；
5. 请求结束，释放loading锁。

```
async function submitForm() {
  if(formState.uiState.submitLoading) return;
  // 全局校验
  if(!validateAllForm()){
    alert('请检查表单填写错误');
    return;
  }
  // 上锁
  formState.uiState.submitLoading = true;
  const submitBtn = document.querySelector('#submitBtn');
  submitBtn.disabled = true;
  submitBtn.textContent = '提交中...';

  try {
    // 模拟提交接口
    await new Promise((resolve,reject)=>{
      setTimeout(()=>{
        // 模拟业务错误，返回字段级错误
        // reject({code:1001, field:'phone', msg:'手机号在系统中已存在'});
        resolve(true);
      },1000);
    })
    alert('表单提交成功');
  } catch(err){
    // 分支异常处理
    if(err?.field){
      // 后端返回字段维度错误，映射到表单errors
      formState.errors[err.field] = err.msg;
    }else{
      alert(err.message || '网络异常，请稍后重试');
    }
  } finally {
    // 解锁，无论成功失败都恢复状态
    formState.uiState.submitLoading = false;
    submitBtn.disabled = false;
    submitBtn.textContent = '提交';
  }
}
```

### 异常分类处理策略

1. **网络异常（断网）**：提示用户检查网络，保留用户已经填写的表单数据，不要清空；
2. **请求超时**：给出超时提示，允许用户重试；
3. **后端字段级错误**：后端返回指定字段报错信息，前端把错误文案绑定到对应输入框，而不是笼统弹窗；
4. **业务权限错误**：提示并引导跳转登录页。

> 
> 重要：表单提交失败，**不要清空用户输入内容**，这是非常影响用户体验的坑。

## 六、交互细节优化与无障碍处理

1. **错误提示UI交互**
错误文案紧跟输入框；错误输入框增加红色边框；使用`aria-invalid="true"`，屏幕阅读器识别字段错误；

```
<input aria-invalid="true">
```

2. **滚动定位**
全局校验失败时，自动滚动到第一个错误表单项，减少用户查找成本。
3. **键盘交互**
支持Tab切换输入框，Enter提交；长表单支持快捷键。
4. **保存草稿**
复杂长表单建议增加本地缓存`localStorage`，用户意外关闭页面，再次打开可以恢复填写内容。

## 七、高频踩坑汇总

1. ❌ 联动切换时，没有清空隐藏字段的值，脏数据提交后端；
2. ❌ 异步查重没有处理请求竞态，旧请求覆盖新结果；
3. ❌ 表单一渲染就展示红色报错，用户还未输入；
4. ❌ 提交时不做loading锁，快速多次点击重复提交；
5. ❌ 后端返回字段错误，只用全局弹窗提示，无法定位是哪一项填错；
6. ❌ 动态新增表单项，新增条目没有绑定校验规则；
7. ❌ 表单校验只做前端校验，没有后端校验兜底。

## 八、复杂表单开发通用流程总结

1. 需求梳理：字段、校验规则、联动关系、动态表单项；
2. 状态建模：formData、errors、touched、uiLoading；
3. 封装校验函数：同步规则 + 异步校验，处理竞态；
4. 实现联动逻辑：字段变更触发显隐、禁用、重置；
5. 编写提交逻辑：全局校验、提交锁、异常分支处理；
6. 交互优化：错误提示、滚动定位、本地草稿、无障碍；
7. 边界测试：空值、超长文本、快速切换联动选项、弱网重试。

## 结语

复杂表单交互开发，难点不在于写校验正则，而在于**管理字段依赖关系、处理各种边界和异常场景**。一份高质量表单，用户填写过程中能得到及时清晰的反馈，切换选项时联动逻辑稳定，提交时不会重复请求，网络出错时填写内容不会丢失。

这套“状态驱动+分层校验+联动响应+多分支异常处理”方案，原生JS、Vue、React项目都可以复用。框架表单库（vee-validate、react-hook-form）底层设计思路也是如此，理解底层交互逻辑，遇到框架表单复杂联动场景时，更容易排查问题。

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
