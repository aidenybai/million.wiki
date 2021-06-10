Welcome to the Million documentation! Here you can find resources and documentation on the API.

## Internals

## Functions

### `m`

It is recommended that you use `m` to create vnodes. It accepts a tag as a string, an optional props object, and an optional array of children.

```js
import { m } from 'million';

const vnode = m('div', { id: 'app' }, ['Hello World']);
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

### `VNode`

Can be a `VElement` or `string`

### `VElement`

```
VElement {
  tag: string;
  props?: VProps;
  children?: VNode[];
  key?: string;
}
```
