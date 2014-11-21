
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


## Model

This would be in /app/bb/models/apple.js

    var Backbone = require('backbone');

    module.exports = Backbone.Model.extend({});
    module.exports.id = 'Apple';

## Collection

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

## Template

/app/bb/templates/apples/item.hbs

    <div>
    {{price}}
    </div>    
    <div>
    {{color}}
    </div>

## View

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

        initialize: function(model) {
            this.model = model;
            if (this.model) {
                this.listenTo(this.model, 'change', this.render);
            }
        },

        render: function() {
            // FIXME: add in the real way we're getting the template here.
            var template = Handlebars.compile('<div>{{color}}</div>');    
            this.$el.html(template(this.model.toJSON()));
            return this;
        },
    });
    module.exports.id = 'bb/apples/item';


