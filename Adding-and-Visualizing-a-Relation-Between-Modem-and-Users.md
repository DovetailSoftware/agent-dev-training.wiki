In this example we'll be adding endpoints for supporting a child relationship. In this case we'll be adding a relation between the Modem and User entity. The scenario is to view, add and remove Users who will be support a given Modem.

## Schema script 
```xml
<addRelation name="modem2user" table="modem" inverseRelationName="user2modem" inverseTable="user" type="ManyToMany"/>
```

## Test Modem and MTM data 

```sql
INSERT INTO table_modem VALUES(1, 'Smart Modem 1200', 'Hayes Compatible', 'active', 'akebono.stanford.edu', 1)

-- relate modem 1 to login 'annie' 
-- NOTE the MTM table name may be different for your database
INSERT INTO mtm_user125_modem0 VALUES(1,(Select objid from table_user where login_name = 'annie'))
INSERT INTO mtm_user125_modem0 VALUES(1,(Select objid from table_user where login_name = 'annie'))
```

## Add GET modem users endpoint

Here we create an output model representing a Modem and it's many Users. The model map will be for the output model starting with the Modem and then `MapMany` **ModemUsers** with just enough data for our view.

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

//...

public ModemUserModel get_custom_modems_Id_users(ModemUsersRequest request)
{
	return _modemUserModelBuilder.GetOne(request.Id);
}

// ...

public class ModemUsersRequest
{
	public int Id { get; set; }
}
``` 

You'll need to have your endpoint take a dependency on `IModemBuilder<ModelUserModel>`


