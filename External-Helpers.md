## External Helpers - 
* In the older script there were two helper scripts that made things easier for users when working the MTURK site. I have now added three helpers that do the same functions inside this extension. One is responsible for handling adding buttons on MTURK pages and MTURK related forums. The second one is responsible for detecting when a user accepts, submits, or returns a HIT. The third deals with helping the user work with hits in their queue. There is also a listener that helps external scripts send messages to the extension.

## Page Areas: [[Top Menu](#top-menu)] [[Quick Menu](#quick-menu)] [[Panda Job Cards](#panda-cards)] [[Status Log Area](#log-tabs)]

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Queue Helper Commands</code>]
> The queue helper makes things a lot easier when working through your queue. You will be able to skip HITs that other tabs have opened or have the queue be monitored for any new HITs accepted. There are other options available which can open multiple HITs in your queue at once or skip to a specific HIT. These commands are still being worked on and tested so may not all work right now. The commands below should be added after the url: https://worker.mturk.com/tasks  
These are the follow commands available:
   * <code>[***?JRPC=monitornext***]</code> - This command will open up your queue and open up the first HIT or wait for a HIT to be accepted. When it finds a HIT in your queue it will say: "HIT's in queue. Going to first." For example you would use this URL: [https://worker.mturk.com/tasks?JRPC=lasthit](https://worker.mturk.com/tasks?JRPC=lasthit) to monitor your queue for the first HIT.
   * <code>[***?JRPC=gohit***]</code> - This command will open up the specific hit in the queue position given. So for example if you want to go to the 5th HIT in queue then you would go to this url: [https://worker.mturk.com/tasks?JRPC=gohit5](https://worker.mturk.com/tasks?JRPC=gohit5). Change the 5 to any number below or equal to 25 to open that HIT.
   * <code>[***?JRPC=lasthit***]</code> - This command is a quick way to open up the last HIT in your queue. If you only had 7 HITs then this command would open that 7th HIT for you. For example you would use this URL: [https://worker.mturk.com/tasks?JRPC=lasthit](https://worker.mturk.com/tasks?JRPC=lasthit) to open up the last HIT.

<br/><br/><br/><br/><br/><br/><br/><br/>

***
### [<code>Forum Interactions</code>]
* The quick menu area is where some of the often used functions will be.
   * <code>[***Quick Menu Buttons***]</code>

<br/><br/><br/><br/><br/><br/><br/><br/>

***
