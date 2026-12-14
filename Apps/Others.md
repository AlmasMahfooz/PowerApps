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
