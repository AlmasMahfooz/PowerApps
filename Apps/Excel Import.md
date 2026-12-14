Had to import data from excel, used excel online business connect to import data in Table2, total records were 256.
there was a column in the sheet with multiple values, which needed extraction and then mapping to new GL code from imported data.
![](/Images/mapping.png)
Used below powerfx code to break the multiple values and display in gallery control.

````typescript
ClearCollect(
    colSplitGalleryItems,
    {RecMainAcc:"1111",Description:"des",GPAcc:"111-00-00"}
);
Clear(colSplitGalleryItems);

ForAll(
    Gallery3.AllItems,
    With(
        { 
                     
           MainAcc: ThisRecord.'Recommended Main account' ,
           Description: ThisRecord.DESCRIPTION,
           GPAcc:'OLD GL MAPPING'


        },
        ForAll(
            Split(ThisRecord.GPAcc, ","),
            Collect(
                colSplitGalleryItems,
                {  
                    RecMainAcc: MainAcc ,
                    Description: Description,
                    GPAcc: Trim(ThisRecord.Value)
                }
            )
        )
    )
)
````
