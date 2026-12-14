````
ClearCollect
(
    colAdminApps,
PowerAppsforMakers.GetApps().value
);

````

````
ClearCollect
(
    colEnvironments,
    AddColumns(
        PowerAppsforMakers.GetEnvironments().value,displayName,properties.displayName)
     
)
````

````
//Items property of Gallery8
Office365Groups.ListGroups().value;
````
````
// Items property of second gallery to show the members of selected group in Gallery8
SortByColumns(
Office365Groups.ListGroupMembers(Gallery8.Selected.id).value,"givenName");

````
````
LookUp('Environment Variable Definitions','Schema Name'="crf71_Fsize").'Default Value'
````
