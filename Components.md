# Components


## General Guidance

Where possible components should be functional, rather than class-based. If a component needs to hold on to internal state, consider sticking with a functional approach and using the React [Hooks API](https://reactjs.org/docs/hooks-intro.html).

## Checklist

* a `data-component` attribute, which is used by our automation suites (a [helper](https://github.com/Sage/carbon/blob/master/src/utils/helpers/tags/tags.js) is available)
* a `data-element` attribute to add references to important children within a parent component

## `propTypes` and `defaultProps`
```js
//good
class CustomComponent extends Component {}

CustomComponent.propTypes = {}
CustomComponent.defaultProps = {}

//bad 
class CustomComponent extends Component {
  static propTypes = {}
  static defaultProps = {}
  ...
}
```
