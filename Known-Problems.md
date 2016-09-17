# Q&A

**For ALL of these issues, we know about them and we're working on them as fast as we can. We apologise for the inconvenience. Hearing you've been affected isn't super helpful (we know many of you are). If you have a look through [the source code](https://github.com/IdleLands/IdleLands) and have a specific suggestion, that's MUCH better! Best of all? A Pull Request to help fix it. Ooh, magic!**

## The server keeps crashing, is that normal?

No.

We're working hard on stability. It's tough, especially when you get a reddit load thrown at you.

This has improved enormously over the last couple of weeks (we used to get crashes every hour, now we're down to maybe once a day). A couple more issues to tweak out: high load on server startup (eg after a deploy) and things starting to crumble once we get above about 150 users. We have solutions for both of these issues, but this is now less important than...  

**Temporary fix:** Only patience, sorry

## Sometimes my Pet tab is gone, is that normal?

No.

The CDN that hosts the games site is sometimes out of date, in some regions, and it causes problems. 

The CDN (Content Delivery Network - basically, they take stuff that's big, like maps & images, and put it all on servers close to you, so the site loads much faster) is working on tracking down & fixing the problem. All we can do is wait for them.  

**Temporary fix:** Try clearing your browser cache, hard-refresh (ctrl-F5) the page, close that page & start with another one. If you are on Chrome, hit F12 and then right click the refresh button and select clear cache and hard refresh. Logging out and then back in again may also help. Doing a hard-refresh (windows: ctrl-F5 or mac:command-shift-r) while on url http://idle.land/ may help.

## Sometimes when I refresh, I see Page Not found, is that normal?

No.

Another CDN issue that will hopefully be hammered out over time. Just go to http://idle.land and log in again.

## My connection sometimes disappears, or the game stops. Why?

We're still fine tuning connection handling, particularly when things are busy.

We've been working on this non-stop for the last week. It's VERY tricky (any multi-player online game is). We have minimal useful info to go on. We do have good test rigs, and are able to reproduce most of the known problems semi-reliably.  

**Temporary fix:** Refresh your browser window if things stop updating (your adventurer moving around the map, or your XP stops going up on the Overview page)


# What we're working on

* Server stability
* CDN issues
* Fixing the startup time to be faster (making deploys/updates better)
* Connection issues

***

All our other known problems are in our [Issue Log](https://github.com/IdleLands/IdleLands/issues) - feel free to peruse, and add any issue you may have, if it's not already there.

Trust us, these issues bug us a LOT more than they bug you (and we know how much they bug you!) Thank you for playing, and thank you, particularly, for your support and your patience. It means the world.