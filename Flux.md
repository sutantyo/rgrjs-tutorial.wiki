### Why Flux?

Facebook introduced Flux because they found that MVC does not scale well as
an app gets larger and larger.
One example that is commonly given to motivate the use of Flux is an app
with a lot of models which are dependent on each other, thus a change
in one model have a cascading effect and possible loopbacks.
However, the question is, is this the fault of MVC, or is it the fault of
MVC not being used properly? [There is a post about it here.](http://www.christianalfoni.com/articles/2015_08_02_Why-we-are-doing-MVC-and-FLUX-wrong)

Using Flux actually means that you need to write more code, with the trade-off
that it is easier to track what is going on, because it has a uni-directional
flow.
However, I have no experience in big applications, and never managed anything
that is so complicated and interconnected that it becomes hard to see what's
going on.
Probably one day I'll see what's the point of Flux, but for now, we'll just
use it and leave the academic discussion later.

### Flux introduction

The basic idea is very simple: data flows in a uni-directional flow of data between
four components: Action, Dispatcher, Store, and View, as illustrated in the following
picture:
![](https://github.com/sutantyo/rgrjs-tutorial/wiki/img/flux-intro.png)

You can think of the Store as the model, or the representation of the data.
There is a uni-directional flow from Store to View: the View can read the Store,
but the View cannot change the Store directly, it has to first create an Action.

Here is a simple flow:
1. The View creates an Action that talks to the API
2. The API creates Action that notifies the Dispatcher about the data change.
3. Dispatcher let the Stores know about the data change.
4. Stores tell Views that there is a data change, and View updates accordingly.

Only Action can talk to the API, so you can treat Action as the API itself.
Note that in the above flow, we create two Actions. The View creates an Actions
that talks to the API, and then the API creates an Action that passes the data
to the dispatcher.
Here is an example:
```js
// ClientActions.jsx
import API from "../API"
export default{
  getAllData(){
    API.getAllData();
  }
}
```
```js
//API.jsx
import ServerActions from "..."
export default{
  getAllData(){
    $.get("/url")
    .success( data => ServerActions.receivedData(data))
    .error(error => console.log(error));
  }
}
```
```js
//ServerActions.jsx
import AppDispatcher from "..."
import ActionTypes from "..." // Listing of possible ActionTypes

export default{
  receiveData(data){
    AppDispatcher.dispatch({
      actionType: ActionTypes.RECEIVE_DATA,
      data
    })
  }
}
```
In the above example, we have the code separated into three files,
so there is a clear separation between an action for talking to the API,
the API itself, and an action AFTER getting data from the API.
Notice that even in this setup there is a uni-directional flow.
The final file requires ActionTypes, because when talking to the dispatcher,
the Action needs to be able to identify itself (i.e. what kind of action
just happened?)

The Dispatcher is has no intelligence, we're not going to write any code for
the Dispatcher. In fact, we'll just use Facebook's dispatcher.
The Dispatcher in practice is a registry of callbacks. There is only one fixed,
singleton Dispatcher. Every Action must go through this one Dispatcher, and
every Store must listen to this one Dispatcher.
```js
//dispatcher.jsx
import Flux from 'flux'
export default new Flux.Dispatcher();
```
With Facebook's Dispatcher, there are only three methods available:
dispatch(), register(), and waitFor(). dispatch() you have seen earlier,
while the other two are used by Stores. The idea is that Stores register
its interest to the Dispatcher, specifically, it tells the Dispatcher which
ActionType it is interested in, so that the Dispatcher can let it know
when that particular ActionType is dispatched.
The waitFor() is used when there are two or more Stores registered to the same
action, so you can control which one will trigger first.

As mentioned before, you can think of Store as the model, and so it normally
comes with a lot of logic in it.
Stores decide what data to keep, what data to destroy, and how it should process
the data before giving it to the view.
Stores are also in control, no one writes to a Store, or change the state or
data in a Store; only the Stores themselves can do this.
You can tell them that you have data, but they decide if they should change
themselves. It emits a changeEvent when it changes, so that Views can know about it

![Example of a Store](https://github.com/sutantyo/rgrjs-tutorial/wiki/img/store-example.png)
