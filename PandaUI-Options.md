## PandaUI - Options
* There are 3 options in the options sub menu at the top of the page. General options deal with basic functions of the script. Timer options deal with the timer that grabs the MTURK pages looking for hits. Alarm Options deal with what alarms are being sounded and when they sound. You can read about the options set for panda jobs too here.

## Option Details: [[General Options](#general-options)] [[Timer Options](#timer-options)] [[Alarms Options](#alarm-options)] [[Panda Job Options](#panda-job-options)]

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>General Options</code>]  
> These options deal with how the extension operates and looks on this page.
   * <code>[***Show Help Tooltips***]</code> - Shows helpful tooltips for most buttons, stats and important data. Set this to FALSE if you don't need the help from tooltips anymore. There will be some tooltips which will always show for data info to help the user.
   * <code>[***Disable Queue Watch Color Alert***]</code> - Set this to TRUE if you do not want the background color to change in the queue alert when a hit is close to expiring.
   * <code>[***Disable Queue Watch Alarm***]</code> - Set this to TRUE if you do not want the alarm to sound when a hit is close to expiring.
   * <code>[***Disable Desktop Notifications***]</code> -  Set this to TRUE if you do not want to have notifications shown on your desktop when important events happen in the extension.
   * <code>[***Show Fetch Highlighter on Group ID***]</code> - Set this to FALSE if you do not like the highlighter on the group ID of each job that gets fetched. This was added so users can see how the extension fetches each job individually but some may not like the blinking highlighting.
   * <code>[***Search Job Buttons Create Search Triggers***]</code> - Set this to TRUE if you rather have search triggers created when external search buttons are clicked instead of a search job.
   * <code>[***Disable Captcha Alert***]</code> - Set this to TRUE if you don't get captcha's anymore or if you don't need an alert for it anymore.
   * <code>[***Show Captcha Counter Text***]</code> - Set this to FALSE if you don't need to see the captcha count in the bottom tab area because you don't get captcha's or just don't need it.
   * <code>[***Captcha Shown After #HITs***]</code> - Set the number of hits that you normally will see a captcha so you can predict your next captcha. This is only useful if you have the captcha counter text shown.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Timer Options</code>]  
> These options change the way the timer works when fetching panda links from MTURK.
   * <code>[***Main Timer***]</code> - This timer is used as the main time duration for fetching panda URLs. The default value is set at 1000 milliseconds which is about 1 second. Every 1 second it will go to a panda URL of one of the jobs being collected. Each panda job takes turns with the timer so all jobs will be checked. The more jobs you have collecting the longer each job will have a chance to fetch a panda URL and less of a chance of accepting a HIT. If you see the PRE value at the top rising quickly then you might have another script running at the same time. Try to find the right timer value for each script so the PRE will stay at 0. The minimum value is 750ms but that will cause more PRE's.
   * <code>[***Timer #2***]</code> - This second timer is used when you click on the 2 button in the top menu area. This is so you can quickly change the timer when you are having more PRE's. The default value is set at 1400 milliseconds but can be set to anything else above 750ms. It's best to set this higher than the main timer.
   * <code>[***Timer #3***]</code> - This third timer is used when you click on the 3 button in the top menu area. This is so you can quickly change the timer when you are having more PRE's. The default value is set at 2100 milliseconds but can be set to anything else above 750ms. It's best to set this higher than the second timer.
   * <code>[***GoHam Timer***]</code> - This is the timer which will be used when the extension goes into GoHam mode for a panda job. When a panda job goes into GoHam mode it will disable all other jobs and then set the main timer used to this value. MTURK has a small time frame that can be used for panda links which won't cause more PRE's. The default value is set at 900ms which seems to work fine for a short time. I wouldn't recommend to lower this value too much but the minimum is limited to 750ms.
   * <code>[***Default GoHam Timer Delay (seconds)***]</code> - This is the amount of seconds used for any new panda jobs when going into GoHam mode automatically for GoHam delayed mode. This shouldn't be set for too long so it doesn't cause PRE problems. The default is set to 6 seconds but can be changed if needed.
   * <code>[***Search Timer***]</code> - 
   * <code>[***Check Queue Every***]</code> - 
   * <code>[***Timer Increase By***]</code> - 
   * <code>[***Timer Decrease By***]</code> - 
   * <code>[***Timer Add Timer By***]</code> - 
   * <code>[***Default Search Panda Durations***]</code> - 

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Alarm Options</code>]  
> Here is where you can change the alarm sounds to a sound that you would more prefer. You can also change when an alarm will play for a specific pay rate or time allocated on a HIT. Mute button will stop the alarm from playing. TTS button will use a computerized voice to speak a default phrase instead of the alarm. The change button will let you select any sound file on your computer to replace the alarm sound. The change button also allows you to change the alarm back to the default sound.
   * <code>[***Hits Paying less than Alarms***]</code> - There are three different alarms set to play when a HIT is accepted for various levels of payment. The default prices are at $0.02, $0.05 and $0.15. You may change the pay amounts to different values by clicking on the price. Use the change button to select another sound file on your computer to play.
   * <code>[***Hits Paying less than With Short Timer Alarms***]</code> - These three different alarms are used for short alloted time HITs. They are used to get your attention so you do those HITs first before they expire. The default times are 2, 5 and 8 minutes. The price should be the same as the alarm above it so they both work as a pair.
   * <code>[***Hits Paying MORE than Alarm***]</code> - This alarm is used higher paying HITs so it gets your attention and you can get excited for a higher paying HIT. The default price is set at $0.15 but you can change it to a higher value if you would like. I used a longer and exciting sound so I know something good might be waiting for me.
   * <code>[***Full Queue Alarm***]</code> - When your queue is full this alarm will sound so you know you better start submitting HITs quickly or you might miss other HITs.
   * <code>[***Low Timed HITs Alarm***]</code> - This plays when a HIT in your queue is very close to being expired. I made this alarm to be weird and annoying to grab your attention. The default time is 4 minutes but you change it to be lower or higher depending on your experience.
   * <code>[***Logged out Alarm***]</code> - This alarm will sound when the extension detects that you are logged out of MTURK. I made this sound to be loud and annoying so you can log yourself back in and get more HITs. The extension will pause itself when it is logged off so it's doing nothing at that time.
   * <code>[***Captcha Alert***]</code> - This alarm is for people who get captcha's after a certain amount of HITs. Be sure to fill out the captcha so you can keep on working.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Panda Job Options</code>]
> These are all the options that can be changed for the panda jobs to limit how many HITs it accepts or how long it stays on. You can also change the requester name and title to something 
   * <code>[***Limit # of GroupID in queue***]</code> - 
   * <code>[***Limit # of total HITs in queue***]</code> - 
   * <code>[***Accept Only Once***]</code> - 
   * <code>[***Daily Accepted HIT limit***]</code> - 
   * <code>[***Stop Collecting After (minutes)***]</code> - 
   * <code>[***Stop Collecting After # of Fetches***]</code> - 
   * <code>[***Force Delayed Ham on Collect***]</code> - 
   * <code>[***Force Delayed Ham Duration (seconds)***]</code> - 
   * <code>[***Friendly Requester Name***]</code> - 
   * <code>[***Friendly HIT Title***]</code> - 

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

