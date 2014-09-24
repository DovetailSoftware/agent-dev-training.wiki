Customers wishing to customize functionality from Agent'5 baseline feature set are welcome to do so. We are planning on releasing new versions of Agent frequently and you'll want to create your customizations in a way that makes it easy to avoid conflicts between how changes to Agent's baseline impact your custom code. 

## Avoid editing existing baseline files

The fewer baseline files you modify the better as merging customizations with changes to baseline will be easier. Here are some tips.

### Do not append customizations to baseline files  

* Need to enhance a C# class? Create a new class and reference your new type in the baseline code. 
* Need to write new back end unit tests? Create new test classes.
* Same advice goes for Javascript. Create new modules and reference them for baseline code.

## Add new user interfaces to the Custom bottle

Your new custom server side code, tests, javascript modules, and templates need to go somewhere. We have created a `custom` project where this new content can be placed. This will keep your custom code separate from baseline code and keep your support or console pages getting too big as they take on your new custom views. 

### When to rake

When adding new content to a bottle project before it is ready to be served you'll need to run a rake task before it will be ready for testing. `rake bottle_custom` or a full `rake` will ensure new contents to the custom bottle project are ready to test. Subsequent edits to the content files do not require a `rake` 

## Adding a field to an existing UI

This usually involves a small customization to the server-side model being presented and an update to the model map responsible for projecting data into the model. On the front-end you'll need to then update the templates responsible for the view to include the new field. Our [Case Customization Example](https://github.com/DovetailSoftware/agent-dev-training/wiki/Case-Customization-Example) discusses this scenario.

## Adding a new user interface to an existing view

You might want to add a region to an existing user interface. The best way to do this without impacting the baseline code is to encapsulate the new user interface into its own Javascript module. The only edits to baseline code is adding region to the current layout for your module to render into and finally a call to your module's `show` method giving it the region you created and the data the module needs. 

This pattern is in use a lot amongst our baseline code. For a great example take a look at how the show case module `case.js` integrates with the customer view `customer.js` on the left rail of the show case page. 

### Layout

First there is a hook created for the customer section in the layout template `caseLayoutTpl.hbs` and the `CaseLayout` view in `case.js`. Take a look at Marionette [Layouts](http://marionettejs.com/docs/marionette.layoutview.html) and [Regions](http://marionettejs.com/docs/marionette.region.html) for more details about how this works.

### Module dependency

The customer view is contained in the `customer.js` module which `case.js` takes a dependency on. We use [RequireJS](http://requirejs.org/) for a module system. Look at the dependency array of the `define` call at the top of `case.js`. You'll see the customer module's path is defined in the array with a corresponding argument in the following callback function. 

### Showing the show

The show method of `case.js` calls the customer module's show giving it the region of the layout.

```js  
  customer.show(self.layout.customer, kase); 
```

The second argument to the customer show method is the case model object (spelled kase because case is a reserved word). This is how we pass the customer data to the module. The customer module knows that the show case model contains details about the case's contact.

### Custom data for custom modules

Your custom user interface will likely need data that is not present on the existing model your working with. You have two choices for getting new data into your custom module. 

* You can either edit the baseline model to include a property for your custom data. You would also then need to ensure that this property is populated by the back end endpoint. This usually involves editing the output model of the endpoint and the model map used to [project data into that output model](https://github.com/DovetailSoftware/agent-dev-training/wiki/Data-Projection).
 
* Another way to accomplish the same thing would be to have your custom module do another AJAX request based on the current object's identifier. 

Based on the customer module example above your module would be invoked with only the 

```js  
  myCustomModule.show(self.layout.customModule, kase.id); 
```

The show method of your custom module would do an AJAX request for the data required by that section of the page. This second option has the advantage in that it affects less baseline code. You how ever have to do a bit more work creating a new endpoint to handle the AJAX request.