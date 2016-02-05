For a super quick start on react, without using npm, add these script tags to the html:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.14.7/react.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.14.7/react-dom.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
<script type="text/babel" src="..."></script>
```
and put the react js in the last script (i.e. fill in the ... above). The minimal react js file is 
```js
ReactDOM.render(
  <h1> Hello world </h1>
  document.getElementById('example')
);
```
and that's it! It will inject the heading into the div with the id 'example'. 

You can create your own html elements with react. For example, to achieve the same output as above, 
we can write this way:
```js
var Hello = React.createClass({
  render: function() {
    return React.createElement("h3", {id:"hello"}, "Hello world from react!");
  }
});
```
where createElement is a function that takes three parameters: the element to create (the html tag name),
any html attributes (class, id, etc), and any children.

Once declared, you now have two ways to inject this to your html. The first is 
```js
ReactDOM.render(
  React.createElement(Hello),
  document.getElementById('example')
);
```
and the second is the syntactic sugar version, 
```js
ReactDOM.render(
  <Hello></Hello>,
  document.getElementById('example')
);
```
Note that ReactDOM.render must be passed only one html container, so if you want to render multiple html elements, you need to wrap it in a div, e.g.
```js
ReactDOM.render(
  <div>
    <Hello></Hello>
    <Hello></Hello>
  </div>,
  document.getElementById('example')
);
```
The preferred method for me in writing react code is to use the class syntax, since adding logic is a breeze
```js
class Hello extends React.Component{
  constructor(props){
    super(props);
  }

  static getDayorNight(){
    var today = new Date(Date.now());
    if (today.getHours() < 18 && today.getHours() > 9)
      return "Good day";
    else if (today.getHours() >= 18 || today.getHours() < 2)
      return "Good evening";
    else
      return "Good morning";
  }

  render(){
    var greetings = Hello.getDayorNight();
    return (<div>
             <h3> {greetings}, hello world from react </h3>
           </div>
  )}
}
```

Now, let's go one step further: we can extract the class definition into another file, and then import it from that file. All we need is to create another file, hello.jsx, that has the class definition, and then export it using
```js
  export default class Hello extends React.Component{...}
```
Alternatively, you can add ``export default Hello`` after the class declaration. In the importing js file, you need to add 
```
import Hello from './hello'
```
(giving path name if necessary). 

### props and state

You can pass values between components very easily. For example, to send a variable name with value "Daniel" to
Hello component, we write
```
<Hello name="Daniel"></Hello>
```
"Daniel", or more precisely ``name`` is then available in the class Hello scope, accessible via ``this.props.name``. There are two important objects in a react component, one is props, and the other is state. Props, as you can see, is passed down by the parent component to the child component, and is immutable. State on the other hand, is 'local' to the class, and usually initialised in the constructor. 

One important thing to note is that, a change in state will cause a re-render. For example, here is a new component Timebox which displays the time, notice how on initialisation it is set to change the state every second:
```js
import React from 'react';

export default class TimeBox extends React.Component {

  constructor(props){
    super(props);
    this.state = {
      time: new Date()
    }
  }

  componentWillMount(){
    let _this = this;
    setInterval(function(){
      _this.setState({time: new Date()});
    },1000);
  }

  render(){
    var timeBox = <div>
                    <div> The time now is {this.state.time.toTimeString()} </div>
                  </div>
    return (
      <div className="container">
        {timeBox}
      </div>
    );
  }
}
```

