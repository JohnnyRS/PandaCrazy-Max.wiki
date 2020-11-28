## SearchCrazy Page - Options - 
* There are different options for the SearCrazy page than the PandaCrazy page. The two options that are the same is the search timer and create search triggers so you can change these values on either page. The general options changes the way the searching will work. Many of those options are the default values to use when creating new search triggers or panda jobs. There is only one alarm that is used for this page for now and can be changed to any sound you want. The advanced options deal with how much memory and database space is being used. Blocked ID's are used to block any HITs or requesters you don't want to do especially for custom search triggers.

## Option Details: [[General Options](#general-options)] [[Advanced Options](#advanced-options)] [[Search Alarms](#search-alarms)] [[Blocked ID's](#blocked-ids)]

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---  
### [<code>General Options</code>]
> You can change any of these values. Any time related values will be in milliseconds unless told otherwise.
  * <code>[***Search job buttons create search UI triggers***]</code> - This will change any search jobs created from external buttons to a search trigger instead. This same option can be changed on the PandaCrazy page as well. This is used to slowly move users to use search triggers instead of search jobs.
  * <code>[***Search Timer***]</code> - This value is the time in milliseconds to use for the search timer. It will check the MTURK search page every time this timer is elapsed. Search PRE's are shared with any other script that uses the MTURK search page as well. So if you are using other scripts then be sure to set this value higher or you might get a lot of PRE's. The more PRE's you get the less chance at grabbing a HIT as quickly as you like. Making this value too low could cause problems with MTURK not liking their servers to be bombarded so fast. The minimum set is 750ms.
  * <code>[***Default Trigger Duration***]</code> - This duration value is used when a trigger finds a HIT and creates a panda job. The default is set to 18 seconds. Every HIT that it finds it will start a panda job collecting for this duration and then stop it but the search trigger will continue looking for more HITs. The reason for this is that a search trigger doesn't have to share time with all of the other panda jobs you have collecting. So a search trigger can find a HIT better but a panda job may still be faster depending on your luck. You can always change this value for any new triggers or change each trigger value to something higher or lower depending on your experience.
  * <code>[***Default trigger Ham duration***]</code> - This duration value is used when a trigger finds a HIT and creates a panda job. The default is set at 6 seconds. Every HIt that is found will start a panda job collecting in ham mode for this duration and then go back into normal mode. This can give a better chance at grabbing this HIT. You can change the default value for every new trigger here or set it in the trigger options differently.
  * <code>[***Default trigger limit fetches***]</code> - This option is new for this extension. Instead of limiting a panda by a duration this will limit by how many times it has fetched a panda link.For each HIT that is found this value will be set for the new panda job. The default is set to 0 because there is a duration already set. You can set this default value here for each new trigger or set it in each trigger's options differently.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---  
### [<code>Advanced Options</code>]
> Some users may have computers with low memory or disk space so these options will let these users control how much data is saved in memory for faster access and how many history data of HITs will be saved in the database. If you have plenty of memory then you can raise these values so bringing up data will be faster. Data in memory is faster then loading it from the database.
  * <code>[***Number of Trigger Data To Keep in Memory***]</code> - These are the number of trigger data which will be kept in memory for faster access. When a new trigger data gets kept in memory and the amount of trigger data is more than this number then the oldest trigger data that haven't been used will be removed from memory. The minimum value is 20 and the maximum value is 600.
  * <code>[***Trigger HITs History Days Expiration***]</code> - The extension keeps a history of any HITs information that it sees either by a search trigger or just the HITs on MTURK search page. This is done so a group or requester ID can be matched with a requester name or HIT title easily. MTURK doesn't provide some of this data unless a HIT is accepted or on the MTURK search page. Instead of grabbing HIT information from MTURK whenever it doesn't have it I decided it would be better to keep this info for a specified amount of days. This option will let the extension know how many days it should keep HIT data for. The data will be saved in a database on your hard drive so if you have a large space you can keep it for a long time. If you don't have a lot of space maybe a few days will be good enough. Any trigger you have will keep it's data separate from the history database. The minimum value is 2 days and the maximum is 120 days.
  * <code>[***Custom HITs History Days Expiration***]</code> - The custom search triggers will add HITs triggered in the Custom Triggered HITs and it's own history database. It keeps the group ID and requester ID in it's own history and let's the data be kept in the global history database. This value should be less than the history days from the previous option above. I wanted to keep this separate because the custom HITs can find a lot of HITs in a day which could add up quickly. If you have enough disk space on your computer you can keep this high or low if you have low space. The minimum value is 2 days and the maximum is 60 days.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---  
