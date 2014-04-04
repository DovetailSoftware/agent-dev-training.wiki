
In this lesson we will add an endpoint and front end for viewing a child relationship a Modem and User entities. We will be introducing the following concepts: 

* Projecting data into a view model using `MapMany` to populate an array property.
* Backbone Collections
* Marionette Collection Views
* Shaping the collection's data using `parse`

## Schema script 

For this exercise we'll be expecting this Many To Many relation to exist between the Modem and User tables. 

Here is a snippet of [Dovetail SchemaEditor's](http://dovetailsoftware.com/clarify/developer-tools/schemaeditor/) SchemaScript XML to [add a relation](https://support.dovetailsoftware.com/documentation/SchemaEditor/2.3.3/html/2503.htm).
 
```xml
<addRelation name="modem2user" table="modem" inverseRelationName="user2modem" inverseTable="user" type="ManyToMany"/>
```

Learning Schema Editor is not in the scope of this lesson but if you want to learn more or download the application please [visit our support site](https://support.dovetailsoftware.com/selfservice/products/show/SchemaEditor).

## Test Modem and MTM data 

```sql
INSERT INTO table_modem VALUES(1, 'Smart Modem 1200', 'Hayes Compatible', 'active', 'akebono.stanford.edu', 1)

-- relate modem 1 to login 'annie' and 'hank'
-- NOTE the MTM table name may be different for your database

DELETE FROM mtm_user125_modem0
INSERT INTO mtm_user125_modem0 VALUES(1,(Select objid from table_user where login_name = 'annie'))
INSERT INTO mtm_user125_modem0 VALUES(1,(Select objid from table_user where login_name = 'hank'))
```

## Add GET modem users endpoint

We will create an output model representing a Modem and it's many Users. The model map will be for the output model starting with the Modem and then `MapMany` **ModemUsers** with just enough data for our view.

```cs
public class ModemUser
{
	public int Id { get; set; }
	public string Name { get; set; }
	public string Phone { get; set; }
	public string Email { get; set; }		
}

public class ModemUserModel
{
	public int Id { get; set; }
	public ModemUser[] Users { get; set; }
}
```

### Creating a MapMany model map

You have your view model created and now we need to make a **ModelMap** to populate it. You'll need to start at the `modem` table because we will be querying this model by modem's `objid`. Then, ``MapMany`` will define how the `Users` property gets populated by traversing the `modem2user` relation. 

```cs
public class ModemUserModelMap : ModelMap<ModemUserModel>
{
	protected override void MapDefinition()
	{
		FromTable("modem")
			.Assign(d => d.Id).FromIdentifyingField("objid")
			.MapMany<ModemUser>().To(d=>d.Users).ViaRelation("modem2user", user => user
				.Assign(d => d.Id).FromFields("objid")
				.ViaRelation("user2employee", employee => employee
					.Assign(d => d.Name).FromFields("first_name", "last_name")
					.Assign(d => d.Email).FromField("e_mail")
					.Assign(d => d.Phone).FromField("phone")
				)
			);
	}
}
```

### Create the endpoint 

Next we will add the endpoint action which invokes a model builder for the map we just created.

```cs
//Note: Your constructor will need to take a dependency on IModemBuilder<ModelUserModel>

public ModemUserModel get_custom_modems_Id_users(ModemUsersRequest request)
{
	return _modemUserModelBuilder.GetOne(request.Id);
}
```

Finally we add an input model for our action.

```cs
public class ModemUsersRequest
{
	public int Id { get; set; }
}
``` 

