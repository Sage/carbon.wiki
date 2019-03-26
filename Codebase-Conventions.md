# Filenames

All filenames and directories should use dashes for separating words, rather than underscores.

## Structure

Files and directories should follow a structure of:

```
src/[types]/[name]/index.js
src/[types]/[name]/[name].[type].js
```

For example, a component named `DateRange` would use the following structure:

```
src/components/date-range/index.js
src/components/date-range/index.d.ts
src/components/date-range/date-range.component.js
src/components/date-range/date-range.d.ts
src/components/date-range/date-range.spec.js
src/components/date-range/date-range.style.js
```

The `index.js` should export any resources from the module:

```js
export { default } from './date-range.component';
```

### Possible Types

* `[name].component.js`
* `[name].spec.js`
* `[name].style.js`
* `[name].hoc.js`
* `[name].wrapper.js`
* `[name].util.js`

## Multiple Components

You can also maintain and export multiple resources from the same directory, if they are closely related. For example you could not use a `Option` component without the `Select` component:

```
src/components/select/index.js
src/components/select/index.d.ts
src/components/select/select.component.js
src/components/select/select.d.ts
src/components/select/select.spec.js
src/components/select/select.style.js
src/components/select/option.component.js
src/components/select/option.d.ts
src/components/select/option.spec.js
src/components/select/option.style.js
```

In this example your `index.js` would look like this:

```js
import Select from './select.component';
import Option from './option.component';
export { Select, Option };
```

# Action argument names

Event:
```js
const handleChange = (ev) => {...}
// or
function handleChange(ev) {...}
```
Error:
```js
const handleError = (e) => {...}
// or
function handleError(e) {...}
```

# `if` statement
_single-line_ and _multi-line_ are available for `if` statement till it not affect to readability of the code
```js
// good

if (value) return

// good

if (value) {
 return
}

// bad

list.find(item => (item.key === true || item.foo === true || item.bar === true || item.qux === true)

// the code above we should write like this
const isGood = item => (
  item.key === true ||
  item.foo === true ||
  item.bar === true ||
  item.qux === true
)

list.find(isGood);

```