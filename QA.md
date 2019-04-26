# Locators

## How to locate elements
Always use unique selectors to locate elements with order below:

`[data-component="unique-tag"]` for component and `[data-element="unique-tag"]` for component's element.

In example:
```
<Dialog data-component='dialog'>
  <Form data-element='dialog-form'>
    ...
  </Form>
</Dialog>
```
**It's a good practice to confirm with QA team which elements should have unique locators.**