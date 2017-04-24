It is a syntax extension to JavaScript. Usage recommended with React to describe what the UI should look like. It produces React "elements". 
* You can embed any JavaScript expression (any valid unit of code that resolves to a value) in [JSX](https://jsx.github.io/) by wrapping it in curly braces.
* It is safe to embed user input in JSX:  React DOM escapes any values embedded in JSX before rendering them. 
* Unlike browser DOM elements, React elements are plain objects, and are cheap to create. React DOM takes care of updating the DOM to match the React elements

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

You should either use quotes (for string values) or curly braces (for expressions), but not both in the same attribute.
```jsx
const element = <div tabIndex="0"></div>;
const element = <img src={user.avatarUrl}></img>;
```