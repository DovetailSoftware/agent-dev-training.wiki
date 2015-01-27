Views drive the visual part of the app, the UI. There are multiple types of
views available through Marionette, including the [ItemView](http://marionettejs.com/docs/marionette.itemview.html),
the [CollectionView](http://marionettejs.com/docs/marionette.collectionview.html),
the [CompositeView](http://marionettejs.com/docs/marionette.compositeview.html),
and the [LayoutView](http://marionettejs.com/docs/marionette.layoutview.html).

To get more experience with this, let's add a new feature called "Modem" to
Agent 5. For our Modem feature, we will use Marionette's ItemView to drive
rendering our template.

Agent 5 uses [Handlebars](http://handlebarsjs.com/) as its templating engine.
Handlebars, like most templating engines, is based on HTML and adds
functionality on top of it. Here's an example of a Handlebars template:

```html
<div class="{{ customClass }}"> Hello {{ name }}</div>

{{#if age}}
<p>You are {{ age }} years old</p>
{{/if}}
```

Remembering from our Introduction, variables are surrouned by curly brackets.
Also, there's another Handlebars feature exampled, the helper
`{{if <variable>}}`. Helpers allow custom functionality to be run while the
template is compiling. In this case, we're simply checking if `age` exists and
if so, rendering a message that includes the age.

Helpers can add elements to the DOM, determine which element to render and many
other things. We will use multiple custom helpers as we build out our Modem
views.

## New Model Form

The first step in adding our Modem feature is enabling the creation of one. In
order to do this, a new Modem view and new Modem template need to be created.
Let's tackle the template first:

### Template

```html
<div class="new-modem">
  <form id="new-modem-form">
    {{ editFor "deviceName" }}
    {{ selectFor "deviceType" listName="MODEM_TYPE" }}
    {{ selectFor "hostname" listName="HOSTNAME" }}
    <button id="btn-save-modem">Save</button>
  </form>
</div>
```

We've introduced two new helpers that are used quite often throughout Agent 5:
`editFor` and `selectFor`. An `editFor` will create a label and input field for
the given property. Other options can be overriden and are documented in the
helper's file. The `selectFor` will create a label and dropdown menu for the
given property. It takes an additional piece of information, `listName`. This is
the name of the Clarify list the dropdown is based off of. With a little bit of
wiring up, Agent 5 will query the backend for that list and automatically
populate the dropdown with the correct values. As with the `editFor` helper, the
`selectFor` has other options that can be overridden and are documented in its
file.

### View

Now that we have a template, let's create a View that will be responsible for
rendering and handling interactions with it.

First, the Require.js setup:

```js
define([
hbs!newModemTpl // Special Require.js helper syntax
],
function(newModemTpl) {
  'use strict';
```

Next our view:

```js
  var NewModemView = Marionette.ItemView.extend({
    template: newModemTpl,
```

We need to associate an event (user clicking "Save" button) to an action:

```js
    events: {
      'click .btn-save-modem': 'save'
    },

    save: function(e) {
      e.preventDefault(); // Block browser from doing default action

      // Submit the form using the jquery.form plugin's 'ajaxSubmit' function
      this.$('#new-modem-form').ajaxSubmit({
        success: function() {
          // Do something when we get response back from server
        }
      });
    }
  });
```

Then create our standard controller and router and return the controller so that
require.js has an object to inject into other modules:

```js
  // Create basic controller that will render the view in 'show'
  var Controller = Marionette.Controller.extend({
    show: function(region) {
      var newModem = new NewModem();
      var newModemView = new NewModemView({ model: newModem });

      region.show(newModemView);

      return newModem;
    }
  });

  // Create a router to handle the new route
  var Router = Marionette.AppRouter.extend({
    appRoutes: {
      'modem/new': 'show'
    }
  });

  // Instantiate the controller and router
  var controller = new Controller();
  var router = new Router({ controller: controller });

  return controller;
});
```

### Behaviors

Marionette [Behaviors](http://marionettejs.com/docs/marionette.behavior.html) are a method for adding in shared pieces of functionality
that you want to add to a given view. It is simple to add in a behavior to your
view and we've provided several behaviors to help. The list of behaviors is
added right into your View when defining it. Each behavior may or may not take a
variable being passed to it in the object that is paired with it in the behavior
object.

```js
var MyView = Marionette.ItemView.extend({
  behaviors: {
    Autofocus: {
      autofocus: '#status'
    },
    DropdownPopulation: {}
  }
});
```

#### AllowRoles

In your view, an element can be disabled based on user permission by using the
AllowRole behavior. For more information about this, see [Access Control](https://github.com/DovetailSoftware/agent-dev-training/wiki/Scenario--Access-Control).

```js
var MyView = Marionette.ItemView.extend({
  behaviors: {
    AllowRoles: {}
  }
});
```

```html
<input type="text" data-privilegesRequired="Admin">
```

#### Autofocus

In your view, add Autofocus to the behaviors list with the autofocus option set
to the selector of the element that you want to be autofocused when the template
renders.

```js
var MyView = Marionette.ItemView.extend({
  behaviors: {
    Autofocus: {
      autofocus: '#status'
    }
  }
});
```

```html
<input type="text" id="status">
```

#### Avatarization

In your view, add Avatarization to the behaviors list with the option
avatarization set to '{size: '{pixel size of the avatar}'}' to avatarize img
elements under an element with the class 'gravatar' in the template.

```js
var MyView = Marionette.ItemView.extend({
  behaviors: {
    Avatarization: { size: 80 }
  }
});
```

```html
<div class="a5-avatar-large">
  <img class="a5-avatar-img" data-email="{{ email }}">
</div>
```

#### DatePicker

This allows automatic setup and update between the view's model and the date
picker in the template. It also handles translating UTC times to localized dates
for the view. To enable this, add the behavoir to your view, and your template
should have a dateFor helper used in it. The property name of the dateFor will
correspond to the model's attribute name that is synchronized with it.

```html
{{ dateFor "startDate" }}
```

```js
behaviors: {
  DatePicker: {}
},

// ...

model.get('startDate') // current value of datepicker
```


#### DropdownPopulation

If you have dropdowns in your view that must be populated with a clarify list
(for example, using the 'selectFor' handlbars helper), enable this feature to
automatically set up the dropdowns with the lists in your view, add
DropdownPopulation to the behaviors list.

```js
var MyView = Marionette.ItemView.extend({
  behaviors: {
    AllowRoles: {}
  }
});
```

```html
{{!-- hierarchical list --}}
{{ selectFor "status" listName="Closed"}}

{{!-- single level list --}}
<select id="emailType" class="single-level span6" data-list-name="Email Types" name="EmailType"></select>
```

#### Markdown

Uses the CommonMark spec and GitHub flavored markdown styles

Any Markdown container element needs to have the class `a5-markdown` to
apply the proper CSS for images, tables, etc

```js
behaviors: {
  Markdown: {
    // Array of attributes that exist on the model to be parsed
    renderAttrs: ['attr1', 'attr2'] ,

    // Array of selectors that exist in the view that should be parsed
    renderTargets: ['.elem1', '.elem2']
  }
}
```

Note on `renderAttrs`
  - This should be used for cases where you want to avoid a FOUC (flash of unstyled content)
  - In order to render the html properly you must triple escape the attribute
    in the template, i.e. `{{{ attr1 }}}`. This will print out the html
    unescaped to the page.
  - Because this updates the model value, you should not present this
    directly to the user for editing

#### MaxLengths

If there is an input that requires a max length, add this behavior. This method
will then look through the context's DOM for inputs that contain attributes of
'data-field-name' and 'data-object-name', and will pull those values to query
the maxlength from the backend.

```js
behaviors: {
  MaxLengths: {}
}
```

```html
<input type="text"
       id="new-query-title"
       class="input-xlarge"
       placeholder="{{$ QUERY_TITLE }}"
       value="{{ title }}"
       data-field-name="title"
       data-object-name="filter_query">
```

#### ModalEscape

Used to handle modal ESC keyboard shortcut.

```js
behaviors: {
  ModalEscape: {}
}
```

#### Momentization

Change system times into moment strings like '4 days ago'

```js
behaviors: {
  Momentization: {}
}
```

```html
<span class="date-ago">{{ created }}</span>
<span class="time-format">{{ when }}</span>
<span class="date-format">{{ start }}</span>
<span class="utc-date-format">{{ start }}</span>
```

#### TimePicker

If you have time pickers on your form (for example, using the 'timeFor' handlebars helper), enable this feature to automatically set them up.

```js
behaviors: {
  TimePicker: {}
}
```

```html
<input type="text" id="time" class="input-small time-picker" value="{{ time }}">
```

#### Next: [Automation](https://github.com/DovetailSoftware/agent-dev-training/wiki/Frontend--Automation)