## Table of Contents

- [Defining View Models](#defining-view-models)
- [Importing View Models](#importing-view-models)
- [Defining Binding Handlers](#defining-binding-handlers)
  - [Controls Descendant Bindings](#controls-descendant-bindings)
- [Importing Binding Handlers](#importing-binding-handlers)

## Defining View Models

Our recommended way to create view models is by exporting an ES6 class. This can also be done by making an interface for a JavaScript object etc.

```typescript
export default class ViewModel {
    export myPropery1 = ko.observable('string')
    export myPropery2 = ko.observable(123)
} 
```

<!------------------------------------------------------------------------------------>

## Importing View Models

<div>For Knockout Lint to know what view model(s) to use, you need to import them by using this syntax. The exported view model should always be the type of the actual view model. If you need to export the type as well as the value, you can use the syntax `typeof viewModel` until <a href="https://github.com/knockout-lint/knockout-lint/issues/55">#55</a> is fixed.</div>

<div align="center"><i><sub>Block import statements are not implemented yet. The syntax will change in the v1.0 release.</sub></i></div>

<table width="100%" align="center">
  <tr>
    <th>View Syntax</th>
    <th>View Model Export</th>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import default from './viewmodel' --&gt;</code></td>
    <td><code>export default ViewModel</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import * from './viewmodel --&gt;</code></td>
    <td><code>export = ViewModel</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import { ViewModel } from './viewmodel --&gt;</code></td>
    <td><code>export { ViewModel }</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import { vm as ViewModel } from './viewmodel --&gt;</code></td>
    <td><code>export { ViewModel as vm }</code></td>
  </tr>
</table>

<div align="center"><i><sub>Typeof import statement <b>concept</b> (<a href="https://github.com/knockout-lint/knockout-lint/issues/55">#55</a>). The syntax will change in the v1.0 release.</sub></i></div>

<table width="100%" align="center">
  <tr>
    <th>View Syntax</th>
    <th>View Model Export</th>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import typeof default from './viewmodel' --&gt;</code></td>
    <td><code>export default viewModel</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import typeof * from './viewmodel' --&gt;</code></td>
    <td><code>export = viewModel</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import { typeof ViewModel } from './viewmodel' --&gt;</code></td>
    <td><code>export { viewModel }</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-viewmodel: import { typeof vm as ViewModel } from './viewmodel' --&gt;</code></td>
    <td><code>export { viewModel as vm }</code></td>
  </tr>
</table>

<!------------------------------------------------------------------------------------>

## Defining Binding Handlers

This is done automatically by Knockout Lint. This is our recommended ways of defining binding handlers.

```typescript
type T = string

// Using an ES6 class

export default class BindingHandler extends ko.BindingHandler<T> {
    init(element: Element, valueAccessor: () => T) {
        ...
    }
}

// If defined the binding handler as JavaScript, using the ko.BindingHandler type

export default ko.BindingHandler<T>
```

### Controls Descendant Bindings

If the binding handler controls the descendant bindings, the binding should specify the method `transformContext` as shown.

```typescript
export default class BindingHandler extends ko.BindingHandler<unknown> {
    init(element: Element, valueAccessor: () => T) {
        ...
    }

    transformContext(input: <input>, context: <parent context>): <child context>
}
``` 
<!------------------------------------------------------------------------------------>

## Importing Binding Handlers

<div>For Knockout Lint to know what binding handlers to use, you need to import them by using this syntax. The name after 'as' will be the binding handler name. If none, the imported name will be used. The exported binding handler should always be the type of the actual binding handler. If you need to export the type as well as the value, you can use the syntax `typeof bindingHandler` until <a href="https://github.com/knockout-lint/knockout-lint/issues/55">#55</a> is fixed.</div>

<div align="center"><i><sub>The syntax will change in the v1.0 release.</sub></i></div>

<table width="100%" align="center">
  <tr>
    <th>View Syntax</th>
    <th>Binding Handler Name</th>
    <th>Binding Handler Export</th>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import bindinghandler from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export default BindingHandler</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import * as bindinghandler from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export = BindingHandler</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import { BindingHandler } from './bindinghandler' --&gt;</code></td>
    <td><b>B</b>inding<b>H</b>andler</td>
    <td><code>export { BindingHandler }</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import { bh as bindinghandler } from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export { BindingHandler as bh }</code></td>
  </tr>
</table>

<div align="center"><i><sub>Typeof import statement <b>concept</b> (<a href="https://github.com/knockout-lint/knockout-lint/issues/55">#55</a>). The syntax will change in the v1.0 release.</sub></i></div>

<table width="100%" align="center">
  <tr>
    <th>View Syntax</th>
    <th>Binding Handler Name</th>
    <th>Binding Handler Export</th>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import typeof bindinghandler from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export default bindingHandler</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import typeof * as bindinghandler from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export = bindingHandler</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import { typeof bindinghandler } from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export { bindinghandler }</code></td>
  </tr>
  <tr>
    <td><code>&lt;!-- ko-bindinghandler: import { typeof bh as bindinghandler } from './bindinghandler' --&gt;</code></td>
    <td>bindinghandler</td>
    <td><code>export { bindingHandler as bh }</code></td>
  </tr>
</table>