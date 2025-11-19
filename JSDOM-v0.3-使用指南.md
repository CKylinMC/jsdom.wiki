> 使用 AI 生成

> 运行环境：纯原生浏览器，无打包器依赖。通过下方代码引入后即可全局使用。

```html
<script src="jsdom.js"></script>
```

## 目录

- [快速开始与核心概念](#快速开始与核心概念)
- [响应式基础 API](#响应式基础-api)
- [DOM 构建与基础操作](#dom-构建与基础操作)
- [作用域样式 (scopedcss)](#作用域样式-scopedcss)
- [DOMTree 状态机制](#domtree-状态机制)
- [响应式内容与函数渲染](#响应式内容与函数渲染)
- [条件与可见性](#条件与可见性)
- [列表渲染](#列表渲染)
- [表单与双向绑定](#表单与双向绑定)
- [组件系统](#组件系统)
- [组件内状态](#组件内状态)
- [状态对比：DOMTree 与组件](#状态对比domtree-与组件)
- [生命周期](#生命周期)
- [html 模板字面量](#html-模板字面量)
- [工具与便捷 API](#工具与便捷-api)
- [综合示例：Modal](#综合示例modal)
- [API 速查](#api-速查)

---

## 快速开始与核心概念

引入脚本后，全局可用：`h`（DOM 构建器）、`html`（模板字面量）、`_`/`reactive`（创建响应式）、`computed`、`effect`、`component`、`when`、`each`、`q`/`qall` 等。

```html
<script src="jsdom.js"></script>
<script>
    const count = _(0);
    const doubleCount = computed(() => count.value * 2);

    h.body.replaceChilds(
        h.div(
            h.h2("Hello JSDOM"),
            h.p("Count: ", count),              // 直接插入响应式
            h.p("Double: ", doubleCount),       // 直接插入计算属性
            h.p(() => `State: ${count.value > 0 ? 'pos' : 'zero'}`), // 函数式渲染
            h.button({ onclick: () => count.value++ }, "+"),
            h.button({ onclick: () => count.value = 0 }, "Reset")
        )
    );
</script>
```

核心理念：

---

## 响应式基础 API

### Reactive 与快捷 `_()`

- 创建：`const v = _(initial) // 或 reactive(initial)`
- 读取：`v.value`（读取时会被依赖收集）
- 写入：`v.value = next`；或 `v.set(next)`；或 `v.update(fn)`
- 订阅：`const stop = v.subscribe(cb)` 返回取消函数

```js
const name = _("World");
effect(() => {
    console.log("hello,", name.value);
});
name.value = "JSDOM"; // 触发 effect 重新运行
```

### Computed 计算属性

- 创建：`const c = computed(() => expr)`
- 只读：尝试 `c.value = ...` 会抛错（只读保障）
- 自动追踪依赖的 Reactive/Computed，任一变动将重新计算

```js
const count = _(1);
const doubleCount = computed(() => count.value * 2);
// doubleCount.value 会随 count.value 自动更新
```

### effect 副作用

- 用法：`const stop = effect(() => { /* 读取响应式，自动收集 */ })`
- 行为：每次依赖变动会重新执行；返回的 `stop()` 可取消订阅

```js
const n = _(0);
const stop = effect(() => {
    console.log("n:", n.value);
});
n.value++; // 触发日志
stop();    // 停止后不再触发
```

### watch 侦听

支持侦听：一个源（Reactive/Computed/函数/值）、数组源、`immediate` 立即触发、`deep` 深度比较（JSON 克隆）。

```js
// 单源
watch(_(1), (newVal, oldVal) => {
    console.log("changed", { newVal, oldVal });
}, { immediate: true });

// 多源
const a = _(1), b = _(2);
watch([a, b], (vals, oldVals) => {
    console.log(vals, oldVals);
});

// 侦听 getter（函数返回读取的响应式值集合）
watch(() => a.value + b.value, (sum) => {
    console.log("sum:", sum);
});
```

---

## DOM 构建与基础操作

### `h(tag, ...args)` 与标签糖

- 直接调用：`h('div', props?, ...children?)`
- 语法糖：`h.div(...)`、`h.span(...)`、`h.button(...)` 等内置常见标签快捷函数

### DOMTree 基础方法

- 插入与替换：`append(...children)`、`replaceChilds(...children)`、`appendTo(parent)`、`mountChilds(...children)`
- 文本与 HTML：`text(str|Reactive)`、`html(innerHTML)`
- 样式：`css({ ... })`、`cssText(text, append=false)`
- 属性与事件：`props({ ... })`、`set(name,val)`、`get(name)`、`on(event, handler)`、`off(event, handler)`
- 类名：`setClass(...classes)`、`addClass(...names)`、`removeClass(...names)`、`toggleClass(...names)`
- 常用访问器：`dom`（原生元素）、`style`、`classList`、`id`、`innerHTML`、`innerText`、`textContent`、`children`

```js
h.div({ id: "box", style:{ padding:"8px" } },
    h.h3("Box"),
    h.p("A paragraph")
).css({ background: "#f5f5f5" })
 .appendTo(document.body);
```

`append/replaceChilds` 的 `children` 支持：字符串、数字、`DOMTree`、原生 `HTMLElement`、`Reactive/Computed`、函数（详见下一节）。

---

## 作用域样式 (scopedcss)

为某个 `DOMTree` 节点声明仅在其内部生效的样式。库会为每个实例分配一个形如 `.jsd-xxxx` 的作用域类，并将选择器自动加前缀；样式以 `<style data-jsdom-scoped>` 插入在该节点内。

### 用法

- `DOMTree#scopedcss(definition)`：将定义的 CSS 作用于当前节点作用域。
  - `definition` 可为：
    - 对象：`{ '.sel': { color: 'red' }, '@media (...)': { '.sel': { ... } }, '@keyframes name': { ... } }`
    - 字符串：原始 CSS 文本
    - 函数：返回对象或字符串；以当前节点为 `this`，并传入 `ctx`（当前实例）
    - `Reactive/Computed`：其值为对象/字符串，响应式更新
  - 选择器前缀规则：
    - 一般选择器会被前缀为 `.<scope> <selector>`；
    - `:root` 将被等价替换为 `.<scope>`；
    - `@self` 关键字：专门用于为元素自身添加样式（会被替换为 `.<scope>`），支持伪类、伪元素等：
      - `@self` → `.<scope>` （应用于元素本身）
      - `@self:hover` → `.<scope>:hover` （伪类）
      - `@self::before` → `.<scope>::before` （伪元素）
      - `@self.active` → `.<scope>.active` （附加类）
      - `@self[disabled]` → `.<scope>[disabled]` （属性选择器）
      - `body.dark @self` → `.jsd-X body.dark .jsd-X` （组合选择器）
    - 已包含作用域前缀的选择器不会重复前缀；
    - `@media/@supports` 等块内的选择器会被作用域处理；
    - `@keyframes/@font-face/@page/@counter-style` 等保持原样（全局标识）。

### 最简示例

```js
const box = h.div(
    h.p({ class: 'msg' }, 'scoped only')
);

box.scopedcss({
    '.msg': { color: 'tomato', fontWeight: 'bold' }
});

box.appendTo(document.body);
```

### 使用 @self 为元素自身添加样式

```js
const btn = h.button('Click Me');

btn.scopedcss({
    '@self': {
        color: 'white',
        background: '#0091ff',
        border: 'none',
        borderRadius: '3px',
        padding: '6px 12px',
        cursor: 'pointer'
    },
    '@self:hover': {
        background: '#0070cc'
    },
    '@self:active': {
        transform: 'scale(0.98)'
    }
});

btn.appendTo(document.body);
```

> **提示**：`@self` 关键字专门用于为元素自身添加样式，避免了传统方式只能作用于子元素的限制。

### 响应式 + 媒体查询 + 动画

与 `index.html` 的“Test 12: Scoped CSS”一致，演示对象式/响应式/媒体查询/关键帧动画的组合：

```js
const primary = _('#4a90e2');
const rounded = _(true);
const size = _('md'); // sm | md | lg

const section = h.div(
    h.div({ class: 'toolbar' },
        h.label('Color: '),
        h.inputfield('color', primary),
        h.space('8px'),
        h.label(h.check(rounded), ' Rounded'),
        h.space('8px'),
        h.label('Size: '),
        h.select().value(size).append(
            h.option({ value: 'sm' }, 'sm'),
            h.option({ value: 'md' }, 'md'),
            h.option({ value: 'lg' }, 'lg')
        )
    ),
    h.div({ class: 'card' },
        h.h3({ class: 'title' }, 'Scoped Card'),
        h.p('Only styles inside this block are affected.'),
        h.button({ class: 'btn' }, 'Button')
    )
);

section.scopedcss(() => ({
    '.toolbar': { marginBottom: '10px', display: 'flex', alignItems: 'center', gap: '8px' },
    '.card': {
        border: `2px solid ${primary.value}`,
        borderRadius: rounded.value ? '12px' : '4px',
        padding: size.value === 'lg' ? '20px' : (size.value === 'sm' ? '8px' : '12px'),
        background: '#fff', boxShadow: '0 2px 8px rgba(0,0,0,0.08)'
    },
    '.title': { margin: '0 0 6px', color: primary.value },
    '.btn': { padding: '6px 10px', background: primary.value, color: '#fff', border: 'none', borderRadius: '6px' },
    '.btn:active': { animation: 'pulse .25s ease' },
    '@media (max-width: 480px)': { '.card': { padding: '10px' } },
    '@keyframes pulse': { from: { transform: 'scale(1)' }, '50%': { transform: 'scale(1.03)' }, to: { transform: 'scale(1)' } }
}));

section.appendTo(document.body);
```

> 小贴士：多次调用 `scopedcss` 会更新同一个 `<style data-jsdom-scoped>` 节点，并自动清理上一次的响应式 effect。

### 在 props 中使用

可直接在 `h.div({ ... })` 的 props 里配置 `scopedcss` 与 `state`：

```js
// 1) 字符串定义（最简）
h.div({
    scopedcss: `
        .msg{
            color: #fff;
            background:#333;
            padding:6px 8px;
            border-radius:4px;
        }
    `
},
    h.p({ class: 'msg' }, 'Scoped via props.scopedcss (string)')
).appendTo(document.body);

// 2) 带 state 与函数（响应式）
const block = h.div({
    state: { fontColor: '#4a90e2' },
    scopedcss: function(){
        return `
            .msg{ color: ${this.state.fontColor}; }
        `;
    }
},
    h.p({ class: 'msg' }, 'Color from state.fontColor')
);

// 交互修改颜色，scoped 样式自动更新
block.append(
    h.button({ onclick: () => block.state.fontColor = '#e91e63' }, 'Pink'),
    h.button({ onclick: () => block.state.fontColor = '#4a90e2' }, 'Blue'),
    h.button({ onclick: () => block.state.fontColor = '#2ecc71' }, 'Green')
);

block.appendTo(document.body);
```

说明：

- `state` 会在 props 处理的最开始初始化，支持函数作为惰性初值。
- `scopedcss` 会在 props 处理的最后统一应用，且函数体内的 `this` 指向当前 DOMTree，读取 `this.state.*` 会被依赖追踪，值变化自动更新样式。

---

## DOMTree 状态机制

为每个 `DOMTree` 实例引入轻量本地状态，基于 `Reactive` 实现，方便在生命周期与模板函数中直接读写。

### API（组件）

- `this.state`：一个 Proxy，可直接读写如 `this.state.count = 1`；读取 `this.state.count` 返回当前值（来自对应 `Reactive`）。
- `this.useState(nameOrInit, init?)`：返回一个与当前实例绑定的 `Reactive`。
  - 形式一：`useState('count', 0)` 指定键名与初值。
  - 形式二：`useState(0)` 自动分配键名（`_s{n}`）。

可用上下文（支持 `this.state / this.useState`）：

- 生命周期钩子：`onMount(cb)`、`beforeUnmount(cb)`（`this` 指向当前 DOMTree，且会把实例作为第一个参数传入回调）。
- 函数式 children：`append/replaceChilds` 中传入的函数。
- 条件/循环：`DOMTree#if`、`DOMTree#for` 里的函数参数；全局 `when/each` 里的函数参数。
- `html\`` 模板中插值的函数。

> 注意：箭头函数不会绑定 `this`。如需使用 `this`，请使用 `function(){}` 声明，或在函数签名接收第一个参数 `ctx`（即当前 DOMTree 实例）。

### 示例（组件）

1. 生命周期中初始化与使用状态

```js
const box = h.div("State demo")
    .onMount(function(){
        const count = this.useState('count', 0);
        console.log('mounted, count =', count.value);
    })
    .beforeUnmount(function(){
        console.log('will unmount, state snapshot:', this.state);
    });
```

1. 在函数式 children 中驱动 UI

```js
box.append(function(){
    const count = this.useState('count', 0);
    return h.div(
        h.p(() => `Count: ${count.value}`),
        h.button({ onclick: () => count.value++ }, "+1"),
        h.button({ onclick: () => this.state.count = 0 }, "Reset")
    );
});
```

1. 条件与循环中访问状态

```js
// 条件：condition/分支为函数时，this 为当前 DOMTree；也可接收 ctx 作为首参
box.if(() => this.state.count > 3,
    () => h.span({ style:{ color:'green' } }, "gt 3"),
    () => h.span({ style:{ color:'red' } }, "le 3")
);

// 循环：renderFn 的 this 为 DOMTree；第三个参数为 ctx
box.for(() => this.state.list ?? (this.state.list = [1,2,3]), function(item, index, ctx){
    const sel = ctx.useState('sel', -1);
    return h.button({ onclick: () => sel.value = index }, `${item}`);
});
```

1. 在 `html\`` 模板插值函数中使用状态

```js
box.append(function(){
    const v = this.useState('v', 1);
    return html`
        <p>Value: ${() => v.value}</p>
        <p>
            ${function(){ return `double = ${v.value * 2}`; }}
            ${ctx => html`<em>(ctx.v = ${ctx.state.v})</em>`}
        </p>
    `;
});
```

---

## props 对象的高级功能

在初始化对象 `h.div({ ... })` 中，除了基础属性和事件，还支持多种高级功能，使元素配置更加灵活强大。

### `value` - 响应式值绑定

支持为表单元素设置响应式 value 属性，会自动追踪依赖并更新：

```js
const text = _('Hello');
const enabled = _(true);

h.input({
  value: () => text.value,  // 函数形式，自动追踪依赖
  attr: {
    disabled: () => !enabled.value
  }
}).appendTo(document.body);

// 也支持直接传入 Reactive/Computed
h.input({
  value: text,  // Reactive 对象
  placeholder: 'Enter text...'
}).appendTo(document.body);

// 静态值
h.input({
  value: 'Static value'
}).appendTo(document.body);
```

### `attr` - 批量属性设置

通过对象批量设置多个属性，每个属性值都支持静态值、函数或 Reactive/Computed：

```js
const loading = _(false);
const maxLen = _(100);

h.textarea({
  attr: {
    placeholder: 'Enter your message...',
    maxlength: maxLen,                    // Reactive
    disabled: () => loading.value,        // 函数，自动追踪
    rows: 5,                              // 静态值
    'data-id': '123'
  }
}).appendTo(document.body);

// 属性会响应式更新
setTimeout(() => {
  loading.value = true;   // textarea 自动变为 disabled
  maxLen.value = 200;     // maxlength 自动更新
}, 2000);
```

### `setup` - 初始化函数

在所有 props 和 state 初始化完成后执行，适合做复杂的初始化逻辑：

```js
const counter = h.div({
  state: {
    count: 0,
    history: () => []  // 惰性初始化
  },
  setup() {
    // 此时 state 已经初始化完成
    console.log('Counter initialized with count:', this.state.count);
    
    // 可以设置监听器
    this.on('click', () => {
      this.state.count++;
      this.state.history.push(this.state.count);
    });
    
    // 可以修改初始状态
    this.state.count = 10;
  }
},
  () => h.p(`Count: ${this.state.count}`)
);

counter.appendTo(document.body);
```

### `onMount` / `beforeUnmount` - 生命周期钩子

直接在 props 中定义生命周期回调：

```js
h.div({
  state: { timer: null },
  
  onMount() {
    console.log('Component mounted!');
    // 启动定时器
    this.state.timer = setInterval(() => {
      console.log('Tick...');
    }, 1000);
    
    // 可以访问 DOM
    this.dom.focus();
  },
  
  beforeUnmount() {
    console.log('Component will unmount!');
    // 清理定时器
    if (this.state.timer) {
      clearInterval(this.state.timer);
    }
  }
},
  'This div has lifecycle hooks'
).appendTo(document.body);
```

### 综合示例

结合多种功能创建一个交互式表单：

```js
const form = h.div({
  state: {
    username: '',
    password: '',
    loading: false,
    errors: () => ({})
  },
  
  setup() {
    // 表单验证逻辑
    this.validate = () => {
      const errors = {};
      if (!this.state.username) errors.username = '用户名不能为空';
      if (this.state.password.length < 6) errors.password = '密码至少6位';
      this.state.errors = errors;
      return Object.keys(errors).length === 0;
    };
    
    this.submit = async () => {
      if (!this.validate()) return;
      
      this.state.loading = true;
      try {
        // 模拟 API 调用
        await new Promise(resolve => setTimeout(resolve, 1000));
        alert('登录成功！');
      } finally {
        this.state.loading = false;
      }
    };
  },
  
  onMount() {
    console.log('Form ready');
  },
  
  scopedcss: {
    '.form-group': { marginBottom: '12px' },
    '.error': { color: '#e74c3c', fontSize: '12px', marginTop: '4px' }
  }
},
  h.div({ class: 'form-group' },
    h.label('用户名：'),
    h.input({
      value: () => this.state.username,
      attr: {
        placeholder: '请输入用户名',
        disabled: () => this.state.loading
      },
      oninput: (e) => this.state.username = e.target.value
    }),
    () => this.state.errors.username 
      ? h.div({ class: 'error' }, this.state.errors.username) 
      : null
  ),
  
  h.div({ class: 'form-group' },
    h.label('密码：'),
    h.input({
      attr: {
        type: 'password',
        placeholder: '请输入密码',
        disabled: () => this.state.loading
      },
      oninput: (e) => this.state.password = e.target.value
    }),
    () => this.state.errors.password 
      ? h.div({ class: 'error' }, this.state.errors.password) 
      : null
  ),
  
  h.button({
    attr: {
      disabled: () => this.state.loading
    },
    onclick: () => this.submit()
  }, () => this.state.loading ? '登录中...' : '登录')
);

form.appendTo(document.body);
```

### 执行顺序

props 中各功能的执行顺序如下：

1. **state** - 最先初始化状态
2. **其他 props** - 按顺序处理（class, value, attr, 事件等）
3. **scopedcss** - 样式定义（可访问 state）
4. **setup** - 初始化函数（所有配置完成后执行）
5. **onMount** - 元素挂载到 DOM 时触发
6. **beforeUnmount** - 元素从 DOM 移除前触发

这个顺序确保了在 setup 和 scopedcss 中可以安全地访问 this.state，而生命周期钩子在适当的时机被调用。

---

## 响应式内容与函数渲染

### 直接插入 Reactive/Computed

```js
const count = _(0);
h.p("Count: ", count).appendTo(document.body); // 文本节点随变化自动更新
```

### 插入函数（自动依赖跟踪）

传入 `() => any`，函数内读取的响应式将被跟踪，返回结果渲染为节点：

```js
h.p(() => `State: ${count.value > 5 ? 'high' : 'low'}`);
```

函数返回支持：`null/undefined`（渲染为空）、`DOMTree`、数组（会被逐个转为节点）、字符串/数字、原生节点。

---

## 条件与可见性

### `when(condition, thenContent, elseContent?)`

- `condition` 可为 `boolean`、`Reactive/Computed`、或函数返回布尔
- `thenContent/elseContent` 可为节点/函数/`html\`` 结果

```js
const show = _(true);
when(show,
    h.div({ style:{background:'#e0f0e0',padding:'10px'} },
        h.p("This section is visible!"),
        h.p("Count: ", count)
    ),
    h.p({ style:{color:'gray'} }, "Section is hidden")
);
```

> 上下文与 this：当 `condition` 或 `thenContent/elseContent` 为函数时，将以当前 `DOMTree` 实例作为 `this` 调用，同时把该实例作为第一个参数传入（可用作 `ctx`）。

### DOMTree `.if(condition, thenContent, elseContent?)`

将条件渲染作为当前节点的子内容：

```js
h.div().if(computed(() => count.value > 3),
    h.p({ style:{color:'green'} }, "Count is greater than 3!"),
    h.p({ style:{color:'red'} }, "Count is 3 or less")
);

> 上下文与 this：`if(...)` 的条件与分支若为函数，同样以当前节点为 `this`，并传入实例作为首参。
```

### DOMTree `.show(condition)`

控制 `display` 显隐；`condition` 可为布尔或响应式：

```js
h.div("Toggle me").show(_(true)); // 响应式显示/隐藏
```

---

## 列表渲染

### `each(items, renderFn)`

- 作为 `children` 传入，返回一个函数用于实时生成列表
- `items` 可为数组或 `Reactive` 数组

```js
const items = _(["Apple","Banana","Orange"]);
h.ul(
    each(items, (item, index) => h.li(`${index + 1}. ${item}`))
);
```

> 上下文与 this：`renderFn(item, index)` 在执行时，其 `this` 指向当前渲染上下文（通常为所在 `DOMTree`），且会额外传入第三个参数 `ctx`（等于该实例）。

### DOMTree `.for(items, renderFn)`

与 `each` 类似，但以方法链式在当前节点上渲染：

```js
h.div({ style:{ marginTop:"10px" }})
 .for(items, (item, index) =>
     h.span({ style:{ display:"inline-block", margin:"2px", padding:"5px", background:"#f0f0f0", borderRadius:"3px" } }, item)
 );
```

> 上下文与 this：`renderFn` 的 `this` 为当前节点实例，并接收第三个参数 `ctx`。

---

## 表单与双向绑定

### 值读写与绑定

- `.value(val, noreactive=false)`：设置当前输入控件的值；checkbox/radio 使用 `checked`，其余使用 `value`
- `.getValue()`：读取当前值
- `.bindValue(reactive)`：与一个 `Reactive` 进行双向绑定（监听输入事件、变更即写回）

```js
const name = _("World");
const input = h.input({ type: "text" }).bindValue(name);
// 或：input.value(name); // 等价，内部走 bindValue
```

### 便捷输入构造器

- `h.inputfield(type='text', value, onchange?, name?)`
- `h.check(checked=false|Reactive<boolean>, onchange?)`（checkbox）

```js
const showSection = _(true);
h.inputfield("text", name, null, "username");
h.check(showSection, e => console.log("Checkbox:", e.target.checked));
```

---

## 组件系统

### 定义与使用

```js
component("Counter", ({ label = "Counter", value }) => {
    return h.div({ class: "counter-component", style: { border: "1px solid #ccc", padding: "10px" } },
        h.h4(label),
        h.p("Value: ", value),
        h.button({ onclick: () => value.value++ }, "+"),
        h.button({ onclick: () => value.value-- }, "-")
    );
});

// 使用：
h.Counter({ label: "Primary Counter", value: _(10) });
```

调用 `component(name, render)` 会在 `h` 上挂载同名方法 `h[name]`。

### 渲染上下文（render 的 this/ctx）

- `props`：组件参数
- `state`：组件私有状态对象（可自行扩展）
- `refs`：可挂载引用
- `slots`：插槽（见下文 Modal 示例，`slots.default?.()` 取默认插槽）
- 生命周期：`onMount(cb)`、`beforeUnmount(cb)`（见“生命周期”）

> 备注：源码中存在 `ctx.useState(initVal)` 的封装（内部以 `Reactive` 管理），可按需使用为组件构造本地响应式状态。

---

## 组件内状态

组件的本地状态在组件 `render` 的上下文（`this`）上通过 `this.useState(initVal)` 创建，每个组件实例互不影响。

### API

- `this.useState(initVal)`：返回一个 `Reactive`。读取写入通过 `.value` 完成。
- 可在组件体内、以及生命周期回调（`onMount/beforeUnmount`）中使用。
- 适合组件私有、不可由外部直接操控的 UI 状态（如内部开关、临时输入）。

### 示例

```js
component("LocalCounter", function(props){
        const { label = "LocalCounter" } = props || {};
        const value = this.useState(0);
        return h.div({ class: "counter-component", style: { border: "1px solid #ccc", padding: "10px", margin: "5px" } },
                h.h4(label),
                h.p("Value: ", value),
                h.button({ onclick: () => value.value++ }, "+"),
                h.button({ onclick: () => value.value = 0 }, "Reset")
        );
});

// 使用两个独立实例
h.div(
        h.LocalCounter({ label: "Local A" }),
        h.LocalCounter({ label: "Local B" })
);
```

---

## 状态对比：DOMTree 与组件

- 所属范围：
  - DOMTree：绑定在单个 DOMTree 实例（具体节点/区域）。
  - 组件：绑定在组件实例（可复用、可多实例）。
- API 形态：
  - DOMTree：`this.state`（Proxy 直接读写键）+ `this.useState(nameOrInit, init?)`（返回 Reactive）。
  - 组件：`this.useState(init)`（返回 Reactive）。如需命名，可自行以多个 `useState` 或 `this.state` 普通对象配合使用。
- 访问方式：
  - DOMTree：既可 `this.useState('count', 0).value++`，也可 `this.state.count = 0` 直接写入。
  - 组件：通过 `useState` 的返回 Reactive 读写 `.value`。
- 生命周期：
  - 两者的挂载/卸载回调均以 `DOMTree` 实例为 `this` 调用，并将该实例作为首参传入。
  - 组件的 `onMount/beforeUnmount` 通过组件返回的 `DOMTree` 挂载到实际节点上。
- 典型场景：
  - DOMTree：单块区域内的就地状态（计数器、折叠状态、临时表单值）。
  - 组件：可复用 UI 模块的封装状态（子组件内部开关、内部步骤进度）。

> 衔接模板/条件/循环：两者均可在函数式 children、`if/for`、`when/each`、html 模板的函数插值中被访问；函数执行时 `this` 为当前 DOMTree，实例也会作为首参传入（可命名为 `ctx`）。

## 生命周期

`DOMTree` 内部通过 `MutationObserver` 感知节点挂载与卸载：

- `onMount(cb)`：当元素进入 `document.body` 时触发；若已在 DOM 中，注册后会立即调用
- `beforeUnmount(cb)`：当元素将被移出文档时触发

> 回调上下文：`onMount/beforeUnmount` 的回调以当前 `DOMTree` 实例作为 `this` 调用，并把该实例作为第一个参数传入。若元素已在文档中，`onMount` 注册后会立即以相同上下文调用一次。

```js
h.div()
 .text("Check console for lifecycle messages")
 .onMount(() => {
        console.log("mounted");
        return () => console.log("cleanup"); // 可返回清理函数
 })
 .beforeUnmount(() => {
        console.log("will unmount");
 });
```

---

## html 模板字面量

`html\`` 允许在模板字符串中直接插入：

- 原始文本/HTML
- `Reactive/Computed`（自动更新）
- `DOMTree` 实例
- 数组（展开为多个节点）
- 函数（按需渲染，自动依赖跟踪）

```js
const count = _(0);
const name = _("JSDOM");
const greeting = computed(() => `Hello, ${name.value}!`);

html`
    <div style="background:#e8e8ff;padding:15px;border-radius:5px;">
        <h3>Using html\`\` template</h3>
        <p>Name: ${name}</p>
        <p>Greeting: ${greeting}</p>
        <p>Count: ${count}</p>
        ${when(computed(() => count.value > 0),
            html`<p style="color:green;">Count is positive!</p>`,
            html`<p style="color:red;">Count is zero or negative!</p>`
        )}
    </div>
`;

// 可与 h.* 混合：
h.div({ style:{ marginTop:"10px" } },
    html`<strong>Mixed content:</strong> `,
    h.span({ style:{ color:"blue" } }, name),
    html` has ${count} items`
);
```

> 上下文与 this：模板中的函数插值（如 `${function(){...}}` 或 `${(ctx)=>...}`）执行时，会以当前 `DOMTree` 实例作为 `this`，并将该实例作为第一个参数传入（可用参数名 `ctx` 接收）。

当模板含有响应式或函数时，

```text
html``
```

会返回一个函数（延迟渲染，带依赖跟踪）；否则返回 `DOMTree` 数组或单个节点，均可直接作为 `children` 使用。

---

## 工具与便捷 API

- `h.body` / `h.head`：分别包装 `document.body/head` 为 `DOMTree`
- `h.space(height = '10px')`：快速占位空白块
- 标签快捷方式：`h.div/h.span/h.a/...` 覆盖常见 HTML 标签
- `q(selector, parent=document)` / `qall(selector, parent=document)`：原生 `querySelector/All` 的轻便封装

```js
h.body.append(
    h.space("12px"),
    h.div("I am in body")
);

const firstBox = q('.box');
const allBoxes = qall('.box');
```

---

## 综合示例：Modal

基于 `index.html` 中的 Modal 组件，演示插槽、遮罩点击关闭、按钮交互与响应式控制。

```js
component("Modal", (props, slots) => {
    const { open, title = "", onClose = () => {} } = props || {};
    return when(open,
        h.div({ class: "modal-overlay", onclick: (e) => {
            if (e.target === e.currentTarget) { // 点击遮罩关闭
                open.value = false;
                onClose && onClose();
            }
        }},
            h.div({ class: "modal", onclick: (e) => e.stopPropagation() },
                h.div({ class: "modal-header" },
                    h.h3(title),
                    h.button({ class: "modal-close-btn", onclick: () => { open.value = false; onClose && onClose(); } }, "×")
                ),
                h.div({ class: "modal-body" }, slots.default?.()), // 插入默认插槽
                h.div({ class: "modal-footer" },
                    h.button({ onclick: () => { open.value = false; onClose && onClose(); } }, "Close")
                )
            )
        )
    );
});

const modalOpen = _(false);
h.div(
    h.button({ onclick: () => modalOpen.value = true }, "Open Modal"),
    h.Modal({ open: modalOpen, title: "Demo Modal", onClose: () => console.log('Modal closed') },
        () => h.div(
            h.p("This is content inside the modal."),
            h.button({ onclick: () => modalOpen.value = false }, "Close from inside")
        )
    )
);
```

---

## API 速查

### 响应式

- `_ (initial)` / `reactive(initial)` → `Reactive`
- `Reactive#value`（get/set）、`update(fn)`、`set(val)`、`subscribe(cb)`
- `computed(() => expr)` → 只读 `Reactive`，`value` 由表达式推导
- `effect(fn)` → 返回 `stop()` 取消
- `watch(source | [sources], cb(newVal, oldVal), { immediate?, deep? })`

### DOM 构建（h 与 DOMTree）

- `h(tag, props?, ...children?)` / 标签糖 `h.div(...)` 等
- `append(...children)`、`replaceChilds(...children)`、`mountChilds(...children)`、`appendTo(parent)`
- `text(str|Reactive)`、`html(innerHTML)`
- `css({})`、`cssText(text, append=false)`
- `scopedcss(definition)`（对象/字符串/函数/Reactive；仅在当前节点作用域生效）
- props 扩展：
  - `state`（优先初始化）
  - `class`（支持字符串、函数、Reactive/Computed；函数/响应式会自动追踪依赖并更新）
  - `value`（支持字符串/数字/布尔、函数、Reactive/Computed；响应式自动更新元素值）
  - `attr`（对象，批量设置属性；值支持静态值、函数、Reactive/Computed）
  - `setup`（函数，在所有 props 和 state 初始化后执行）
  - `onMount`（函数，元素挂载到 DOM 时触发）
  - `beforeUnmount`（函数，元素从 DOM 移除前触发）
  - `scopedcss`（末尾应用，函数可读 `this.state`；详见"作用域样式 (scopedcss)"章节"在 props 中使用"）
- `props({})`、`set(name,val)`、`get(name)`、`on(event,handler)`、`off(event,handler)`
- `setClass/addClass/removeClass/toggleClass`
- 值相关：`value(val, noreactive=false)`、`getValue()`、`bindValue(reactive)`
- 访问器：`dom/style/classList/className/id/innerHTML/innerText/textContent/children`
- 状态：`instance.state`（Proxy 读写）、`instance.useState(nameOrInit, init?)` → `Reactive`

### 条件与列表

- `when(condition, then, else?)`
- `DOMTree#if(condition, then, else?)`
- `DOMTree#show(condition)`
- `each(items, renderFn)`、`DOMTree#for(items, renderFn)`

### 模板与组件

- `html\`` 模板字面量（可嵌入 Reactive/Computed/DOMTree/函数/数组）
- `component(name, render)` + `h[name](props, slots)` 使用
- 组件 ctx：`props/state/refs/slots`、`onMount(cb)`、`beforeUnmount(cb)`（可选 `useState`）

### 工具

- `h.body`、`h.head`、`h.space(height?)`
- `q(selector, parent?)`、`qall(selector, parent?)`

---

## 进阶建议与注意事项

- 计算属性为只读，避免直接赋值；如需写入，请写入其依赖源。
- 在大型 UI 中，推荐以函数式渲染（`() => ...`）包裹复杂表达式，便于依赖收集与更新。
- 列表渲染与模板混用时，注意节点层级结构，确保返回的节点是可直接挂载的。
- 深度侦听基于 JSON 克隆，比对复杂对象时注意性能与可序列化性。

以上即 `jsdom.js` 的完整能力概览与示例。建议结合 `index.html` 运行体验各节示例后，再按“API 速查”进行日常检索。
