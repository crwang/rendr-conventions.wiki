Retrieving and using a template: 

The template would be located in app/templates/employees/partials/item

This should be able to be called anywhere, I'm using it in the view

    var template = this.app.templateAdapter.getTemplate('employees/partials/item'),
        html = template({
            name: 'Hello'
        });
    this.$('#somewhere').append(html);