### [<code>Search Alarms</code>]
> For the SearchCrazy page there is only one alarm available to change. When a custom search trigger finds a HIT on the MTURK search page it will sound this alarm. You may Mute this sound or change it to another sound you would rather hear. You can also ask the extension to use a computerized voice to say it found a HIT by clicking the <code>***TTS***</code> button on. Click the <code>***Change***</code> button to change the alarm to a sound file on your computer. Select the file with the <code>***Browse***</code> button and if you hear the sound then you can click the <code>***Save Audio***</code> button to save it. You can also change the audio back to the default value with the <code>***Default Audio***</code> button. You may also change the computerized voice which is used to something else on the bottom.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---  
### [<code>Blocked ID's</code>]
> Sometimes it is needed to block a HIT you don't like doing or a requester that has no HITs you like doing. This is one way of adding ID's to the blocked ID database. You can add a group ID or requester ID. This is really useful for custom triggers because it will find any HITs on the MTURK search page even if you like it or not. These blocked ID's can also be removed here. This is also useful when you have a rid trigger but you don't like one HIT from that requester. You can block it globally here or block it on the trigger details dialog modal.
  * <code>[***Adding Blocked ID's***]</code> - Once you have the blocked ID's dialog modal opened you will see a text input field at the top with a select input listing any ID's blocked. There are two tabs to separate the group ID's from the requester ID's to make it more organized. You can add an ID by entering it in the text input field at top and then clicking the Add ID button. There is also a way to add ID's to this global Blocked list from the HIT dialog modal buttons when double clicking a hit in the Custom Triggered HITs tab.
  * <code>[***Removing Blocked ID's***]</code> - Once you have the blocked ID's dialog modal opened you will see a text input field at the top with a select input listing any ID's blocked. There are two tabs to separate the group ID's from the requester ID's to make it more organized. You can remove an ID by entering it in the text input field at top and clicking the Remove ID button. You can also click on multiple ID's in the select input field and then click on the Remove Selected ID button on the bottom to remove those ID's. When you double click on any of the hits added to the Custom Triggered HITs tab you can also remove an ID from there with buttons.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

### [<code>Search Trigger Options</code>]
> When you click on the details button on a search trigger it will show some options. Some of the options on the bottom part are used when a panda job is created.
  * <code>[***Group or Requester ID***]</code> -
  * <code>[***Unique Trigger Name***]</code> -
  * <code>[***Disabled***]</code> -
  * <code>[***Minimum Pay***]</code> -
  * <code>[***Maximum Pay***]</code> -
  * <code>[***Words or Phrases Accepted Only***]</code> -
  * <code>[***Excluded Words or Phrases***]</code> -
  * <code>[***Excluded Group ID's***]</code> -
  * <code>[***Limit # of Group ID in Queue***]</code> -
  * <code>[***Limit # of Total Hits in Queue***]</code> -
  * <code>[***Accept Only Once***]</code> -
  * <code>[***Daily Accepted Hit Limit***]</code> -
  * <code>[***Stop Collecting Ater (Seconds)***]</code> -
  * <code>[***Stop Collecting After # of Fetches***]</code> -
  * <code>[***Force Delayed Ham or Collect***]</code> -
  * <code>[***Temporary Start Ham Duration (Seconds)***]</code> -

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
