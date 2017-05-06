Applications built with just React usually have a single root DOM node (`<div id="root"></div>`).
React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.

**Components** let you split the UI into independent, reusable pieces, and think about each piece in isolation. Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called **props**, which are read-only) and return React elements describing what should appear on the screen (if you don't want it to be rendered, return `null` instead of its render output). Always start component names with a capital letter.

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

A good rule of thumb is that if a part of your UI is used several times (Button, Panel, Avatar), or is complex enough on its own (App, FeedStory, Comment), it is a good candidate to be a reusable component.

## State
State is similar to props, but it is private and fully controlled by the component. Components defined as classes have some additional features. Local state is exactly that: a feature available only to classes. 
You can convert a functional component like Clock to a class in five steps:
* Create an ES6 class with the same name that extends React.Component.
* Add a single empty method to it called render().
* Move the body of the function into the render() method.
* Replace props with this.props in the render() body.
* Delete the remaining empty function declaration.
If you don't use something in `render()`, it shouldn't be in the state.

Example:

```jsx
function Clock(props) {
  return (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {props.date.toLocaleTimeString()}.</h2>
    </div>
  );
}

function tick() {
  ReactDOM.render(
    <Clock date={new Date()} />,
    document.getElementById('root')
  );
}

setInterval(tick, 1000);
```

Corresponding class:
```jsx
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }
  
  // mounting lifecycle hook: runs after the component output has been rendered to the DOM
  componentDidMount() {
    /* While this.props is set up by React itself and this.state has a special meaning, you are free to add 
     * additional fields to the class manually if you need to store something that is not used for the visual output. */
	this.timerID = setInterval(
      () => this.tick(),
      1000
    );
  }

  // unmounting lifecycle hook: clears timer whenever the DOM produced by the Clock is removed
  componentWillUnmount() {
	clearInterval(this.timerID)
  }  
  
  tick() {
    this.setState({
      date: new Date()
    });
  }
  
  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}


ReactDOM.render(
    <Clock />,
    document.getElementById('root')
);
```

There are three things you should know about setState():
1. Do Not Modify State Directly: 
```jsx
this.state.comment = 'Hello'; // wrong
this.setState({comment: 'Hello'}); // correct
```
2.  State Updates May Be Asynchronous: because this.props and this.state may be updated asynchronously, you should not rely on their values for calculating the next state.
```jsx
// Wrong
this.setState({
  counter: this.state.counter + this.props.increment,
});

// Correct
this.setState((prevState, props) => ({
  counter: prevState.counter + props.increment
}));
// equivalent
this.setState(function(prevState, props) {
  return {
    counter: prevState.counter + props.increment
  };
});
```
3. State Updates are Merged: when you call setState(), React merges the object you provide into the current state. The merging is shallow and completely replaces the previuos value of the changed variable.
Any state is always owned by some specific component, and any data or UI derived from that state can only affect components "below" them in the tree.

### Sharing state
In React, sharing state is accomplished by moving it up to the closest common ancestor of the components that need it. This is called "lifting state up" ([see thi Pen](http://codepen.io/chrisvoo/pen/wdPazr)).
There should be a single "source of truth" for any data that changes in a React application. Usually, the state is first added to the component that needs it for rendering. Then, if other components also need it, you can lift it up to their closest common ancestor. Instead of trying to sync the state between different components, you should rely on the top-down data flow.

## Events
* React events are named using camelCase, rather than lowercase.
* With JSX you pass a function as the event handler, rather than a string.
* When you define a component using an ES6 class, a common pattern is for an event handler to be a method on the class. 

```jsx
// js
<button onclick="activateLasers()">
  Activate Lasers
</button>

// react
// camel case 
<button onClick={activateLasers}>
  Activate Lasers
</button>

// js
<a href="#" onclick="console.log('The link was clicked.'); return false">
  Click me
</a>

// react
function ActionLink() {
  function handleClick(e) {
    e.preventDefault();	 // explicitly called
    console.log('The link was clicked.');
  }

  return (
    <a href="#" onClick={handleClick}>
      Click me
    </a>
  );
}