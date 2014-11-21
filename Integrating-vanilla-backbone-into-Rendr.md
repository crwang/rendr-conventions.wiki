
# Introduction

This document details how we are currently integrating vanilla backbone into Rendr.

Because we are using some client-side technologies like backfire that depend on backbone, we want to add these into Rendr, but outside the typical Rendr flow.

This document details how we have decided to add in backbone into Rendr.

# Directory Structure

We created a new folder called /app/bb where we have:

    ├─┬ app
    │ └─┬ bb
    │   ├── collections
    │   ├── models
    │   ├── templates
    │   └── views
    │   
    │   
    ... existing Rendr structure
    │ ├── collections
    │ ├── controllers
    │ ├── lib
    │ ├── models

# Sample Code


## Models

This would be in /app/bb/models/apple.js

    var Backbone = require('backbone');

    module.exports = Backbone.Model.extend({});
    module.exports.id = 'Apple';

## Collections

This would be in /app/bb/collections/apples.js.

We may want all these to be included on the client-side only since we're not using them on the server.

    var CartItem = require('../models/apple'),
        isServer = (typeof window === 'undefined'),
        Backbone = require('backbone');

    // Only add this for the client side.
    if (!isServer) {
        Backbone.Firebase = require('../../lib/backfire.js');

        module.exports = Backbone.Firebase.Collection.extend({
            model: CartItem,
            firebase: new Firebase('https://xxxxxxx' + '/temp')
        });
        module.exports.id = 'CartItems';
    }

## Templates

/app/bb/templates/apples/item.hbs

    <div>
    {{price}}
    </div>    
    <div>
    {{color}}
    </div>

## Views

    var _ = require('underscore'),
        Handlebars = require('handlebars'),
        Backbone = require('backbone'),
        isServer = (typeof window === 'undefined'),
        $;

    if (!isServer) {
        Backbone.$ = window.$ || require('jquery');
        $ = Backbone.$;
    }

    module.exports = Backbone.View.extend({
        tagName: 'div',
        templateName: 'bb/apples/item', // This is important, for now we don't have a mechanism to derive it.

        initialize: function(model) {
            // TODO: move this into a base view.
            if (!isServer) {
                this.templateAdapter = require('rendr-handlebars')({entryPath:''});
                this.template = this.templateAdapter.getTemplate(this.templateName);
            }
            this.model = model;
            if (this.model) {
                this.listenTo(this.model, 'change', this.render);
            }
        },

        render: function() {
            this.$el.html(this.template(this.model.toJSON()));
            return this;
        },
    });
    module.exports.id = 'bb/apples/item';

# Compile the templates into our compiled Templates

## Edit the grunt file

Here, we add in the templates in our /app/bb/templates into our /app/templates/compiledTemplates.js as well.  We also strip out the 'app/bb/templates' and the 'hbs' so that our templates will have the bb/ in front of them to avoid naming collisions.

So, our template could be /app/bb/templates/apples/item.hbs and it can then be accessed as 'bb/apples/item'.

The crazy replace chain is messy and should be cleaned up in the future.

    handlebars: {                        
        compile: {
            options: {
                namespace: false,
                commonjs: true,
                processName: function(filename) {
                    return filename.replace('app/templates/', '').replace('.hbs', '').replace('app/bb/templates/', 'bb/').replace('.hbs', '');
                }
            },
            src:["app/templates/**/*.hbs", "app/bb/templates/**/*.hbs"],
            dest: "app/templates/compiledTemplates.js",
            filter: function(filepath) {
                var filename = path.basename(filepath);
                // Exclude files that begin with '__' from being sent to the client,
                // i.e. __layout.hbs.
                return filename.slice(0, 2) !== '__';
            }
        },
    },

