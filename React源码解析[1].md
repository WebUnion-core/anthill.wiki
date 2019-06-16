> [剖析 React 源码：先热个身](https://juejin.im/post/5cbae9a8e51d456e2809fba3)

### React.createElement ###

在 React 中使用 JSX，就必须引入 React 依赖，原因在于 JSX 代码会被 Babel 编译为`React.createElement`，所以就必须引入 React 了:

```
<div id='1'>1</div>
// 上面的 JSX 会被编译成这样
React.createElement("div", {
  id: "1"
}, "1")
```

定位到 React 源码的react/packages/react/src/ReactElement.js文件，createElement 的代码实现为:

```js
export function createElement(type, config, children) {
    let propName;

    // Reserved names are extracted
    const props = {};

    let key = null;
    let ref = null;
    let self = null;
    let source = null;

    // ...
}
```

首先 createElement 函数接收三个参数，具体代表着什么相信大家可以通过上面 JSX 编译出来的东西自行理解。

然后是对于 config 的一些处理:

```js
if (config != null) {
  if (hasValidRef(config)) {
    ref = config.ref;
  }
  if (hasValidKey(config)) {
    key = '' + config.key;
  }

  self = config.__self === undefined ? null : config.__self;
  source = config.__source === undefined ? null : config.__source;
  // Remaining properties are added to a new props object
  for (propName in config) {
    if (
      hasOwnProperty.call(config, propName) &&
      !RESERVED_PROPS.hasOwnProperty(propName)
    ) {
      props[propName] = config[propName];
    }
  }
}
```

这段代码对 ref 以及 key 做了个验证(对于这种代码就无须阅读内部实现，通过函数名就可以了解它想做的事情)，然后遍历 config 并把内建的几个属性(比如 ref 和 key)剔除后丢到 props 对象中。

接下来是一段对于 children 的操作:

```js
const childrenLength = arguments.length - 2;
if (childrenLength === 1) {
  props.children = children;
} else if (childrenLength > 1) {
  const childArray = Array(childrenLength);
  for (let i = 0; i < childrenLength; i++) {
    childArray[i] = arguments[i + 2];
  }
  props.children = childArray;
}
```

首先把第二个参数之后的参数取出来，然后判断长度是否大于一。大于一的话就代表有多个 children，这时候`props.children`会是一个数组，否则的话只是一个对象。因此我们需要注意在对 props.children 进行遍历的时候要注意它是否是数组，当然你也可以利用`React.Children`中的 API，下文中也会对 React.Children 中的 API 进行讲解。

最后就是返回了一个 ReactElement 对象。

```js
return ReactElement(
  type,
  key,
  ref,
  self,
  source,
  ReactCurrentOwner.current,
  props,
);
```
