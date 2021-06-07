Welcome to the Million documentation! Here you can find resources and documentation on the API.

## Methods

### `m`

It is recommended that you use `m` to create vnodes. It accepts a tag as a string, an optional props object, and an optional array of children. Additionally, an optional hooks object, an optional skip boolean to skip diffing of the tag/props, and an optional skipChildren boolean to skip diffing of children.

```js
import { _, m } from 'million';

const vnode1 = m('div', { id: 'app' }, ['Hello World']);
const vnode2 = m('div', { id: 'app' }, ['Hello World'], {
  init() {
    // Runs on start
  },
  update() {
    // Runs on element update
  }
});
const staticVNode = m('div', { id: 'app' }, ['Hello World'], _, /* skip tag/props */ true, /* skip children */ true);
```

### `patch`

The `patch` function adjusts the DOM content with a new VNode. It accepts an HTMLElement or Text, a new VNode, and an optional previous VNode.

```js
import { m, patch } from 'million';

const el = document.createElement('div');
const vnode = m('div', { id: 'app' }, ['Hello World']);

patch(el, vnode);
```

### `createElement`

The `createElement` function converts a VNode into a HTMLElement or Text. It accepts a VNode or string.

```js
import { m, createElement } from 'million';

const vnode = m('div', { id: 'app' }, ['Hello World']);
const el = createElement(vnode);
```

### `style`

The `style` function converts an object with styles into a string. It accepts a styleObject as an object.

```js
import { style } from 'million';

const stylesAsString = style({ color: 'black', background: 'white' }); // 'color: black; background: white'
```

### `className`

The `className` function converts an object with conditional classes into a string. It accepts a classObject as an object.

```js
import { className } from 'million';

const classesAsString = className({ class1: true, class2: false, class3: 1 + 1 === 2 }); // 'class1 class3'
```

### `tsx`

```tsx
import { createElement, patch } from 'million';

const App = (text: string) => {
  return <div id="app">{text}</div>;
};

const app = createElement(App('Hello World'));
document.body.appendChild(app);

patch(app, App('Goodbye World'));
```
