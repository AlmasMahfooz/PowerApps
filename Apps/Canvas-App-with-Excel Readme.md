## Introduction
This repository showing how to build a Microsoft Power Apps canvas app backed by an Excel table.
It demonstrates searching for an employee, switching between edit and new-record form modes, and saving updates or inserts.

## Stack
Language(s): Power Fx
Framework / runtime: Microsoft Power Apps Canvas Apps
Notable libraries: Excel as a Power Apps data source; Gallery and Edit Form controls

## How it fits together: 
The app uses TextInput1 for an Employee ID, filters Table1 into a hidden Gallery, sets the form’s item to Gallery.Selected, 
and switches the form between Edit and New mode. Submitting the form writes the employee record back to Excel.

## How to run it
The repository does not include an installable .msapp or source package. Recreate it in Power Apps:
1. Upload the Excel file as a data source.
2. Add Table1 to the app.
3. Add TextInput1, a Gallery, an Edit Form, and a Save button.
4. Apply the formulas documented in README.md.

Key formulas include:
````powerfx
If(
    CountRows(
        If(
            TextInput1.Text <> Blank(),
            Filter(Table1, EmployeeID = TextInput1.Text)
        )
    ) > 0,
    Filter(Table1, EmployeeID = TextInput1.Text)
)
````


````powerfx
If(
    CountRows(
        If(
            TextInput1.Text <> Blank(),
            Filter(Table1, EmployeeID = TextInput1.Text)
        )
    ) > 0,
    FormMode.Edit,
    FormMode.New
)
````
