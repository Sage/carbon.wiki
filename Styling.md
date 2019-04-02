For component styling we use [styled-components](https://www.styled-components.com/).

# Composition

Some components render with different styling if they are composed within another component. Where possible we recommend supplying those overrides to the governing component (normally this will be the parent).

For example, we have styling for `Button` and we have styling for `Icon`:

```js
// button:
styled.button`
  background: 'red';
  color: 'white';
`
```

```js
// icon:
styled.span`
  color: 'black';
`
```

But we may also want to support an `Icon` rendered as a child of `Button`. We would override the styling of `Icon` from within `Button`:

```js
// button:
styled.button`
  background: 'red';
  color: 'white';

  ${Icon} {
    color: 'white';
  }
`
```

# Theming

We support multiple themes for Carbon. The themes manage generic values that are used across the library, such as:

* Colours
* Fonts (family, sizing etc)
* Grids

The themes are not to be used for:

* Specific component styling (eg. the padding inside of a button)

## Override Component Styling by Theme

A theme may require a component to render differently. For example the `classic` theme renders the components as they appeared in earlier versions of Carbon (before the design language system).

For this, we recommend you apply these specific overrides in the component's styling using the theme's name. You can do this in two ways:

### Ternary

You can use a ternary operator if you only need to change a few properties:

```js
styled.div`
  padding: ${({ theme }) => (theme.name === 'classic') ? '5px' : '10px'};
`
```

### Block

You can render a block of overriding styles if their are a lot of changes:

```js
styled.div`
  margin-top: 10px;
  padding: 5px;
  ...

  ${({ theme }) => theme.name === 'classic' && css`
    margin-top: 25px;
    padding: 10px;
    ...
  `}
`
```

## Palette

Internally, we use a utility which takes a configuration of base colours and returns functions to add white and black to each of those bases.

```
const palette = generatePalette({ brilliantGreen: '00DC00' });

palette.brilliantGreenShade(10);
palette.brilliantGreenTint(15);
```
The palette is then used when configuring themes and widely-used colours throughout the library.