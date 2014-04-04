In this lesson we will learn how to relate ModemUsers to their parent Modem object. In this lesson will: 

* Show how to create a picker from which the application user will choose a ModemUser.
* Once selected relate that ModemUser to the Modem using a POST.
* Show how to remove a Modemuser from a Modem using a DELETE.
 
Along the way we will be introducing you to these concepts: 

* Client side full text search
* Select2 pickers
* How to save new Backbone models to create the relation between ModemUser and Modem. 
* How to destroy Backbone model to remove the relation between ModemUser and Modem.

## Picking a ModemUser to "add" to the Modem.

We will be using client side search to populate a user interface for picking a ModemUser to add to the Modem. To do this we will need an endpoint which returns all eligible users.

### Create a ModemUser ModelMap

The `ModemUser` we used in our previous lesson will get reused here. This map should look familiar as it is a subset of the previous lesson's `ModemUserModelMap`. This map instead will start and the `user` and pull in data for all the `ModemUser` properties.

```cs
public class ModemUserMap : ModelMap<ModemUser>
{
	protected override void MapDefinition()
	{
		FromTable("user")
			.Assign(d => d.Id).FromIdentifyingField("objid")
			.ViaRelation("user2employee", employee => employee
				.Assign(d => d.Name).FromFields("first_name", "last_name")
				.Assign(d => d.Email).FromField("e_mail")
				.Assign(d => d.Phone).FromField("phone")
			);
	}
}
```

### Create the endpoint 

The route for this endpoint will be `GET custom/users/` and will return all users in the system who are active.

```cs

//NOTE : Your endpoint's constructor will need to take a dependency on IModelBuilder<ModemUser>
public ModemUser[] get_custom_users(GetAllUsersRequest request)
{
	return _modemUserBuilder.Get(f=>f.Equals("status", 1);
}
```

Finally we add the InputModel for the request.

```cs
public class GetAllUsersRequest	 { }
```

#### Cavet

Be careful when retrieving all (or in this case most) of an entity's objects unfiltered to the client. **100s or maybe 1000s** of results are likely ok and will not get too large. ***multiple 10s of thousands to millions** is likely a bad idea and you should look at [Dovetail Seeker](http://dovetailsoftware.com/clarify/supporting-applications/seeker/) or database filtering to limit things.

### Front End GOES HERE

## Adding a ModemUser 

We've provided a way to select a Modem but we need an action that from the back end's point of view relates a modem to a user and from the front end's point of view creates a ModemUser.

### Create an endpoint to relate a Modem to a User 

The action we will create will be a POST to this URL `/custom/modems/{Id}/users`. You may have noticed this URL is the same one we previously used to GET all of a given modem's users. This is fine as we are attempting to be [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer) and treat this url as a way to get and modify the state of the web application.

The endpoint action below contains the **Dovetail SDK** code to relate two records. 

```cs
//NOTE: your endpoint will need to take a dependency on IClarifySession and IModelBuilder<ModemUser>

public AjaxContinuation post_custom_modems_ModemId_users(AddModemUserRequest request)
{
	var dataset = _session.CreateDataSet();
	var modemGeneric = dataset.CreateGeneric("modem");
	var modemRow = modemGeneric.AddForUpdate(request.ModemId);
	modemRow.RelateByID(request.UserId, "modem2user");
	modemRow.Update();

	var user = _modemUserBuilder.GetOne(request.UserId);

	return new AjaxContinuation()
           .ForSuccess(user)
           .AddMessage("Added {0} to modem.".ToFormat(user.Name));
}
```

This code is simple for this example. Normally we would put this code into another class called a **Toolkit** and make it a bit more bulletproof around possible failures. 

Finally we create the input model which takes both the Modem and User identifiers.

```cs
public class AddModemUserRequest	
{
	public int UserId { get; set; }
	public int ModemId { get; set; }
}
```

### ADD Front end goes here

## Removing a ModemUser

Heading down the home stretch we will show you how to add support for from the back end's point of view un-relating a Modem from a User and from the point of view of the front end destroying the ModemUser model.

### Create an endpoint to unrelated a Modem and User

The action we will create will be a DELETE to this URL `/custom/modems/{Id}/users`. 

The endpoint action below contains the **Dovetail SDK** code to un-relate two records. 

```cs
public AjaxContinuation delete_custom_modems_ModemId_users(RemoveModemUserRequest request)
{
	var dataset = _session.CreateDataSet();
	var modemGeneric = dataset.CreateGeneric("modem");
	var modemRow = modemGeneric.AddForUpdate(request.ModemId);
	var userGeneric = dataset.CreateGeneric("user");
	var userRow = userGeneric.AddForUpdate(request.UserId);
	modemRow.Unrelate(userRow, "modem2user");
	modemRow.Update();

	return new AjaxContinuation
	{
		Success = true,
		Message = "User removed from modem {0}".ToFormat(request.ModemId)
	};
}
```

Again, we really don't do much error handling here. This code is very simple for learning purposes.

Finally create the input model which like the Add action takes both the Modem and User identifiers. 

```cs
public class RemoveModemUserRequest
{
	public int UserId { get; set; }
	public int ModemId { get; set; }
}
```

### Remove front end goes here