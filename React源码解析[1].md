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

### ReactBaseClasses ###

首先定位到react/packages/react/src/ReactBaseClasses.js文件，这个部分的代码与组件相关，该文件包含两个基本组件，分别为 Component 及 PureComponent。

首先是 Component 的内容:

```js
/**
 * Base class helpers for the updating state of a component.
 */
function Component(props, context, updater) {
  this.props = props;
  this.context = context;
  // If a component has string refs, we will assign a different object later.
  this.refs = emptyObject;
  // We initialize the default updater but the real one gets injected by the
  // renderer.
  this.updater = updater || ReactNoopUpdateQueue;
}

Component.prototype.isReactComponent = {};

Component.prototype.setState = function(partialState, callback) {
  invariant(
    typeof partialState === 'object' ||
      typeof partialState === 'function' ||
      partialState == null,
    'setState(...): takes an object of state variables to update or a ' +
      'function which returns an object of state variables.',
  );
  this.updater.enqueueSetState(this, partialState, callback, 'setState');
};

Component.prototype.forceUpdate = function(callback) {
  this.updater.enqueueForceUpdate(this, callback, 'forceUpdate');
};
```

构造函数 Component 中需要注意的两点分别是 refs 和 updater，前者会在下文中专门介绍，后者是组件中相当重要的一个属性，我们可以发现 setState 和 forceUpdate 都是调用了 updater 中的方法，但是 updater 是 react-dom 中的内容，我们会在之后的文章中学习到这部分的内容。

另外 ReactNoopUpdateQueue 也有一个单独的文件，但是内部的代码看不看都无所谓，因为都是用于报警告的。

接下来是 PureComponent 中的代码，其实这部分的代码基本与 Component 一致:

```js
function ComponentDummy() {}
ComponentDummy.prototype = Component.prototype;

/**
 * Convenience component with default shallow equality check for sCU.
 */
function PureComponent(props, context, updater) {
  this.props = props;
  this.context = context;
  // If a component has string refs, we will assign a different object later.
  this.refs = emptyObject;
  this.updater = updater || ReactNoopUpdateQueue;
}

const pureComponentPrototype = (PureComponent.prototype = new ComponentDummy());
pureComponentPrototype.constructor = PureComponent;
// Avoid an extra prototype jump for these methods.
Object.assign(pureComponentPrototype, Component.prototype);
pureComponentPrototype.isPureReactComponent = true;
```

PureComponent 继承自 Component，继承方法使用了很典型的寄生组合式。另外这两部分代码你可以发现每个组件都有一个 isXXXX 属性用来标志自身属于什么组件。
