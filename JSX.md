It is a syntax extension to JavaScript. Usage recommended with React to describe what the UI should look like. It produces React "elements". 
You can embed any JavaScript expression (any valid unit of code that resolves to a value) in [JSX](https://jsx.github.io/) by wrapping it in curly braces.

```jsx
function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'Harper',
  lastName: 'Perez'
};

const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);
```