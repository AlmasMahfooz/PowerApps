
#### Contoso Product Choice Lab:
It explains two key Power Apps formulas and use of Choice data type.
##### Gallery Items:<br> 
Filters and searches the Products table using the search box and visibility dropdown, then sorts the results by contoso_name in ascending or descending order.<br>
##### Gallery side bar Fill:<br>
Changes the bar color based on the selected product visibility—Sky Blue for Invite, Red for Private, and Dark Blue for Public.


![Contoso Product](https://github.com/user-attachments/assets/e7ccbda3-be2f-44e4-9d94-7b797fbba7d8)
<br>
![Contoso Product](https://github.com/user-attachments/assets/c924556c-2dc0-42ea-a18b-92960b40b4e4)
<br>
![Contoso Product](https://github.com/user-attachments/assets/a094efb3-ec83-48ed-a781-5509e33eae9d)
<br>
![Contoso Product](https://github.com/user-attachments/assets/b4630087-e0fe-43f3-a48c-d649df95b036)
<br>
![Contoso Product](https://github.com/user-attachments/assets/b3f5ffc7-c3ef-47c0-ade6-99619aedfdd7)


````typescript
//SortByColumns(Search([@Products], TextSearchBox1.Text, Name), "contoso_name", If(SortDescending1, SortOrder.Descending, SortOrder.Ascending))
// Items property of gallery to show filtered products.

SortByColumns(
    Search(
        Filter([@Products],IsBlank('Visibility filter'.Selected) || 'Product visibility' = 'Visibility filter'.Selected.Value),
        TextSearchBox1.Text,
        Name
    ),
    "contoso_name",
    If(
        SortDescending1,
        SortOrder.Descending,
        SortOrder.Ascending
    )
)
````
````typescript
//Fill property of gallery side rectangular bar
//RGBA(56, 96, 178, 1)

Switch(Dropdown1.Selected.Value,
chProductVisibility.Invite,Color.SkyBlue,
chProductVisibility.Private,Color.Red,chProductVisibility.Public,Color.DarkBlue)
````
