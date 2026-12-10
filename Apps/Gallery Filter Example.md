# Gallery_Filter_Example


Table : Dataverse

Gallery Items Property.

````powerfx
Filter
(  'Favourite Books',    

             TextInput3.Text in 'Book Name'  Or  IsBlank(TextInput3.Text),
           
             Rating=varStarRating  Or  Dropdown3.SelectedText.Value="All"   
            
)
````
![Uploading image.png…](/Images/filter.gif)
