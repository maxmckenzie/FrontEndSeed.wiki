You may have heard you may have not but ECMA6 has been released. this is essentially the new version of javascript. But just like CSS3 and HTML5 there seems to be quite some hype. So I've written this as a guide on how to write ECMA6 in your projects. of course not every browser supports ECMA6 but not to worry we have a grunt task loaded in for that.

So if you're into your javascript you may have started by grabbing jquery and doing this in a lib.js folder

```
$(function(){
  //somejavascript
  //a slider plugin
  //another plugin
  //a text animation
})
```

in one long list. Which worked for a while. if you need to abstract a little the within that function we can add a 

```
var thing = function {
  // some stuff
}

thing();
```

which worked for a while. we then go further and everything is a `function =` this is ok but we start to loose  the ability to share methods and values.

> I have not wuite got my head round this but read this and it should help http://stackoverflow.com/questions/310870/use-of-prototype-vs-this-in-javascript

So now we use a constructor 

```
var thing = function () {
  // call your methods here e.g
  thing.x()
};

thing.prototype.x = function () {
    //some javascript
};
```

So now we are at the point where we now write everything like this. The prototype method is the one. boom. Good to go. You've become the javascript guy. good job. Then they change everything... again.

ECMA6 comes out and your mates jump on board. and you left wondering where the .ptotype method is left in all this and what you js files should look like?

well lets take a look at this example javascript that's written with the prototype method. Lets say its a commenting app.

```
var thing = function (th) {
  this.th = th;
  thing.sendMessage()
  thing.deleteMessage(id)
  thing.editMessage(id)
};

thing.prototype.sendMessage = function () {
    //some javascript
};

thing.prototype.deleteMessage = function (id) {
    //some javascript
};

thing.prototype.editMessage = function (id) {
    //some javascript
};
```

now in ECMA6 we change this up. instead of our main function

```
var thing = function (th) {
  thing.sendMessage()
  thing.deleteMessage(id)
  thing.editMessage(id)
}
```

we create a constructor

```
constructor() {
  thing.sendMessage()
  thing.deleteMessage(id)
  thing.editMessage(id)
}
```
this by the way is all wrapped in a class. So it would look like so.

```
class Thing {
  constructor() {
    thing.sendMessage()
    thing.deleteMessage(id)
    thing.editMessage(id)
  }
}
```

Now we can add these functions in. So where before we had 

```
var Thing = function (th) {
  this.th = th;
  thing.sendMessage()
  thing.deleteMessage(id)
  thing.editMessage(id)
};

thing.prototype.sendMessage = function (id) {
    //some javascript
};

thing.prototype.deleteMessage = function () {
    //some javascript
};

thing.prototype.editMessage = function (id) {
    //some javascript
};
```

we would now write the below and add a module 

```
class Thing {
  constructor() {
    thing.sendMessage()
    thing.deleteMessage(id)
    thing.editMessage(id)
  }
  
  sendMessage(id) {
    //some javascript
  }

  deleteMessage(id) {
    //some javascript
  }

  editMessage(id) {
    //some javascript
  }
}
```

Really for the developer these changes are just syntax based, a diff of these two methods would look like so

![diff of ECMA6 vs prototype thanks to https://github.com/orgs/ouropencode/people/Joeasaurus](http://i.imgur.com/Cbjp18g.png)

This is, of course far from a complete guide, but as your average web developer this is all you really need to know to begin using ECMA6.

to load all of this we include the `script` tag to the file and call it in the footer with jquery

```
var thing;
$(function(){
  thing = new Thing();
});
```

## Other good rules to remeber

don't use `var` anymore to define scope use `let`. The reason is let is now scoped and also has advantages with callbacks.

functions are also now different. Where we once did this

```
$div.on('click', function(e) {
  doThang();
});
```
is now
```
$div.on('click', e => doThang());
```
although, you'll probably not wanna do that in this case. because you still wanna `e.preventDefault();`