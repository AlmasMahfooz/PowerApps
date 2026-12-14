Had to import data from excel, used excel online business connect to import data in Table2, total records were 256.
there was a column in the sheet with multiple values, which needed extraction and then mapping to new GL code from imported data.
![](/Images/mapping.png)
Used below powerfx code to break the multiple values and display in gallery Gallery3 control.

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

to verify randomly how many accounts mapped with the gl code , added the text field on the screen TextBox2 and change the Items property of Gallery1 as
````
If(TextBox1.Value="",colSplitGalleryItems,
Filter(colSplitGalleryItems,RecMainAcc=TextBox1.Value))

````
For excel file with large volume of data and column for larger no of multiple values change the Items property of Gallery3 as below to show chunks of data by setting the context value for range

````
Switch
(
    varBatch,
    1, FirstN(Table2, 110),
    2, LastN(FirstN(Table2, 210), 100),
    3, LastN(Table2, 46),
    Table2
    
)
````
To directly update the excel from canvas app for incorrect description or account-code mapping used below patch 
````
ForAll(
   Gallery1.AllItems,   
    Patch(
        Table2,
        Defaults(Table2), 
        {
           RecMainAcc: ThisRecord.RecMainAcc,
            Description: ThisRecord.Description,
            GPAcc: ThisRecord.GPAcc
           
        }
    )
)
````


