It is a syntax extension to JavaScript. Usage recommended with React to describe what the UI should look like. It produces React "elements". There are two solutions:
1. Set up a development environment around Node and a handful of build-tools: takes advantage of modules, better build tools, etc
2. Let your browser rely on a JavaScript library to automatically convert JSX to something it understands: quick and dirty, less performance. You have to include react.js, react-dom.js e [Babel](http://babeljs.io/) scripts in your page. Babel's also responsible to compile JSX to Javascript.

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

## Lists and keys
You can build collections of elements and include them in JSX using curly braces {}. Keys help React identify which items have changed, are added, or are removed and must only be unique among siblings:
```jsx
function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    <li key={number.toString()}>
      {number}
    </li>
  );
  return (
    <ul>{listItems}</ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
```

if you haven't any IDs, use `index`:
```jsx
const todoItems = todos.map((todo, index) =>
  // Only do this if items have no stable IDs
  <li key={index}>
    {todo.text}
  </li>
);
```