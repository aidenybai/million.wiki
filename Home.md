Welcome to the Million wiki! Here you can find examples on the API.

## Examples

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