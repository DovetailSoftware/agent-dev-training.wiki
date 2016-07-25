In this exercise, we will build the frontend for creating and showing a Modem object. This will cover the following topics:

- Routing on the frontend
- Creating a form
- Using Handlebars helpers
- Submitting data to the server
- Fetching data from the server
- Rendering templates

## Globals

Agent makes some library references global by default so that they don't need to be imported into every file. A full list of these can be seen in`webpack.config.js` in the `webpack.ProvidePlugin` declaration. Some globals include:

- Backbone
- Marionette
- _ (lodash)
- $ (jquery)
- agentLang (localization helper)

There is no need to import these variables in custom files because they are automatically accessible.

## Creating a Modem

### The Template

When creating a new page, the easiest place to start is the template. This helps you figure out what data you need and what interactions will be available to the user. Once these requirements are established, then you can create a module that enables that functionality. Let's see what a create modem template would look like:

```html
<div class="container">
  <div class="row">
    <div class="span6">
      <h2>Create Modem</h2>

      <form id="create-modem-form">
        {{ editFor "deviceName" }}
        {{ selectFor "deviceType" listName="MODEM_TYPE" }}
        {{ selectFor "hostname" listName="HOSTNAME" }}
        <button class="btn btn-primary btn-create-modem">Save</button>
      </form>
    </div>
  </div>
</div>
```

Here we are introduced to a Handlebars concept called "Helpers". Helpers allow for executing custom code inside a template. This custom code can determine what to render depending on certain values given. For example, `{{ editFor "deviceName" }}` will create a simple `label` and `input` for the property "deviceName".

```html
<div class="control-group">
  <label for="deviceName" class="control-label">Device Name</label>

  <div class="controls">
    <input id="deviceName" class="input-block-level" type="text" name="DeviceName" value>
  </div>
</div>
```

`{{ selectFor "deviceType" listName="MODEM_TYPE" }}` will create a `select` for "deviceType" that will be populated by the entries in the list "MODEM_TYPE". The helper files contain documentation on what options they take and how to use them.

### Model

Each object should live in it's own file. This allows for easy reuse of code and easy testability. It is recommended to use the default export when exporting the desired object.

Our model for this is going to be simple. We only have three properties and none of them need any default values since the user will fill the values in. The one thing we need to handle is which url to POST to when we save our model:

```js
// Modem.js file
import app from 'app';

const Modem = Backbone.Model.extend({
  // The url property can either be a string or a function. We use a function here because when the
  // model is first defined, 'app.base' is not set. Only
  // during runtime is this variable set
  url: () => `${app.base}/modems`,
});

export default Modem;
```

### View

Next, let's build our Marionette view that will be responsible for rendering the template and handling any user interaction (such as clicking the save button):

```js
import createModemTpl from 'templates/createModemTpl';

const CreateModemView = Marionette.ItemView.extend({
  template: createModemTpl,

  behaviors: {
    DropdownPopulation: {},
  },

  events: {
    'click .btn-create-modem': 'submit',
  },

  getData() {
    return {
      deviceName: this.$('#deviceName').val(),
      deviceType: this.$('#deviceType').val(),
      hostName: this.$('#hostname').val(),
    };
  },

  submit(e) {
    e.preventDefault();

    // Get data from the DOM
    const data = this.getData();

    // Save our data
    this.model.save(data, {
      success(model, res) {
        // Route the user to the show page
        Backbone.history.navigate(`modems/${res.target.id}`, true);
      },
    });
  },
});

export default CreateModemView;
```

### Controller

Our controller will be a simple one that contains a basic `show` method:

```js
import Modem from 'app/custom/modem/models/Modem';
import CreateModemView from 'app/custom/modem/views/CreateModemView';

class CreateModem {
  show(region) {
    const modem = new Modem();
    const modemView = new CreateModemView({ model: modem });

    region.show(modemView);

    return modem;
  }
}

export default CreateModem;
```

## Showing a Modem

