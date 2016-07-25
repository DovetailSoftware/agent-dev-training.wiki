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

### Javascript Files

```js
// EditModemView.js
import editModemTpl from 'templates/modem/editModemTpl';

var EditModemView = Marionette.ItemView.extend({
  template: editModemTpl,

  behaviors: {
    Autofocus: { autofocus: '#deviceName' },
    DropdownPopulation: {},
  },

  events: {
    'click .btn-edit-modem': 'submit',
    'click .btn-cancel-edit': 'cancel',
  },

  submit(e) {
    e.preventDefault();

    // Save our data
    this.model.save({
      deviceName: this.$('#deviceName').val(),
      deviceType: this.$('#deviceType').val(),
      hostName: this.$('#hostname').val()
    }, {
      success(model, res) {
        // Route the user to the show page
        Backbone.history.navigate(`modems/${res.target.id}`, true);
      }
    });
  },

  cancel(e) {
    e.preventDefault();

    Backbone.history.navigate(`modems/${this.model.id}`, true);
  },
});

export default EditModemView;

// EditModem.js
import Modem from 'app/custom/modem/models/Modem';
import EditModemView from 'app/custom/modem/views/EditModemView';

class EditModem {
  show(region, id) {
    const modem = new Modem({ id });

    modem.fetch({
      success() {
        const modemView = new ModemView({ model: modem });

        region.show(modemView);
      },
    });

    return modem;
  }
}

export default EditModem;
```

### ModemRouter.js

```js
// uncomment EditModem import and construction
// ...
  editModem(id) {
    this._editModem.show(app.layout.main, id);
  },
// ...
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
