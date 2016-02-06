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
four components: Action, Dispatcher, Store, and View.  

![](https://github.com/sutantyo/rgrjs-tutorial/wiki/Flux/img/flux-intro.png)