Now that we've created a modem, we need to display this information to the user. To do this, we'll use a couple of new techniques so that we can get a better handle on how to use them. This includes using a Marionette [LayoutView](http://marionettejs.com/docs/marionette.layoutview.html) and a Marionette [AppRouter](http://marionettejs.com/docs/marionette.approuter.html).

### The Templates

To show the new modem information to user in a clear manner, we're going to split up its data between different templates. This will make it easier to move certain details to a different part of the page if you want the layout to change. Keep in mind this is a simple object so these two templates could be combined, but this is also a great way to get introduced to the power of regions.

First, let's make our Header template. This will contain the Modem name and the Host name of the Modem:

```html
<h3 class="itemsHeader">Modem: {{ deviceName }} installed on {{ hostName }}</h3>
```

Now let's make our Details template. This will contain any other details about the modem, such as the device type and status:

```html
<table class="table table-condensed table-striped table-border modem-details">
  <tbody>
    <tr>
      <td class="md"><strong>Device Type</strong></td>
      <td class="state">{{ deviceType }}</td>
    </tr>

    <tr>
      <td class="md"><strong>STATUS</strong></td>
      <td class="status">{{ status }}</td>
    </tr>
  </tbody>
</table>
```

Lastly, let's create a parent template that will give us DOM elements that we
can use to put these Header and Details templates inside of:

```html
<div id="show-modem" class="content">
  <div class="header" />

  <div class="row-fluid">
    <div class="details span4 padded-wrapper" />
  </div>
</div>
```

This is just an empty template as far as content goes, but it gives us some
elements that we can attach regions to later on, specifically '.header' and
'.details'.

### Model

Since we have already created a Modem Model, we can simply reuse that model for this purpose as well.

### LayoutView

A LayoutView is simply and ItemView with functionality added to create Regions.
The way you create these regions is by passing a `regions` hash to the Layout
where the key is going to be the attribute name and the value is the DOM
selector for the element in the Layout's template the region should bind to:

```js
import modemLayoutTpl from 'templates/modem/modemLayoutTpl';

const ModemLayout = Marionette.LayoutView.extend({
  template: modemLayoutTpl,

  regions: {
    details: '.details',
    header: '.header',
  },
});

export default ModemLayout;
```

Layout regions cannot be accessed until after the Layout has been rendered, so do not try to manipulate those regions before then.

### Other Views

```js
// HeaderView.js
import modemHeaderTpl from 'templates/modem/modemHeaderTpl';

const HeaderView = Marionette.ItemView.extend({
  className: 'page-header',
  template: modemHeaderTpl,
});

export default HeaderView;

// DetailsView.js
import modemDetailsTpl from 'templates/modem/modemDetailsTpl';

const DetailsView = Marionette.ItemView.extend({
  template: modemDetailsTpl,
});

export default DetailsView;
```

### Controller

```js
import app from 'app';
import DetailsView from 'app/custom/modem/views/show/DetailsView'
import HeaderView from 'app/custom/modem/views/show/HeaderView'
import Modem from 'app/custom/modem/models/Modem';
import ModemLayout from 'app/custom/modem/views/show/ModemLayout'

class ShowModem {
  show(region, id) {
    var self = this;

    const modem = new Modem({ id });

    modem.fetch({
      success() {
        // Global event that changes the title of the document
        app.vent.trigger(app.Events.SET_TITLE, modem.get('deviceName'));

        // Create and render the layoutview
        const layout = new ModemLayoutView();
        region.show(layout);

        // We now have access to that layout's regions, so we render our other
        // views inside those regions
        const headerView = new HeaderView({ model: modem });
        layout.header.show(headerView);

        const detailsView = new DetailsView({ model: modem });
        layout.details.show(detailsView);
      },
    });
  },
}

export default ShowModem;
```

## Routing

The last thing we need to handle is the frontend routing. Backbone has a built- in routing mechanism that we can leverage to add our own routes. Frontend routing allows for seemless transitions between views without having the entire page flash and reload like normal routing. In order to create new routes for our modem feature, we're going to create separate module that is specifically for handling routing. Let's jump into what that looks like:

```js
import CreateModem from  'app/custom/modem/CreateModem';
// import EditModem from 'app/custom/modem/EditModem';
import Show from 'app/custom/modem/ShowModem';

const ModemRouter = Marionette.AppRouter.extend({
  routes: {
    // The order of these is important. It should got from most-specific to least-specific
    'modems/create': 'createModem',
    'modems/:id/edit': 'editModem',
    'modems/:id': 'showModem'
  },

  initialize() {
    this._createModem = new CreateModem();
    // this._editModem = new EditModem();
    this._showModem = new ShowModem();
  },

  createModem() {
    this._createModem.show(app.layout.main);
  },

  editModem(id) {
    // Homework assignment
  },

  showModem(id) {
    this._showModem.show(app.layout.main, id);
  },
});

// Register the routes with Backbone.history
new ModemRouter();
```

When defining a router, you need to give it the routes it is responsible for. In this case, it is responsible for 3 routes: `modems/create`, `modems/:id/edit`, and `modems/:id`. There are a couple of things to note here.

First, notice that two of the routes have a `:` in their path. The `:` means "treat this part of the path as a variable". That means `modems/123` and `modems/something` would both be handled by the `modems/:id` route.

The second note is that the `modems/create` route are defined before `modems/:id`. That's because if it was defined after, the `modems/:id` route would actually catch a navigation to 'modems/create' and treat 'create' as the `:id`.

Note, the `app.layout.main` is the main region of the entire application set up in app.js.

## Homework

Now that we've set up being able to create and show a Modem, let's build a
module that is responsible for editing a modem. Here are a couple of things to
keep in consideration as you solve this:

1. I should be able to navigate from the showModem page to the editModem page
2. When presented with the edit modem form, all the fields should be filled in
  with the existing data of the modem. Hint: read the editFor and selectFor
  documentation for help on setting default values.
3. I should be able to click a button to save my changes and be automatically
  navigated back to the showModem page
4. I should be able to cancel my changes and be automatically navigated back to
  the showModem page
5. If I refresh the edit form, nothing should change and I should be presented
  with the same form and data as if I navigated there from the showModem page.
  Keep in mind that a refresh will completely reload the app and all your modem
  data will be lost. Think of a way to get that data back once the app has
  reloaded.

#### [Solution](https://github.com/DovetailSoftware/agent-dev-training/wiki/Homework-Frontend--Modem-Exercise-Solution)
#### [Return to Overview](https://github.com/DovetailSoftware/agent-dev-training/wiki/Overview)
