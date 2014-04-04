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
 
## POST - adding a Modem User 

Once the web application user selects an agent to support the Modem we need to relate that user record to the modem.

```cs
public AjaxContinuation post_custom_modems_ModemId_users(AddModemUserRequest request)
{
	var dataset = _session.CreateDataSet();
	var modemGeneric = dataset.CreateGeneric("modem");
	var modemRow = modemGeneric.AddForUpdate(request.ModemId);
	modemRow.RelateByID(request.UserId, "modem2user");
	modemRow.Update();

	return new AjaxContinuation
	{
		Success = true,
		Message = "User added to modem {0}".ToFormat(request.ModemId)
	};
}

public class AddModemUserRequest	
{
	public int UserId { get; set; }
	public int ModemId { get; set; }
}
```

Note: Your endpoint will need to take a dependency on `IClarifySession` for doing this database updating. 

## DELETE - Removing a Modem User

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

public class RemoveModemUserRequest
{
	public int UserId { get; set; }
	public int ModemId { get; set; }
}
```
