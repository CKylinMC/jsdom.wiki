> 使用 AI 生成。

> 运行环境：纯原生浏览器，无打包器依赖。`<script src="jsdom.js"></script>` 后全局即可使用。
> 运行环境：纯原生浏览器，无打包器依赖。通过下方代码引入后即可全局使用。

```html
<script src="jsdom.js"></script>
```

## 目录

- [快速开始与核心概念](#快速开始与核心概念)
- [响应式基础 API](#响应式基础-api)
- [DOM 构建与基础操作](#dom-构建与基础操作)
- [响应式内容与函数渲染](#响应式内容与函数渲染)
- [条件与可见性](#条件与可见性)
- [列表渲染](#列表渲染)
- [表单与双向绑定](#表单与双向绑定)
- [组件系统](#组件系统)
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

### DOMTree `.if(condition, thenContent, elseContent?)`

将条件渲染作为当前节点的子内容：

```js
h.div().if(computed(() => count.value > 3),
    h.p({ style:{color:'green'} }, "Count is greater than 3!"),
    h.p({ style:{color:'red'} }, "Count is 3 or less")
);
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

### DOMTree `.for(items, renderFn)`

与 `each` 类似，但以方法链式在当前节点上渲染：

```js
h.div({ style:{ marginTop:"10px" }})
 .for(items, (item, index) =>
     h.span({ style:{ display:"inline-block", margin:"2px", padding:"5px", background:"#f0f0f0", borderRadius:"3px" } }, item)
 );
```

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

## 生命周期

`DOMTree` 内部通过 `MutationObserver` 感知节点挂载与卸载：

- `onMount(cb)`：当元素进入 `document.body` 时触发；若已在 DOM 中，注册后会立即调用
- `beforeUnmount(cb)`：当元素将被移出文档时触发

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
- `props({})`、`set(name,val)`、`get(name)`、`on(event,handler)`、`off(event,handler)`
- `setClass/addClass/removeClass/toggleClass`
- 值相关：`value(val, noreactive=false)`、`getValue()`、`bindValue(reactive)`
- 访问器：`dom/style/classList/className/id/innerHTML/innerText/textContent/children`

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
