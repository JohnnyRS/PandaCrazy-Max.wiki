## SearchCrazy Page - Options - 
* There are different options for the SearCrazy page than the PandaCrazy page. The two options that are the same is the search timer and create search triggers so you can change these values on either page. The general options changes the way the searching will work. Many of those options are the default values to use when creating new search triggers or panda jobs. There is only one alarm that is used for this page for now and can be changed to any sound you want. The advanced options deal with how much memory and database space is being used. Blocked ID's are used to block any HITs or requesters you don't want to do especially for custom search triggers.

## Option Details: [[General Options](#general-options)] [[Advanced Options](#advanced-options)] [[Search Alarms](#search-alarms)] [[Blocked ID's](#blocked-ids)]

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

### [<code>General Options</code>]
> You can change any of these values. Any time related values will be in milliseconds unless told otherwise.
* <code>[***Search job buttons create search UI triggers***]</code> - This will change any search jobs created from external buttons to a search trigger instead. This same option can be changed on the PandaCrazy page as well. This is used to slowly move users to use search triggers instead of search jobs.
* <code>[***Search Timer***]</code> - This value is the time in milliseconds to use for the search timer. It will check the MTURK search page every time this timer is elapsed. Search PRE's are shared with any other script that uses the MTURK search page as well. So if you are using other scripts then be sure to set this value higher or you might get a lot of PRE's. The more PRE's you get the less chance at grabbing a HIT as quickly as you like. Making this value too low could cause problems with MTURK not liking their servers to be bombarded so fast. The minimum set is 750ms.
* <code>[***Default Trigger Duration***]</code> - This duration value is used when a trigger finds a HIT and creates a panda job. The default is set to 18 seconds. Every HIT that it finds it will start a panda job collecting for this duration and then stop it but the search trigger will continue looking for more HITs. The reason for this is that a search trigger doesn't have to share time with all of the other panda jobs you have collecting. So a search trigger can find a HIT better but a panda job may still be faster depending on your luck. You can always change this value for any new triggers or change each trigger value to something higher or lower depending on your experience.
* <code>[***Default trigger Ham duration***]</code> - This duration value is used when a trigger finds a HIT and creates a panda job. The default is set at 6 seconds. Every HIt that is found will start a panda job collecting in ham mode for this duration and then go back into normal mode. This can give a better chance at grabbing this HIT. You can change the default value for every new trigger here or set it in the trigger options differently.
* <code>[***Default trigger limit fetches***]</code> - This option is new for this extension. Instead of limiting a panda by a duration this will limit by how many times it has fetched a panda link.For each HIT that is found this value will be set for the new panda job. The default is set to 0 because there is a duration already set. You can set this default value here for each new trigger or set it in each trigger's options differently.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

### [<code>Advanced Options</code>]
>   

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

### [<code>Search Alarms</code>]
>   

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

### [<code>Blocked ID's</code>]
>   

