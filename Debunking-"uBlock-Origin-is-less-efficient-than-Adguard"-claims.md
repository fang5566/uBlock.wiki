More specifically, debunking [@christianbute](https://twitter.com/christianbute)'s claim in <https://twitter.com/christianbute/status/893462816270815232>. Two tweets quoted verbatim:
 
 > According to my tests, the best ad and malwaretising blocker for @MicrosoftEdge is AdGuard. Anything else just made the performance worse.
 
 > Yes, even uBlock Origin slowed down my browsing experience. On stock settings or custom lists, doesn't matter. Don't want to mention others
 
I can't unfortunately investigate this claim on Microsoft Edge, as I do not have Windows. However, both extensions uses the same code on Microsoft Edge as they do on Chromium, thus I can at least benchmark with Chromium.

My objective measurements, benchmarking on Chromium 59 on Linux 64-bit:
 
 uBO 1.13.8
 - default settings/lists
@@ -19,7 +21,7 @@ Steps to reproduce:
 1. Launch Chromium with only one of the blocker enabled
     - with pinned Extensions tab + only one new tab
     - no other extension
2. Open Chromium's own Task manager, wait for garbage collection in extension
 3. Open background page of extension, select "Performance" pane
 4. Click "Record" button in performance pane
 5. Select the already opened "New tab" in browser
@@ -29,6 +31,8 @@ Steps to reproduce:
 9. Click "Stop" button in Performance pane
 10. Screenshot results in "Performance" pane
 
For the "memory usage" benchmark: all the same steps except developer tools of extension is not opened, and only Task manager is taken into account. Wait at least 2 minutes after step 8. before taking a screenshot of Task manager.

 20-tabs bookmark folder in bookmarks bar (perused from top posts on Hacker News in the last year, hence "real life usage"):
 - http://www.hntoplinks.com/year/2
 - https://www.susanjfowler.com/blog/2017/2/19/reflecting-on-one-very-strange-year-at-uber
@@ -55,7 +59,7 @@ Steps to reproduce:
 Results:
 
 CPU usage (see pic):
- uBlock Origin (top): 4,662.3 ms (3,403.6 ms + 1,258.7 ms)
 - Adguard (bottom): 14,424 ms (11,638.8 ms + 2,785.2 ms)
 
 ![c](https://user-images.githubusercontent.com/585534/28976229-1a45cc20-790b-11e7-83df-31372efd5e93.png)
@@ -68,4 +72,8 @@ Memory usage after all tabs loaded (see pic, top is after browser launch + garba
 
 ### Conclusion:
 
Both extensions use essentially the same code on Microsoft Edge as they do on Chromium, so it is expected they will have the same relative performance outcome. Given that uBlock Origin consumes 1/3 of CPU cycles to actually accomplish more than Adguard (uBO's defaults includes Peter Lowe's and malware lists), to claim that the results are completely reversed on Microsoft Edge is quite an extraordinary claim, and thus needs to be substantiated by more than just a completely subjective and data-less assessment such as "methodology is real life usage".

***

Apparently, publishing results backed by data + methodology to debunk an unsubstantiated claim is ["attacking"](https://twitter.com/christianbute/status/893523529437765632). [Subjectivity](https://en.wikipedia.org/wiki/Subjectivity), [bias](https://en.wikipedia.org/wiki/Bias), [placebo effect](https://en.wikipedia.org/wiki/Placebo) are a thing, and a way to counter these is to stick to objective data, which is what I did above.