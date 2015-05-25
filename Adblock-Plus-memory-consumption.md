**摘要：**相比 _Adblock Plus_ ("ABP") 不加区分地将超过 13,000 条通用 CSS 规则插入到每个页面和框架，_HTTP Switchboard_ ("HTTPSB") 最多只插入少量的通用 CSS 规则。HTTPSB 的做法是对网页进行一次快速调查，动态减少需要插入页面和框架的通用 CSS 选择符的数量。举例来说：对于 [wired.com](http://www.wired.com/)，ABP 会插入超过 13,000 个通用 CSS 选择符，而 **HTTPSB 仅插入 8 个**；对于无广告存在的网页，ABP 依然会插入超过 13,000 个 CSS 选择符，**HTTPSB 则一条也没插入**。

***

过去有许多人要求我支持 ABP 的元素隐藏规则（我喜欢称之为"修饰规则")，我总是很抗拒，因为我认为 _HTTP Switchboard_ 是一个告知和管理你的浏览器所连接对象的工具，但是...

对于 [ABP 的内存消耗](https://blog.mozilla.org/nnethercote/2014/05/14/adblock-pluss-effect-on-firefoxs-memory-usage/)这篇文章，我使用 Firefox 时也遇到了里面说的问题。

文中提到 ABP 元素隐藏规则的实现方式是在每个页面和框架里插入一个[巨大的样式表](https://blog.mozilla.org/nnethercote/2014/05/14/adblock-pluss-effect-on-firefoxs-memory-usage/comment-page-1/#comment-11173)，而大家却都归咎于 Firefox 的问题，这困扰到了我。

不加区分地插入数量如此巨大的 CSS 规则没有任何意义，and this is the **first** thing which I thought should be addressed before asking Firefox to fix itself.

This is what motivated me to actually support ABP cosmetic filters: it's easier to demonstrate that the code can be improved by actually writing it. So here it is, with [version 0.9.4.0](/gorhill/httpswitchboard/wiki/Change-log#0940), ABP cosmetic filters are supported.

The major difference with ABP implementation is that only the CSS rules which are relevant to a page are injected, which means a handful of them at most for a typical ad-driven web page, and often none at all -- as opposed to ABP which injects 20,000 CSS rules into every single web page ([as per ABP developer](https://blog.mozilla.org/nnethercote/2014/05/14/adblock-pluss-effect-on-firefoxs-memory-usage/comment-page-1/#comment-11173)). For example, visiting [www.wired.com](http://www.wired.com/) with matrix filtering turned off, only **one single CSS rule** is injected into the page by HTTPSB.

[**Edit:** after filter coverage has been extended to 99% (from 87%), the number of CSS rules injected into Wired's front page is now eight: `#header + #content > #left > #rlblock_left`, `.displayAd`, `.widget_widget_widgetwiredadtile`, `.WiredWidgetsMarketing`, `#post_nav`, `#magazine_rightRail_A`, `#leaderboard`, `#featured`]

Consider this feature early beta, and as of writing, the support is somewhere around 87% of all cosmetic filters (there is no performance issue or otherwise in supporting the missing filters, it's just a time thing). Note that I didn't spent that much time trying to optimize further than the primary proof-of-concept to show it is possible to improve memory consumption, and improve how fast web pages come to live (not injecting 20,000 CSS rules has a noticeable effect on how fast pages are parsed by the browser).

Here is a first test to compare memory consumption when loading [this page](http://vimcolorschemetest.googlecode.com/svn/html/index-c.html) in the browser:

![Memory: ABP vs HTTPSB](https://raw.githubusercontent.com/gorhill/httpswitchboard/master/doc/img/abp-vs-httpsb-mem-test1.png)<br>
<sup>**Important:** If you want to repeat the tests above, be sure that **no other extensions** than the one tested are enabled, as these other extensions may also add their own footprint to the web page. Also, the memory for the web page was forced-garbage-collected before the screenshots (using dev console).</sup>

Note that in the test above, HTTPSB had its default out-of-the-box preset blocked hosts loaded and enabled in the matrix filtering engine, which represents an extra 60,000 filter rules, something not present in ABP. Also, HTTPSB injects two [more](/gorhill/httpswitchboard/blob/master/js/contentscript.js) [scripts](/gorhill/httpswitchboard/blob/master/js/contentscript-uaspoof.js) into every pages and frames as part of its normal operation, these add up too, so the memory footprint could be even (quite I suspect) lower if it wasn't for these two extra content scripts.

Tests for screenshots above was Chromium 34 on Linux 64-bit.

Implementation ([abp-hide-filters.js](/gorhill/httpswitchboard/blob/master/js/abp-hide-filters.js) and [contentscript-elemhide.js](/gorhill/httpswitchboard/blob/master/js/contentscript-elemhide.js)) is rather modular, it doesn't really depend on anything else in HTTPSB except for the utility to extract domain name from a URL, which should be easy enough to replace.