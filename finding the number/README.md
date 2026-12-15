# Finding-the-number-challenge
Finding the number that appears the most in the Gallery

below code to have sample records in gallery 
```powerfx
ClearCollect
(
    colRandoms,
    ForAll(
        Sequence(1000),
        {RandonNo: RandBetween(1, 1000)}
    )
);
```

**# CODE**
---------------------------------------------------------------------------------------------------------------------------

    UpdateContext({cvTimerStart: Now()});
    
    ClearCollect(
        RandomNoCounts,
        Sort(
            ForAll(
                GroupBy(Table1, RandomNo, GroupedItems),
                {
                    Item: RandomNo,
                    Count: CountRows(GroupedItems)
                }
                  ) 
             
        ,Count,SortOrder.Descending)
       
    );
    UpdateContext({cvTimerEnd: DateDiff(cvTimerStart, Now(), TimeUnit.Milliseconds)})



**# RESULT**
---------------------------------------------------------------------------------------------------------------------------------

The Top value from descending order will gives the number that appears the most. 
   
First(Sort(RandomNoCounts,Count,SortOrder.Descending)).Item
    
# Approach explanation 

Data Tables show the number with number of times they appear.


# Code Execution runtime.
----------------------------------------------------------------------------------------------------------------------------------

To find out how long these fx code takes to generate random number and then group them according to their frequency and fills the data table, 
I used Date difference field to calculate time in millisecond, below lines from the above code do the calculations and on Label items property shows the time.

    UpdateContext({cvTimerStart: Now()});
    UpdateContext({cvTimerEnd: DateDiff(cvTimerStart, Now(), TimeUnit.Milliseconds)})

        
# Anything you learned 
------------------------------------------------------------------------------------------------------------------------------------
I learn about concurrent() function and used it on the butoon concurrent call.

![Uploading image.png…](https://github.com/AlmasMahfooz/PowerApps/blob/main/finding%20the%20number/concurrentButton.png)

The Concurrent() function in Power Fx for Power Apps allows multiple Power Fx functions or formulas to execute simultaneously, rather than sequentially, to
improve application performance, especially for tasks like loading data or configuration details.

**#What it does**

1.Parallel Execution: Instead of running one formula after another, Concurrent() runs them at the same time, potentially reducing the total processing time. 
2.Performance Improvement: This is especially beneficial for scenarios where the app needs to load multiple independent data sources or configuration settings when
it starts up. 
