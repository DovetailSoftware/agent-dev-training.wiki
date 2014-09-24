Here is the solution to the Edit Modem homework:

### editModemTpl.hbs

```html
<div class="container">
  <div class="row">
    <div class="span6">
      <h2>Edit Modem</h2>

      <form id="create-modem-form">
        {{ editFor "deviceName" label="Device Name" }}
        {{ selectFor "deviceType" label="Device Type" listName="MODEM_TYPE" }}
        {{ selectFor "hostname" label="Host Name" listName="HOSTNAME" }}

        <div class="form-control pull-right">
          <button class="btn btn-primary btn-edit-modem">Save</button>
          <button class="btn btn-default btn-cancel-edit">Cancel</button>
        </div>
      </form>
    </div>
  </div>
</div>
```

### editModem.js

```js
define([
  'app',
  'jquery',
  'underscore',
  'backbone',
  'marionette',
  'hbs!templates/modem/editModemTpl'
],
function(app, $, _, Backbone, Marionette, editModemTpl) {
  'use strict';

  var Modem = Backbone.Model.extend({
    url: function() { return app.root + '/modems/' + this.id; }
  });

  var ModemView = Marionette.ItemView.extend({
    template: editModemTpl,

    behaviors: {
      Autofocus: {
        autofocus: '#deviceName'
      },
      DropdownPopulation: {}
    },

    events: {
      'click .btn-edit-modem': 'submit',
      'click .btn-cancel-edit': 'cancel'
    },

    submit: function(e) {
      e.preventDefault();

      // Save our data
      this.model.save({
        DeviceName: this.$('#deviceName').val(),
        DeviceType: this.$('#deviceType').val(),
        HostName: this.$('#hostname').val()
      }, {
        success: function(model, res) {
          // Route the user to the show page
          Backbone.history.navigate('modems/' + res.target.id, true);
        }
      });
    },

    cancel: function(e) {
      e.preventDefault();

      Backbone.history.navigate('modems/' + this.model.id, true);
    }
  });

  var Controller = Marionette.Controller.extend({
    show: function(region, id) {
      var modem = new Modem({ id: id });

      modem.fetch({
        success: function() {
          var modemView = new ModemView({ model: modem });

          region.show(modemView);
        }
      });

      return modem;
    }
  });

  var controller = new Controller();
  return controller;
});
```

### modemRouter.js

```js
define([
  'app',
  'jquery',
  'underscore',
  'marionette',
  'app/custom/createModem',
  'app/custom/editModem',
  'app/custom/showModem'
],
function(app, $, _, Marionette, createModem, editModem, showModem) {
  'use strict';

  var ModemRouter = Marionette.AppRouter.extend({
    appRoutes: {
      'modems/create': 'showCreate',
      'modems/:id/edit': 'showEdit',
      'modems/:id': 'showModem'
    }
  });

  var routerController = {
    showCreate: function() {
      createModem.show(app.mainRegion);
    },

    showEdit: function(id) {
      editModem.show(app.mainRegion, id);
    },

    showModem: function(id) {
      showModem.show(app.mainRegion, id);
    }
  };

  var modemRouter = new ModemRouter({ controller: routerController });
  return modemRouter;
});
```

### ModemEndpoint.cs

```cs
public AjaxContinuation put_custom_modems_Id(EditModemRequest request)
{
  var modem = new Modem
  {
    Id = request.Id,
    DeviceName = request.DeviceName,
    HostName = request.HostName,
    DeviceType = request.DeviceType,
    Status = "active"
  };

  var result = _repository.Save(modem);

  return new AjaxContinuation().ForSuccess(result).AddMessage("Modem edited.");
}

// ...

public class EditModemRequest
{
  public int Id { get; set; }

  [Required]
  public string DeviceName { get; set; }

  public string DeviceType { get; set; }
  public string HostName { get; set; }
}
```
