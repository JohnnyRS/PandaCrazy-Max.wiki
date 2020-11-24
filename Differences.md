## Major differences between previous userscript.
---

The extension uses 3 timers instead of just 1.
1. There is a panda timer where all the jobs you have collecting will take turns trying to grab hits.
2. The search timer handles the search jobs by searching the mturk hit page.
3. The queue timer handles the amount of time to check your mturk queue.

The reason why there are more timers is because mturk changed the way PRE's worked in 2018. Collecting panda's won't interfere with the search page on mturk or the queue page. They all have different PRE rates. Because the search timer is separate the script uses it to search for all search jobs at once instead of each individually. This allows a user to have hundreds of search jobs without affecting the panda jobs.

---
### Hit weights removed
Weights are no longer needed due to the search job changes. Weights were a way to have a rare hit skip their turns to give other jobs more chances to grab a hit. This can be done with a GID, Group ID Search, job and it won't affect the other panda jobs.
