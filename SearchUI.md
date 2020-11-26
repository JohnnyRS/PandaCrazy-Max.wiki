## SearchCrazy Page - SearchUI - 
* The SearchCrazy Page, SearchUI, is what you see when you click on the <code>***SearchCrazy***</code> button in the popup icon extension menu. I often will refer to this page as the SearchUI, Search User Interface. This page is new for this extension and it helps organize all the search triggers you have added. Search triggers are the new search jobs from the original script. Due to MTURK changing the way panda, search and queue PRE limits are set at I was able to separate the one timer into 3 different timers. The search triggers do not add to the panda PRE limit and vice versa. Search triggers use one link that checks the MTURK search page for any triggered requester ID, group ID or terms it finds. The listing of the triggers can be filtered in different ways so you can find a trigger you want. You must have the PandaCrazy page in another tab for the searching to work correctly.

## Page Areas: [[Top Menu](#top-menu)] [[Search Trigger Cards](#panda-cards)] [[Search Options](#log-tabs)] [[Blocked ID's](#log-tabs)]

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Top Menu</code>]
* The Top Menu area shows the main button menus and the stats from the extension. You will see buttons and dropdown buttons which will show a submenu when you click on the down triangle icon. Each button will do a function that is most desired. The other functions you can do are in the submenu. To the right of the top buttons are the stats for the search page. Below the top row are more buttons which lets you control filters, control sorting, add triggers and allow auto accepting of HITs. The background color will be red to show searching is not working and green to show it is now searching.
  #### <code>[***Menu Buttons***]</code>
  > The buttons on this page are a bit different than the panda page. Some will be a regular button and others will show a submenu. The filters and sorting button will show a submenu where you can change how the triggers are shown in the trigger card area.
      * <code>[***Start Search Button***]</code> - This button is very important to the operation of the search triggers. You must start the search with this button so the extension can check the MTURK search page for any enabled triggers. The searching will not start unless you have the PandaCrazy page opened in another tab. When the button is clicked you will see the button text changed to Stop Search, the status text next to it will show ON and the background color of the top menu changes to green. This is to make it perfectly clear that it is now working.
      * <code>[***Searching Status Text***]</code> - This is not a button and only shows the current status of the search page. If it shows OFF then it is not doing anything. If it shows ON then it is actively checking the MTURK search page for any enabled triggers it can find.
      * <code>[***Options Button***]</code> -
      * <code>[***Add Triggers Button***]</code> -
      * <code>[***Add Custom Trigger Button***]</code> -
      * <code>[***Groupings Button***]</code> -
      * <code>[***Filters Button***]</code> -
      * <code>[***Sorting Button***]</code> -
      * <code>[***Allow Auto Button***]</code> -
  #### <code>[***Search Status***]</code>
    * Status of the searching.
      * <code>[***Elapsed***]</code> -
      * <code>[***Fetched***]</code> -
      * <code>[***Search PRE's***]</code> -
      * <code>[***HITs Available***]</code> -

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

### [<code>Search Trigger Cards</code>]
> A tabbed area showing all the triggers added. The triggers will be shown according to the filtered and sorting status from the buttons at top. There are 3 permanent tabs to organize the triggers better and one permanent tab to show any triggered hits that are found from custom triggers.  

##### &nbsp;&nbsp; 1. <code>[***Trigger Tabs***]</code>  
   &nbsp;&nbsp;&nbsp;&nbsp; The tabs show the number of enabled triggers in each tab over the number of triggers added for that type.
##### &nbsp;&nbsp; 2. <code>[***Requester ID Triggers***]</code>  
   &nbsp;&nbsp;&nbsp;&nbsp; These triggers are also called RID triggers. They will trigger on any HIT from the requester ID it is looking for. This is very similar to the original search job but it will be using the MTURK search page instead of the requester page. When a HIT is found it will create a panda job on the PandaCrazy page and start collecting. If there is already a job created then it will just start collecting it automatically.
##### &nbsp;&nbsp; 3. <code>[***Group ID Triggers***]</code> -  
   &nbsp;&nbsp;&nbsp;&nbsp; These triggers are also called GID triggers. They will trigger on any HIT that has the group ID it is looking for. This is useful for taking the place of a panda job which may not be needed. When a HIT is found it will create a panda job on the PandaCrazy page and start collecting. If there is already a job created then it will just start collecting it automatically.
##### &nbsp;&nbsp; 4. <code>[***Custom Search Triggers***]</code> -  
##### &nbsp;&nbsp; 5. <code>[***Custom Triggered HITs Tab***]</code> -  
##### &nbsp;&nbsp; 6. <code>[***Deleting Triggers***]</code> - 

##### Adding a RID or GID trigger:
* To add a trigger you click on the Triggers button at the top after the Add: word. The two input that need to be filled in is the group ID or the requester ID value for the job and the name of the trigger you want. The options below are optional and will be set with default values.

##### How to delete a trigger:
* Deleting a trigger can be done the same way as deleing a panda job. Clicking on the X button on the trigger or clicking on all the triggers you want deleted with the [CTRL] button pressed. If you selected multiple triggers to delete then just click on any of the selected triggers X button and it will ask if you want to delete all the selected triggers.
