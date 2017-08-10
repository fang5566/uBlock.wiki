更准确来说是驳斥 [@christianbute](https://twitter.com/christianbute) 在 <https://twitter.com/christianbute/status/893462816270815232> 里的说法，我逐字引用了这两条推文：

> 根据我的测试，@MicrosoftEdge 最佳广告和恶意软件过滤器是 AdGuard，其他的都只会让性能恶化。

> 是的，甚至 uBlock Origin 也会减慢我的浏览体验。自带设置或自定义列表都是，和这没关系。其他的就不想提了。

很遗憾我没用 Windows，所以无法在 Microsoft Edge 上调查这个说法。但是 Microsoft Edge 和 Chromium 上的扩展使用的是相同的代码，至少我可以在 Chromium 做一番基准测试。

下面是我的客观测量过程，基准测试使用的是 Linux 64-bit 的 Chromium 59：

uBO 1.13.8
- 默认设置和列表
- 所有列表均保持最近更新

Adguard 2.6.7
- English + Spyware 过滤规则
- 禁用“允许搜索广告和网站自我推广”
- 所有列表均保持最近更新

复现步骤如下：
1. Launch Chromium with only one of the blocker enabled
    - with pinned Extensions tab + only one new tab
    - no other extension
2. Open Chromium's own Task manager, wait for garbage collection in extension
3. Open background page of extension, select "Performance" pane
4. Click "Record" button in performance pane
5. Select the already opened "New tab" in browser
6. Right click on 20-tabs bookmark folder (see below), and select "Open all bookmarks"
7. Wait for all tabs to be loaded
8. Activate each of the newly opened tab one after the other
9. Click "Stop" button in Performance pane
10. Screenshot results in "Performance" pane

For the "memory usage" benchmark: all the same steps except developer tools of extension is not opened, and only Task manager is taken into account. Wait at least 2 minutes after step 8. before taking a screenshot of Task manager.

20-tabs bookmark folder in bookmarks bar (perused from top posts on Hacker News in the last year, hence "real life usage"):
- http://www.hntoplinks.com/year/2
- https://www.susanjfowler.com/blog/2017/2/19/reflecting-on-one-very-strange-year-at-uber
- http://www.nature.com/news/these-seven-alien-worlds-could-help-explain-how-planets-form-1.21512?WT.mc_id=TWT_NatureNews
- https://medium.com/@amyvertino/my-name-is-not-amy-i-am-an-uber-survivor-c6d6541e632f
- https://www.nytimes.com/2017/06/21/technology/uber-ceo-travis-kalanick.html?_r=0
- https://www.malwaretech.com/2017/05/how-to-accidentally-stop-a-global-cyber-attacks.html
- https://qz.com/937038/github-now-lets-its-workers-keep-the-ip-when-they-use-company-resources-for-personal-projects/?s=1
- https://techcrunch.com/2017/01/09/atlassian-acquires-trello/
- https://www.washingtonpost.com/news/the-fix/wp/2016/11/08/donald-trumps-path-to-victory-is-suddenly-looking-much-much-wider/?hpid=hp_hp-bignews3_fix-electoralmap-210am%3Ahomepage%2Fstory
- https://news.mit.edu/2017/tim-berners-lee-wins-turing-award-0404
- https://code.facebook.com/posts/1840075619545360
- https://www.blog.google/topics/public-policy/net-neutrality-day-action-help-preserve-open-internet/
- https://daringfireball.net/2017/06/fuck_facebook
- https://josephg.com/blog/electron-is-flash-for-the-desktop/
- https://privacylog.blogspot.ca/2017/04/what-happens-when-you-send-zero-day-to.html
- http://www.groundup.org.za/article/why-were-dropping-google-ads/
- http://www.sciencedirect.com/science/article/pii/S1525001617301107
- https://twitter.com/GambleLee/status/862307447276544000
- https://answers.microsoft.com/en-us/msoffice/forum/msoffice_onedrivefb-mso_o365brs/onedrive-for-business-open-is-very-slow-on-linux/3d33dc1b-3cc3-4c24-9998-9ab96bad31fc
- https://www.theatlantic.com/magazine/archive/2017/06/lolas-story/524490/?single_page=true
- https://www.theguardian.com/technology/2017/jan/13/whatsapp-design-feature-encrypted-messages

测试结果：

CPU usage (see pic):
- uBlock Origin (top): 4,662.3 ms (3,403.6 ms + 1,258.7 ms)
- Adguard (bottom): 14,424 ms (11,638.8 ms + 2,785.2 ms)

![c](https://user-images.githubusercontent.com/585534/28976229-1a45cc20-790b-11e7-83df-31372efd5e93.png)

Memory usage after all tabs loaded (see pic, top is after browser launch + garbage collection and before all tabs opened):
- uBlock Origin (left): 1,254 MB
- Adguard (right): 1,535 MB

![d](https://user-images.githubusercontent.com/585534/28976324-6910e2c2-790b-11e7-9388-3591daaed7b6.png)

### 结论：

Both extensions use essentially the same code on Microsoft Edge as they do on Chromium, so it is expected they will have the same relative performance outcome. Given that uBlock Origin consumes 1/3 of CPU cycles to actually accomplish more than Adguard (uBO's defaults includes Peter Lowe's and malware lists), to claim that the results are completely reversed on Microsoft Edge is quite an extraordinary claim, and thus needs to be substantiated by more than just a completely subjective and data-less assessment such as "methodology is real life usage".

***

Apparently, publishing results backed by data + methodology to debunk an unsubstantiated claim is ["attacking"](https://twitter.com/christianbute/status/893523529437765632). [Subjectivity](https://en.wikipedia.org/wiki/Subjectivity), [bias](https://en.wikipedia.org/wiki/Bias), [placebo effect](https://en.wikipedia.org/wiki/Placebo) are a thing, and a way to counter these is to stick to objective data, which is what I did above.