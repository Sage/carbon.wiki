## Documentation
Each component should have its own documentation folder containing:
* info.js file - instructions how to use component with code examples
* notes.md file - designer notes and related components 
* index.js file - exporting info & notes

## Event methods should be named according to the convention:  
`function handleChange(event) {...` or `const handleChange = (event) =`>

## For default values of knobs use defaultProps from component if it is available 
```js
// myComponent.js
    
class myComponent extends React.Component {
  ...
  static defaultProps = {
    value: 'primary'
}
  ...
}
    
// myComponent.stories.js
    
import myComponent from './myComponent.js'
    
const myKnob = text('example text', myComponent.defaultProps.value)
```
## Arrow functions

```js
// Good

const handleChange = () => {}

<SomeComponent onChange={ handleChange }>

// Bad

const handleChange = () => () => {}

<SomeComponent onChange={ handleChange }>

