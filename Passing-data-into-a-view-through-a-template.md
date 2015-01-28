In our template we can do this

    {{view "addresses/form" hideName=true hideAddressType=true}}

Then, in our address form, we can access the data through `this.options` like this:

    getTemplateData: function() {
        var data = BaseView.prototype.getTemplateData.call(this);

        if (this.options.hideName) {
            data.hideName = true;
        }
        if (this.options.hideAddressType) {
            data.hideAddressType = true;
        }

        return data;
    },

Then, in our address form.hbs we can do this:

    {{#unless hideName}}
    <div class="row form-group">
        <label for="addressName" class="col-sm-3 control-label">Name <span class='require-mark'>*</span></label>
        <div class="col-sm-9">
            <input id="addressName" class="form-control" name="addressName" type="text" placeholder="Name" value="{{name}}">
        </div>
    </div>
    {{/unless}}