# Introduction

This details how to integrate backfire/firebase into Rendr.

***

# Add in the backfire and firebase code.

I have added it into our /app/lib directory and named them backfire.js and firebase.js

## include and browserify firebase.js

### Add the file

Currently, I pulled the file from the firebase 

http://cdn.firebase.com/js/client/2.0.2/firebase.js

and put it in our /app/lib directory

### browserify it

We need to browserify firebase.  We do this by simply adding a 

    module.exports = Firebase;

at the bottom of the file.

## include and browserify backfire.js

### Add the file

I pulled the backfire.js code from the github repo:

https://github.com/firebase/backfire/blob/master/src/backfire.js

and put it in our /app/lib directory

### browserify it

I removed the "use strict" and changed the references:

    var _ = window._;
    var Backbone = window.Backbone;

to be 

    var _        = require('underscore');
    var Backbone = require('backbone');
    var Firebase = require('./firebase');

so that they work with our setup.

Then, we need to change the bottom of the file to use the module.exports

So at the bottom, add a `module.exports = Backbone.Firebase;` before the last line.

    })();

So it should be like this:

    module.exports = Backbone.Firebase;
    })();
