FilterMaps are a data projection mechanism allowing the filter client to execute ad-hoc, paginatable queries against a pre-defined database query. Where ModelMaps can only be filtered by the C# code that is invoking them, FilterMaps are flexible and communicate their filterable facets to clients. This allows for a manipulation of the query constraints, sorting, and pagination by the front end.

## User Interface

This user interface in Agent 5 is what FilterMaps was built for. Notice how there are multiple potential entities whose count is retrieved.

![agent5console](http://cl.ly/image/0C1l21421m26/Image%202014-04-10%20at%209.51.58%20AM.png)

FilterMaps powers a flexible database query mechanism which allows users to define add, and remove filter facets. The front end UI for this consumes meta-data in the results which provide details about what result fields are filterable and sortable.

![addfacet](http://cl.ly/image/0U2G0w3H2l16/Image%202014-04-10%20at%209.54.50%20AM.png)

The filter results also include pagination details: total count of potential results, and which page of results have returned. The pagination interface uses this information to render paging controls automatically.

![pagination](http://cl.ly/image/0W1L272E0S1s/Image%202014-04-10%20at%209.57.17%20AM.png)

We also support using filter maps for single entities. The result set can be rendered anyway you wish. The full power of the filtering mechanism and and pagination works here as well.

![contactfilter](http://cl.ly/image/0V410J3p2T46/Image%202014-04-10%20at%209.59.02%20AM.png)

## FilterMap Code Example

### Back End
During development a `IFilterMap<TModel>` is created with `TModel` being the view model type that will be materialized from your database. Here is a very simple example:

```cs
[System.ComponentModel.Category("integration-test")]
public class ModemFilterMap : IFilterMap<ModemModel>, IMapFor<ModemModel>
{
	public IFilterMapConfig<ModemModel> Create(IFilterMapConfigFactory<ModemModel> mapConfigFactory)
	{
		return mapConfigFactory.Create("modem", c =>
		{
			c.SelectIdField("objid", s => s.DatabaseIdentifier);
			c.SelectField("hostname", s => s.HostName);
			c.SelectField("device_name", s => s.DeviceName);
		});
	}
}
```
An endpoint on the back-end uses this map to project three database fields. The front-end will identify which map to execute based on the `CategoryAttribute` applied to this class and the `TModel` type name. We will see this in action in a bit.

Before your assembly's filter maps will be visible to the application they need to be registered with the IoC container.

```cs
scan.ConnectImplementationsToTypesClosing(typeof (IFilterMap<>));
```
See `CoreRegistry.cs` for a detailed example of this.

This is all the back-end developer needs to do.

### Front End Interaction

Invoking the filter map is done via the front-end (eventually) using the `filterClient.js`. Here is an example request and details about the results.

```js
var request = {
  category: 'example',
  entity: 'modemmap',
  facets: [{
    key: 'HostName',
    operator: { key: 'Contains' },
    value: 'stanford'
  }],
  pagination: { pageSize: 5, page: 1 },
  sorts: [{ key: 'DeviceName', isAscending: true }]
};

var filterResult = filterClient.getEntityListing(request);

filterResult.results; // contains an array of TModels returned
filterResult.totalResults; // the total count of potential TModels for this query
filterResult.pagination; // paging details: pageSize, page, startRow, finishRow

// details about the configured filter facets and available facets to configure
filterResult.filterSpec;
```

Each bit of the result will be consumed by the front end view.
* The **totalResults** count will be displayed.
* The **results** array will go to a Backbone Collection for rendering.
* The **pagination** details will be consumed by the pagination module.
* Finally, the **filterSpec** will be used to render a view of the currently **configuredFacets** and if the user desires to add facets the **availableFacets** has all the details needed to do so.

## Terminology

We've thrown a lot of terms and code at you. Let's backup and define some things and how they map (no pun intended) to how you'll use FilterMaps.

### FilterMap

A filter map defines a mapping between the Clarify schema and an output model you wish to populate. Each field selected and defined becomes a facet of the FilterMap which can be "configured" to add constraints and sort orders to the query.

A filter map can have default constraints and sort orders defined. When the filter map is executed with no configured facets the defaults will be used.

A filter map needs to be registered with the IoC container for it to be found and put into the **FilterMapRegistry**

### Categories

A category is applied to each map. This category is part of the key to invoking a given map. You can have multiple FilterMaps in a category. This is used by the Agent 5 console to populate the counts for the current filter query.

![category-entities](http://cl.ly/image/1S1k2Q411Q3d/Image%202014-04-10%20at%2011.33.36%20AM.png)

The three entities you see here: Case, Subcase, and Solution get there counts (and their filter specifications) from invoking a FilterCategory request.

#### Sharing Filter Requests

The main reason Categories exist is to be able to re-use the current filter request across all the entities in a Category. This is very handy as the user can apply their current filter criteria to case, subcase, solutions with the click of a button. The execution engine ignores any facets that don't make sense for the current entity.

### Entity

When you define an **IFilterMap** of `TModel` the model becomes the second key to the identification of the filter map. Multiple entities can belong to the same category.

An array of these entities is returned with the execution results. The size of the result array is limited by the number of results returned or the pagination's page size.

Getting an entity down to the front end is the goal of the whole operation the rest is just support for ad-hoc filtering, pagination, and sharing queries across entities.

### Filter Specifications

To execute the filter map needs a specification. If none is provided defaults specified on the Map will be used. The specification is used to define which facets of the map should constrain the query (think SQL WHERE clauses) and how the results should be sorted (think SQL ORDER BY clauses).

#### Configured facets

Configured

A configured facet consists of the following:
 * a field key (Usually the Model property's localization key)
 * an operator (e.g. Equals, Contains, Today, many more)
 * a value (not always required)

#### Available Facets

Available facets are available for configuration. They have all of the information needed for the front end to present a UI for adding facets to the current query.

#### Operators

It also exposes all the potential operators to be applied to a facet configuration.


### FilterMapRegistry

At application startup the FilterMapRegistry is populated based on all the `IFilterMap`'s registered with the container. The registry is used to store specifications for each map. Basically the registry is a catalog of maps available for execution and the default specifications for their execution.

The FilterMap execution engine uses this registry as a quick lookup for details needed to find maps grouped by category and to execute filter maps when no specifications are given.

#### Container Registration

FilterMaps need a bit of IoC container registration for them to be found when the filter map subsystem is setup during application initialization. 

> If you are adding custom FilterMaps to Dovetail assemblies which already contain FilterMaps, you do not need to worry about this step. 

You'll need to have your StructureMap registry do a scan of your assembly.
```cs
Scan(scan =>
{
  scan.TheCallingAssembly(); 

  //required to pull custom filter maps into the IoC container
  scan.AddAllTypesOf<IFilterable>(); //your custom filterable domain entities
  scan.ConnectImplementationsToTypesClosing(typeof(IFilterMap<>)); //find your custom filtermaps
  scan.ConnectImplementationsToTypesClosing(typeof (IMapFor<>)); //for filtermap to domain entity mapping
}
```
The final three lines starting with `scan.` will ensure that that your custom filter maps are found and can be used.

## Endpoints

The filter maps are exposed to the front end using a handful of endpoints.

### POST /console/filters

Returns an array of all Categories and the URL to invoke them.

### POST /console/filters/{Category}

Optionally takes configured facets and sorts. If none are specified defaults are used.

Returns the results of executing the filter category

 * Total count of objects in this category for the current facet configuration
 * Entities - each entity returns: count, specification, and url to invoke the entity filter
 * Specification

The result of this endpoint is used to create the console entity tabs.

### POST /console/filters/{Category}/{Entity}

Optionally takes configured facets and sorts. If none are specified defaults are used.

Returns `IFilterResult<TModel>`

 * Total count of objects the current facet configuration
 * Pagination details
 * Results array of TModel entities.
 * Specification

This endpoint is used to populate a the console grid or the cards view under an entity filter.

### POST /console/filters/ids/{Category}/{Entity}

Note: This endpoints expects that you've defined one of your facets as the **Id** field via `SelectIdField`.

Optionally takes configured facets and sorts. If none are specified defaults are used.

Returns
 * Array of object ids matching the current facet configuration
 * Specification

## Filter Maps

We've already looked at a simple example of creating a FilterMap class. Let's dive into some features we haven't touched on yet.

### Create

This command starts the map and sets the current table's context

```cs
.Create("case", c => { ... });
```

### SelectField

Adds a potential filter facet and projects the result of this database field into the specified `TModel`'s property. The database field selected is relative to the current table.

```cs
c.SelectField("database_field", m => m.ModelProperty);
```

### Field

Adds a potential filter facet but does not select the data for this field from the database. You need to provide a localization key for this field for use by the front end.

```cs
c.Field("title", StringToken.FromKeyString("FIELD_KEY_TITLE", "Title"));
```

### Join / OuterJoin

You can, of course, join two tables together. Using this command changes the current table context to the target table of the join relation name.

```cs
c.Join("case_owner2user", user => { user.SelectField("login_name", m=>m.Login); });

c.OuterJoin("case_owner2user", user => { user.SelectField("login_name", m=>m.Login); });
```

In this example we are joining to `table_user` and then selecting a field `login_name` which gets mapped to the **Login** property.

The only difference between these two commands with be that **Join** does an INNER JOIN between the tables and **OuterJoin** results in a LEFT OUTER JOIN between the parent and the child table of the relation.

### TransformResult

If for some reason you need to manipulate the output model being projected. You can define a transform lambda which will receive the model and can use any services the FilterMap takes a dependency on to transform the output.

```cs
c.TransformResult(result =>
{
	var listing = (CaseListing) result;
	listing.Priority = _gbstListSourcePolicy.GetListItemText(priorityApplicationList, listing.Priority);
});
```

In this example from `CaseFilterMap.cs` we are transforming the **Priority** property of the output model with a localized value.

### SelectIdField

There is a model map feature where you can ask for just the ids of all the entities matching a specification rather than materializing all of the model objects. To use this mechanism you must define a **SelectIdField** for the map being invoked.

Otherwise, there is no difference between a **SelectIdField** and a **SelectField**

```cs
c.SelectIdField("id_number", m => m.Id);
```

## Testing

You may want to test your filter maps on the back end. See `case_filter_builder_with_numeric_sorting.cs` for an example of integration testing your FilterMaps.

## Saving Queries

The console has a feature where we allow the user the customize a "canned" FilterMap and we then let them name their configured facets and sorts and save them to the database. These queries appear in the TOC (table of contents) of the console.

What happens behind the scenes is the configured facets (key, operator, value) and sort values are saved to a database table using `IQueryRepository`.

## Frontend Activation

To leverage this backend filtering mechanism, Agent 5 has a component called
`entityFilterManager`. This is the main component that is needed to enable
filtering a list on the client side. There multiple examples of it being used in
Agent 5, including the Subcase listing under a case, the Case listing under a
contact, the Contact listing under a Site, and a few others. Let's walk through
an example of how to enable this filtering.

First, we need to include the entityFilterManager in our dependencies:

```js
define([
  // ...
  'app/core/entityFilterManager',
  // ...
],
function(/*...*/, EntityFilterManager, /*...*/)) {
```

Notice that EntityFilterManager is capitalized in the parameter list. While this
doesn't change the functionality at all, it is used to represent that the object
injected into your module is not an instance of a class like usual (for example,
we usually return an instance of our controller), but rather the actual class.
This means we will need to create our own instance of it before using it.

```js
var Controller = Marionette.Controller.extend({
  initialize: function() {
    this.entityFilterManager = new EntityFilterManager();
  },
```

Now that we have an instance to work with, we need to listen for the
`list:updated` event. The EntityFilterManager triggers this anytime the list of
items should be updated (for example, when the user adds a filter).

```js
  show: function(region, options) {
    // This is the collection of items that can be filtered
    var myCollection = new MyCollection();
    // ...

    this.listenTo(this.entityFilterManager, 'list:updated', function(results, count) {
      // Update the collection with the new list of results
      myCollection.reset(results);
    });

    // ...
```

Next, we need to render the filter manager in the desired region:

```js
    this.entityFilterManager.show(this.layout.filters, {
      category: 'entity', // Almost always 'entity'
      entity: 'case', // The type of the filter map this should be associated with

      // You can also pass in any filter that should automatically be applied
      facets: [{
        key: 'ContactDatabaseIdentifier',
        operator: { key: 'Equals' },
        value: contactId
      }, {
        key: 'Created',
        operator: { key: 'WithinLastDays' },
        value: 30
      }]
    });
  } // end of 'show()'
```

The frontend has now enabled filtering on the specified entity. The rest is
handled by the entityFilterManager.

### Advanced

For more advanced requirements, there are some helper methods that enable fine-
tuning the entityFilterManager to your needs.

First, there might be times where you don't want the user to be able to sort by
all possible fields, either because the user won't understand what the value
represents (i.e. a databaseIdentifier) or because there is no reason to be
able to filter by the key (i.e. filtering by contactId when viewing cases for a
specific contact). To handle this, you can call the `setFilteredKeys` method and
pass in an array of keys that shouldn't be presented to the user. Do this
anytime before calling `show` on the entityFilterManager.

```js
this.entityFilterManager.setFilteredKeys([
  'ConditionValue',
  'ContactDatabaseIdentifier',
  'DatabaseIdentifier',
  'Entity',
  'SiteDatabaseIdentifier'
]);
```

As discussed before, there are some filters that you want to restrict the user
from being able to remove. In certain cases, the text that the user sees may not
be very helpful. For example, the filter might be 'ContactDatabaseIdentifier is
equal to 2365845', but that may not help the user understand what the filter is
actually doing. It would be more descriptive if the filter said 'Contact Name is
equal to Hank'. In these cases, you can call `setRequiredFieldValues` and pass
in the string you want to override the required facet text with.

```js
this.entityFilterManager.setRequiredFieldValues('Contact Name is equal to Hank');
```

## FAQ

### Why have a separate data projection mechanism?

Filter Maps have some nice features that ModelMaps hold a candle to, but they have some big limitations as well.

#### Better

* Pagination support
* Filterable and sortable facets are discoverable by the front end.
* Multiple maps can be grouped into Categories.
* Dynamic SQL. This improves on ModelMap in that all fields can be filtered **not** just fields on the "base table" of the map.
* Maps can be "joined" to other maps. See `TagCaseFilterMap`

#### Worse

* No child object support.
* A bit harder to wrap your head around. Also the back end code is quite complex.

### What happens at the database level?

From the database point of view the end result of a filter map request is a dynamically generated SQL query which is then projected into the output model. Unlike ModelMap only SQL is generated with gives us more power to do Inner and Outer joins and constrain the query on any field that is selected or referenced in the FilterMap.

### Why do I see that sometimes facets are marked as in-active?

When a filter request is executed with a configured facet that does not make to any facets on the FilterMap being executed. That facet is still round tripped into the response as a configured facet but this facet is marked with a status of **in-active**.

### Why do I see that sometimes facets cannot be removed?

It is possible to configure a facet as required which informs the front-end that this facet cannot be removed from the query. An example of this happens when you run a tag FilterMap.

```cs
tag.Field("title", CoreMessageKeys.TAG_NAME).Required();
```

The tag FilterMap's title field is required because if you removed it the whole point of this filter goes away.

You see a similar thing on individual Entity filters. On the site page there is a contacts FilterMap which marks the current contact as a required facet.

### Can I support filtering using an Application List?

Facets can be configured to have a list of expected values which are sourced from Application Lists. These expected values will be used by the front end to populate drop down selections for the filter value.

In this snippet from `CaseFilterMap.cs` the **Priority** facet is defined by Joining across the **respprty2gbst_elm** relation and receives a list of values from an `IApplicationList`

```cs
var priorityApplicationList = _gbstListSourcePolicy.Get(new ListRequest(ListNames.Priority));
c.Join("respprty2gbst_elm", p => p.SelectField("title", m => m.Priority).Values(() => priorityApplicationList));
```

#### Next: [Entity Search](https://github.com/DovetailSoftware/agent-dev-training/wiki/Backend--Entity-Search)
