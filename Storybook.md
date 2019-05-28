## Documentation
Each component should have its own documentation folder containing:
1. info.js file - instructions how to use component 
* to present code examples use `<StoryHeader>`, `<StoryCode>` and `<StoryCodeBlock>`
2. notes.md file - designer notes and related components 
3. index.js file - exporting info & notes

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

