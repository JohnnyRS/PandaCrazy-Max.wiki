## PandaCrazy Max - Advanced Topics -  
> There are some things that the script can do which will be for more advanced users and this is the section to learn about those. There is also information about the technical details on how things work in the extension for others script writers to use for their projects too.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---
### [<code>Search Trigger Automation</code>]
> This is a brand new function that this extension can do with search triggers. Search jobs have always been an automated collector but it was restricted to a requester ID. With this extension I have expanded search jobs to use group ID's now too. This is useful for surveys instead of using a valuable spot as a panda job. I also added the custom search triggers which make things more powerful to the user. Creating a custom search trigger will only find and alarm the user about a HIT that uses a word or phrase they set and a minimum price to be above. That HIT will be added to a list of HITs which were triggered in the Triggered HITs tab. But there is a way to let the extension auto accept some HITs and these are the steps to do that:

1. If I let automation work with no restrictions then it can fill your queue with HITs you might not be able to submit in time and that would be a waste of your time. I thought it would be better to put in some limits and have the user ask the extension to automate when they want. Automation can be turned on or off at any time and for any specific custom trigger. In the details dialog modal of any custom trigger there will be an option called, Automatic Collect HITs, which is towards the bottom. This will setup the trigger to be ready to start collecting HITs when the user allows it.
2. Right below the first option is another option which restricts how many HITs to start collecting automatically. The default value is set at 2 but can be changed in the general search options. I set it low because I didn't want to fill up queues too quickly. The minimum value is at 1 and the maximum value is at 5. I believe anything more than that would not be useful and could waste your time.
3. Once those options are setup the way you want then you can allow the extension to start collecting HITs from any custom triggers setup to automate. To do this you click on the Allow Auto button at the top of the page. Once this is on then any HITs that the custom triggers find and have the automation option set to true will create a panda job and start to collect right away. Once it finds the number of HITs allowed to automate it will add all others to the Triggered HITs tab. Any HIT which was automatically collecting will have a green background. From here you can create any panda jobs you want.
4. Once you submit any HIT that was collected by a custom trigger then it will detect it and will allow another HIT to be automatically collected if it sees any new HIT. This means that it will use the limit number you set to make sure only that amount of HITs will be allowed in your queue. I think this is a good way of making sure you grab HITs quickly but not too quickly that it would cause you to have HITs abandoned due to time running out.  

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---
### [<code>Custom Themes</code>]
> This extension allows users to add there own custom themes using CSS. Obviously you should know how to use CSS before even trying to change themes yourself. I also made it so other users could make a theme file and share it with others. The extension allows many changes to how it is displayed and what text is shown on buttons, stats or other important places. I hope this gives the user more freedom to change the way the extension looks to help them work better.  

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>  

---
### [<code>External Messages</code>]
> 
