## SearchCrazy Page - SearchUI - 
* The SearchCrazy Page, SearchUI, is what you see when you click on the <code>***SearchCrazy***</code> button in the popup icon extension menu. I often will refer to this page as the SearchUI, Search User Interface. This page is new for this extension and it helps organize all the search triggers you have added. Search triggers are the new search jobs from the original script. Due to MTURK changing the way panda, search and queue PRE limits are set at I was able to separate the one timer into 3 different timers. The search triggers do not add to the panda PRE limit and vice versa. Search triggers use one link that checks the MTURK search page for any triggered requester ID, group ID or terms it finds. The listing of the triggers can be filtered in different ways so you can find a trigger you want. You must have the PandaCrazy page in another tab for the searching to work correctly.

## Page Areas: [[Top Menu](#top-menu)] [[Search Trigger Cards](#panda-cards)] [[Search Options](#log-tabs)] [[Blocked ID's](#log-tabs)]

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Top Menu</code>] - ***Main Buttons and Status displayed.***
* The Top Menu area shows the main button menus and the stats from the extension. You will see buttons and dropdown buttons which will show a submenu when you click on the down triangle icon. Each button will do a function that is most desired. The other functions you can do are in the submenu. To the right of the top buttons are the stats for the search page. Below the top row are more buttons which lets you control filters, control sorting, add triggers and allow auto accepting of HITs. The background color will be red to show searching is not working and green to show it is now searching.
  * <code>[***Menu Buttons***]</code> - The buttons on this page are a bit different than the panda page. Some will be a regular button and others will show a submenu. The filters and sorting button will show a submenu where you can change how the triggers are shown in the trigger card area.
    1. <code>[***Start Search Button***]</code> - This button is very important to the operation of the search triggers. You must start the search with this button so the extension can check the MTURK search page for any enabled triggers. The searching will not start unless you have the PandaCrazy page opened in another tab. When the button is clicked you will see the button text changed to Stop Search, the status text next to it will show ON and the background color of the top menu changes to green. This is to make it perfectly clear that it is now working.
    2. <code>[***Searching Status Text***]</code> - This is not a button and only shows the current status of the search page. If it shows OFF then it is not doing anything. If it shows ON then it is actively checking the MTURK search page for any enabled triggers it can find.
  * <code>[***Search Status***]</code> - Read more about the different stats for displaying on the <code>[[***Stats Page***](PandaUI-Stats#pandaui---top-menu---stats)]</code>.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

What is the Search UI?
===============
##### The search UI is a page that lists all the search triggers added. They can be sorted or filtered in different ways. The user has full control to disable or enable each different trigger.
To enable or disable a search trigger you just double click on one of the triggers. To have the extension search for all the enabled triggers just click on the Start Search button at the top of the page. The extension will search the mturk search page for any HITs that fulfill any enabled trigger rules and options. Any HIT found will be sent to the panda page to try to collect with any options set by the trigger.

##### Adding a RID or GID trigger:
* To add a trigger you click on the Triggers button at the top after the Add: word. The two input that need to be filled in is the group ID or the requester ID value for the job and the name of the trigger you want. The options below are optional and will be set with default values.

##### How to delete a trigger:
* Deleting a trigger can be done the same way as deleing a panda job. Clicking on the X button on the trigger or clicking on all the triggers you want deleted with the [CTRL] button pressed. If you selected multiple triggers to delete then just click on any of the selected triggers X button and it will ask if you want to delete all the selected triggers.
