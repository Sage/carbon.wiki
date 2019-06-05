## Documentation
Each component should have its own documentation folder containing:
* info.js file - instructions how to use component (use `<StoryHeader>`, `<StoryCode>` and `<StoryCodeBlock>` to present code examples)
* notes.md file - designer notes and related components 
* index.js file - exporting info & notes

## Prop types
* use propTables settings to present the props which are needed for the given story
```js
// myComponent.stories.js
    
    info: {
      text: info,
      propTables: [Textbox],
      propTablesExclude: [Number, State],
      excludedPropTypes: ['children', 'leftChildren', 'inputIcon']
    }
```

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

