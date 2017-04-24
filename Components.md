Applications built with just React usually have a single root DOM node (`<div id="root"></div>`).
React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.

**Components** let you split the UI into independent, reusable pieces, and think about each piece in isolation. Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called **props**) and return React elements describing what should appear on the screen. Always start component names with a capital letter.

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// Components must return a single root element. This is why we added a <div> to contain all the <Welcome /> elements.
function App() {
  return (
    <div>
      <Welcome name="Sara" />
      <Welcome name="Cahal" />
      <Welcome name="Edite" />
    </div>
  );
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```