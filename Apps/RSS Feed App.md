#### RSS Feeds App.

![Uploading image.png…](https://github.com/AlmasMahfooz/PowerApps/blob/main/Images/rss1.png)
<br>

````powerfx
ClearCollect(
    colRss,
    Filter(
        RSS.ListFeedItems("https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/Community")
        ,TextInput1.Text in title || TextInput1.Text in summary
    )
)
````
![Uploading image.png…](https://github.com/AlmasMahfooz/PowerApps/blob/main/Images/rss2.png)

<br>

####  Open Link button code
<br>

````powerfx
"<a href='" & Title3.Text &"'> open link </a>"
````
