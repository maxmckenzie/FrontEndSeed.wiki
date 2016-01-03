You may have heard, you may have not but the new version of javascript ECMA6 has been released. This is a guide on how to write ECMA6 now in your projects. Of course not every browser supports ECMA6 but not to worry we have babel.js loaded in as a grunt task for that.

before we go into things in ECMA6 to care about. First lets look over the different ways in which many have written javascript.

You may have started by grabbing jquery and doing this in a lib.js folder

```
$(function(){
  //somejavascript
  //a slider plugin
  //another plugin
  //a text animation
})
```

This is what I started by doing adding all the javascript to one long list. Which worked for a while. Then you learn some more and start using functions.

```
var thing = function {
  // some stuff
}

thing();
```

This is ok but we start to lose the ability to share methods.

> I have not quite got my head round this, but read this and it should help. http://stackoverflow.com/questions/310870/use-of-prototype-vs-this-in-javascript

Like many a javascript dev and after reading Douglas Crawford's, the good parts of javascript. We write js using `.prototype`. Check in the stack overflow link above as this has many advantages.

We create a `thing` and call the function `functionName`. This is our constructor. Then we write our function `thing.prototype.functionName`. this way we maintain a nice object oriented way of maintaining our JS.

```
var thing = function () {
  // call your methods here e.g
  this.functionName()
};

thing.prototype.functionName = function () {
    //some javascript
};
```

So we were at the point where we write everything like this. The prototype method is the one. boom. Good to go. You've become the javascript guy. good job. 

Then they change things.

ECMA6 comes out and your mates jump on board and you'r left wondering where the .prototype method is left in all this and what you js files should look like?

well let's take a look at this example javascript that's written with the prototype method. Let's say its a commenting app.

```
var thing = function (th) {
  this.th = th;
  this.sendMessage()
  this.deleteMessage(id)
  this.editMessage(id)
};

this.prototype.sendMessage = function () {
    //some javascript
};

this.prototype.deleteMessage = function (id) {
    //some javascript
};
this.prototype.editMessage = function (id) {
    //some javascript
};
```

now in ECMA6 we change this up. instead of our main constructor function

```
var thing = function (th) {
  this.sendMessage()
  this.deleteMessage(id)
  this.editMessage(id)
}
```

In ECMA6 we now create a constructor using `constructor()`
```
constructor() {
  this.sendMessage()
  this.deleteMessage(id)
  this.editMessage(id)
}
```

This is all wrapped up in a class. So it would look like so.

```
class Thing {
  constructor() {
    this.sendMessage()
    this.deleteMessage(id)
    this.editMessage(id)
  }
}
```

Now we can add in our functions. So where before we had.

```
var thing = function (th) {
  this.th = th;
  this.sendMessage()
  this.deleteMessage(id)
  this.editMessage(id)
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

In ECMA6 we would now write the below.

```
class Thing {
  constructor() {
    this.sendMessage()
    this.deleteMessage(id)
    this.editMessage(id)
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

This is, of course far from a complete guide, but as your average web developer this and arrows (more below) are the only things you really need to know to begin using ECMA6.

To load all of this you can include the `script` tag to the file and call an instance in the footer with jquery.

```
var thing;
$(function(){
  thing = new Thing();
});
```

## Arrows and Let

Don't use `var` anymore to define scope use `let`. The reason is let is now scoped and also has advantages with callbacks. I've been informed on good authority to always use `let` rather than `var`. Although its not the case. If the code you are writing is meant to be a `var` not a `let` you'll know about it, when you console freaks out.

functions are also now different. Where we once did this

```
$div.on('input', function(e) {
  doThang();
});
```

In ECMA6 we now use arrows `=>`

```
$div.on('input', (e) => { doThang() });
```

> it won't work unless you pass (e) in this example.