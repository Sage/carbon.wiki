## Event methods should be named according to the convention:  
`function handleChange(event) {...` or `const handleChange = (event) =`>

## For default values of knobs use defaultProps from component if it is available 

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

## Arrow functions

```
// Good

const handleChange = () => {}

<SomeComponent onChange={ () => handleChange() }>

// Bad

const handleChange = () => () => {}

<SomeComponent onChange={ handleChange() }>```

