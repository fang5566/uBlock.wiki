I can't answer to the review in web stores. It's unfortunate as sometimes I could help fix the problem(s), or correct inaccuracies, but the review area is not a forum, so I understand the limitations. Still, I will answer here to those reviews for which I have something meaningful to say.

***

#### Kougeru（[AMO](https://addons.mozilla.org/en-US/firefox/addon/ublock/reviews/696982/)，2015 年 4 月 8 日）

> 个人测试显示浏览器运行超过 24 小时后 ublock 占用 1.7 MB 内存，而 Adblock Plus 占用 15MB。看起来差别很大，其实差不多。

这位用户的发现存在缺陷，原因有很多。

首先，uBlock 不可能只占用 1.7 MB 内存，我猜这位用户是用 [_about:addons-memory_](https://addons.mozilla.org/en-us/firefox/addon/about-addons-memory/) 扩展得出结论的。

问题是 _about:addons-memory_ 无法显示一个扩展所用到的全部内存。uBlock 在 `about:memory` 结果列表里对应两部分，数值小的那部分列在 
`add-ons` 底下，而数值大的则列在 `window-objects > resource://gre-resources/hiddenWindow.html, id=1)` 底下。

就算把这点也考虑进去，uBlock 的内存占用也比 ABP 小，哪怕开启更多过滤规则列表（这点也可以考虑进去）。

这位用户结论的最大问题是他没有考虑到[网页打开以后增加的内存占用](https://github.com/gorhill/uBlock/wiki/Firefox-version:-benchmarking-memory-footprint)，这部分内存占用并不会被扩展计算在内，而是算成网页自身的内存占用。

这部分额外内存占用正是 ABP [最悲剧的地方](https://bugzilla.mozilla.org/show_bug.cgi?id=988266#c6)。ABP 会在每个页面**以及**页面每个 `iframe` 框架里插入超过 14,000 条 CSS 规则，在不只开启 EasyList（比如还开启了 Fanboy's Social）的情况下，插入的 CSS 规则可轻易超过 21,000 条。

相对地，uBlock 通常不插入或只插入少量 CSS 规则。

***

#### Earl Baugh（Chrome 商店，2015 年 2 月 25 日）

> 它让网站无法正常工作，比如启用后无法登录 Capitol One 360。[...] 关了所有过滤规则以后就可以用了。**一旦添加任意规则，Capitol One 就登录不了了。**

加粗的这部分说法完全是错的。

EasyPrivacy 列表才是无法登录 Capital One 360 的原因。正常来说你应该将问题汇报给 [EasyPrivacy 的维护人员](https://forums.lanik.us/viewforum.php?f=64)，同时（或者）关闭该列表。关闭以后你就可以登录 Capitol One 360 了。

用了 Adblock Plus + EasyPrivacy 一样也登录不了 Capital One 360。

我把问题汇报给了 EasyPrivacy 的维护人员：<https://forums.lanik.us/viewtopic.php?f=64&t=21247>，今后你再使用 Adblock Plus 并开启 EasyPrivacy 就可以体会到修复以后的效果了。

***

#### kreemoweet（[mozillazine.org](http://forums.mozillazine.org/viewtopic.php?p=14029145#p14029145)，2013 年 2 月 17 日）

> [...] μBlock 的开发者被人发现对他的应用和其他过滤工具做了虚假描述。

说得很模糊，没有提供任何细节。要他出示证明也一直没回应。

***

#### Connor W.（Chrome 商店，2015 年 1 月 27 日）

> 很轻量，但屏蔽了一大堆不是广告的内容，比如说屏蔽了 Google Translate 里替代的翻译，却说自己屏蔽了 225 条广告！[2 星评价]

我在 Google Translate 里测试了使用 µBlock 并开启默认过滤规则列表时的情况，可以选择替代的翻译，没任何问题。

为了重现他反映的问题，我试着开启 _"Fanboy’s Annoyance List‎"_ 以及 _"Fanboy’s Enhanced Tracking List‎"_：**还是没发现问题**。

关于数字显示高达 "225 条广告"，我再重申一次，uBlock 不是**广告过滤工具**，而是**过滤工具**，它也会根据 _EasyPrivacy_ 里的过滤规则进行屏蔽，对应这里就是有很多连到 `translate.google.*` 的网络请求被 _EasyPrivacy_ 里的 `||google.*/gen204?` 这条规则给屏蔽了。

***

#### [David H. Mason](https://plus.google.com/118169340317846488874/posts)（Chrome store，2015 年 1 月 10 日）

> 作者说它用起来的效果和 adblock 是一样的，但实际上有很多 adblock 打开后可以正常使用的网站 µBlock 打开后却用不了。例如（众多网站里的一个）：试试打开 https://nomadlist.io/ 的 map 视图，至少对我来说没法在 µBlock 启用时正常使用，但无论开没开 adblock 都可以正常使用。 [1 星评价]

map 视图在没装过滤工具或开启 Adblock Plus 的情况下也一样无法使用，我开启 μBlock 以后反而可以正常使用。貌似是随机出现的，但不管怎样，肯定不是过滤工具引起的，因为没装过滤工具的情况下问题也会出现。

这位用户不值得我感谢，因为他轻易就下了一个毫无根据的结论。

**更新：** 这位用户在 2015 年 1 月 11 日修改了他的回复：

> [...] 例如（众多网站里的一个）：试试打开 http://forum.notebookreview.com/lenovo/613094-x220-max-ram-8gb-16gb.html，至少对我来说没法在 µBlock 启用时正常使用，但无论开没开 adblock 都可以正常使用。

这个网站完全无法打开， uBlock 也无能为力：

![图 1](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/chrome-store-david-h-mason.png)

上图是我使用 Adblock Plus 打开同一个 URL 后看到的结果，不装任何过滤工具的时候也一样。换上 Firefox 等其他浏览器看到的结果也是一样的。

***

#### Michael Chadwick（Chrome 商店，2014 年 12 月 31 日）

> 我花了几个小时试着清除广告软件对我的影响（Obrona、Offers4u、SASA），包括使用恶意软件/广告软件/间谍软件移除程序、病毒扫描程序、卸载工具以及重置系统，但只有这个扩展能够清除广告软件。提示：打开扩展的选项并勾上所有过滤规则，这样之前还残留的少量广告就都消失不见了。[5 星评价]

uBlock 的目的**不是**为了移除已有的恶意软件、广告软件和间谍软件，它做不到。

uBlock 是根据所选择的过滤规则列表用于屏蔽出站网络请求和折叠 [DOM](http://en.wikipedia.org/wiki/Document_Object_Model) 元素。

似乎你只是治标，但没治本，我可不希望用户对 uBlock 抱有错误的期待。

***

#### [Brian Flores](https://plus.google.com/+BrianFloresGoesTo11)（Chrome 商店，2014 年 12 月 15 日）

> 它不如声称的那么轻量，绝对有在某些站点造成网页阻塞。屏蔽数量直线上升，使得浏览器窗口几乎被锁住。根本没必要屏蔽图标。[2 星评价]

它确实如声称的那么轻量，我有做过详细的基准测试。至于屏蔽数量，你没提供数据和重现的方法。

你声称"绝对有在某些站点造成网页阻塞"，但又不提供你所描述问题的 URL 来支持你的说法，只能说你的说法太含糊不清了。

既然有我和其他贡献者花费大量时间来开发这款[自由软件](http://en.wikipedia.org/wiki/Free_software)，你完全可以花上_几秒钟_ 提出实际的例子（比如一个 URL）来支撑你所说的问题，而且似乎这个问题只有你遇到（之前没人提到类似问题）。

至于"根本没必要屏蔽图标"，uBlock 是根据所选择的第三方过滤列表进行屏蔽的， 如果你认为屏蔽得太多，那就禁用你开启的过滤规则列表吧。

#### [Philip Jordan](https://plus.google.com/110005867636099468435) （Chrome 商店，2014 年 12 月 9 日）

> 这个扩展误杀得太厉害了，看起来弊大于利。它大大超过了它的职责范围，对我的浏览体验来说弊大于利，所以我只得把它删了。要么用回 ABP 要么两个都删了。[2 星评价]

uBlock 会解析和套用与 Adblock Plus 一样的过滤规则语法，所以你只要取消勾选不想要的规则列表就可以了。你可以只保留 _EasyList_（Adblock Plus 默认开启的列表），这样 uBlock 更节省 CPU 和内存资源。

有些用户希望比 uBlock 默认开启的规则列表屏蔽得更多点，有些用户又希望少点，_最后还是要根据这些用户的意愿勾选或取消勾选他们的规则列表。_

***

#### Robert Utner（Chrome 商店，2014 年 12 月 4 日）

> Seiten laden schneller als mit ABP, aber unzuverlässiger und Chrome frisst mehr CPU im leerlauf. [2 星评价]

Google 翻译：

> 页面加载速度比 ABP 快，但不可靠，空闲时 Chrome 会消耗更多 CPU。

"不可靠"是什么意思？没有详细说明。uBlock 会套用 ABP 所使用的过滤规则。

uBlock 在空闲时不会消耗比 ABP 更多的 CPU 资源。回复时应该提供**真实的**测试数据和测试方法，测试也要像我一直以来所进行的那样严格。这位用户回复的观点缺乏证据支持，而且和我一直以来进行的测试结果正好相反。

***

#### Joshua Nicholson（Chrome 商店，2014 年 11 月 2 日）

> 请取消默认屏蔽社交媒体的设置，不是所有技术高手都抗拒社交媒体。[4 星评价]

我是从另一个角度来看待这个问题的。

默认开启 _"Fanboy's Social Block List"_ 是为了减少隐私暴露，使用这个列表与变得"抗拒社交媒体"无关，在 uBlock 看来它是一份对保护隐私很有帮助的过滤列表。

在任何情况下，你都可以轻易取消勾选它。

***

#### Etienne Levesque Guitard (Chrome store, 20 October 2014)

> Fast but overly zealous blocker. Blocks much more than ads, like Google Analytics, Google and Facebook-based single sign-ons, etc.
> I just want an ad blocker. [2-star rating]

Then just un-select all lists except _EasyList_ from the _"3rd-party filters"_ in the dashboard. This way you will end up with an ad blocker which is even leaner and faster.

***

#### Bryan Smith (Chrome store, 15 October 2014)

> It filters out too much, so I am constantly having to whitelist things (like instapaper.com?). Great performance, but too twiddly for me. [2-star rating]

µBlock will block according to whatever filter lists are selected. If it blocks too much, remove the filter lists you do not want. If it doesn't block enough, add the filter lists you want. Most filter lists are maintained by 3rd parties, so if one filter list blocks something which you believe should not be blocked, bring the issue to the maintainer(s).

I did try specifically [instapaper.com](https://instapaper.com), and it appears it was working just fine. Whatever _specific_ is not working should be brought as an issue.

I personally use [more than the default filter lists](https://github.com/gorhill/uBlock/wiki/Filter-lists:-gorhill), and I barely have to whitelist any site, so I am rather skeptical at the claims of _"constantly having to whitelist"_.

***

#### Павел Базута (Chrome store, 2 October 2014)

> Программа врет ! Даже проверил! Она всегда будет показывать на 2-3 единицы больше заблокированных реклам чем к примеру Adblock Потому что в ней специально так сделано , мол смотрите она лучше проверьте даже сами! в главном меню гугл хрома! Продолжаю дальше пользоваться Adblock - он не заменим!!!!

I have no idea what the topic is (the translation by Google Translate is of no help), but the first sentence, _"Программа врет !"_, translates into _"The program is lying!"_ (as per Google Translate).

My answer: No, I am not lying. If I could understand the issue, I am sure I could provide a better answer to counter the unsubstantiated accusation.

[Translation from Russian by a contributor (thanks):]

> "The program is lying! I even checked it. It will always show 2-3 extra blocked ads compared to Adblock because it is how it's built, as if saying 'look, it is better, see for yourself!' In the main menu of Google Chrome! I will continue to use Adblock - it cannot be replaced!!!!"

With the same filter lists, µBlock and ABP will block the same amount of network requests. However µBlock comes with more filter lists selected out of the box, so as a result it will block more than ABP with default settings. µBlock has definitely more useful blocking potential than ABP: µBlock support hosts files, dynamic filtering, and also local mirroring helps prevent remote connections to various CDNs.

***

#### David A (Chrome store, 14 September 2014)

> Now I know why the cpu and memory is so low. This crap doesnt even save ad filters permanently. Even the ones you subscribed to. little ads come back when you refresh the page. Refresh a page again and they are gone? Its like its playing hide and go seek. [2-star rating]

The reason the memory and CPU is low (thanks for noticing) is the code was written from scratch with performance in mind, using benchmarks to drive development. It supports almost 100% of Adblock Plus filter syntax. The behavior your are seeing is not normal. If you could give me a URL where the problem occurs (see it as your contribution to the project), I could investigate.

***

#### Chris Whitaker (Chrome store, 2 September 2014)

> Going to have to agree with another reviewer - this blocker is great on memory usage, but blocks many other fields (i.e. my insurance company's login fields, the Target.com search box).  [...] [4-star rating]

Just to highlight how important it is to be specific when something doesn't work... Here I am given something **specific**: _"blocks [...] the Target.com search box"_. So **now** I can investigate. Well, the problem exists also with Adblock Plus, as the issue is caused by a filter in _EasyPrivacy_. Thus to workaround that filter which break target.com, [I created an exception filter](https://github.com/gorhill/uBlock/commit/6cc70d5c284f14e0c5fb2aa6c0fe184d6347b843) to cancel the one causing problem in _EasyPrivacy_.

µBlock has no control over _EasyList_, _EasyPrivacy_, these are hosted on Adblock Plus server.

***

#### Paul Kelly (Chrome store, 2 September 2014)

> This is a very good blocker that needs refinement. It blocks too many non-ad fields, such as blanks to enter passwords and usernames. This app could be the best with tweaks, but AdBlock Plus remains the reference standard. [4-star rating]

µBlock enforces Adblock Plus's _EasyList_ and _EasyPrivacy_, so if µBlock blocks more stuff than Adblock Plus with the **same filter lists** (_EasyList_ + _EasyPrivacy_, as per [EFF's advice](https://www.eff.org/deeplinks/2012/04/4-simple-changes-protect-your-privacy-online)), then this is a bug and it should be reported with appropriate details so that I can reproduce it, investigate it and fix it. I can't fix things which I am not aware are broken.

***

#### _Review removed_ (Chrome store, 1 September 2014)

> При запуске в коде страницы появляется вставка на какой то сайт hxxp://www.faceporn.net/free `<style id="ublock-preload-1ae7a5f130fc79b4fdb8a4272d9426b5">[href^="http://www.faceporn.net/free?"]
{display:none !important;}</style>` [1-star rating]

Google translate:

> When you run the code page appears insert on what that's hxxp://www.faceporn.net/free `<style id="ublock-preload-1ae7a5f130fc79b4fdb8a4272d9426b5">[href^="http://www.faceporn.net/free?"]
{display:none! important;}</style>`

See [issue #161](https://github.com/gorhill/uBlock/issues/161). The following filter is in [_EasyList_](https://easylist-downloads.adblockplus.org/):

    ##a[href^="http://www.faceporn.net/free?"]

The purpose of this filter is to **remove** links to `www.faceporn.net` from a web page.

High generic filters are the most challenging to implement performance-wise. µBlock internally classifies high generic filters into three sub-categories, _high-low_, _high-medium_ and _high-high_ generic. The filter above is classified internally by µBlock as a _high-medium_ generic filter.

High-medium generic filters are implemented as follow: All the high-medium generic filters which matches the 8 first characters of the URL of a link on a web page will be seen as relevant to the web page and thus a CSS selector based on these filters will be injected in the web page, in order to hide the unwanted links. Now the above filter, as per implementation happens to match the ubiquitous links to `WWW.FACEbook.com`, and thus will be inserted as a CSS selector whenever links to Facebook are found on a web page.

Note that Adblock Plus also injects `a[href^="http://www.faceporn.net/free?"]` in every page, but unlike  µBlock, it is inserted in every page unconditionally, while µBlock tries as much as possible for performance-purpose to inject it only where it may be needed.

***

#### Feng Wang (Chrome store, 26 August 2014)

> 经常性的导致网页net::ERR_BLOCKED_BY_CLIENT
> 换回ADB [3-star rating]

Google translate:

> Frequent causes web `net::ERR_BLOCKED_BY_CLIENT`
> Exchange ADB

It's what is logged in the dev console when net requests are blocked. This is actually a **good** thing, this proves the extension does what it says it does -- blocking.

Adblock Plus will also causes `net::ERR_BLOCKED_BY_CLIENT` to be logged for each net request it blocks, it's no different.

***

#### Robert Lillywhite2 (Chrome store, 24 August 2014)

> At the start, this did what I wanted it to. I unfortunately have some adware on my laptop, which I can't get rid of and is annoying. This blocker stopped the adware doing anything on Chrome, but the other day it just stopped working. I uninstalled and reinstalled it and installed several other blockers, however none do what I want. This is just a slightly lighter version of other adblockers. [1-star rating]

Sorry about your adware/malware. µBlock is a blocker, it's purpose is not to scan and clean your PC. It makes no sense to expect µBlock to do so. You will have to fix your adware/malware problem with a proper tool, blaming µBlock won't fix your real problem.

***

#### Davis Graham (Chrome store, 18 August 2014)

> It's ok but there better ones out there. [1-star rating]

Ok. I am willing to work to improve it though. But I do realize that regardless how I try to make it better, there will always be people ready to rate as low as possible. I mean some people disliked [this](https://www.youtube.com/watch?v=IIJzCeYsy2c), or [this](https://www.youtube.com/watch?v=DlJ0ATDkxko), so an uninspiring computer tool which will be remembered by nobody in some near future is orders of magnitude more likely to be completely thumbed down.

***

#### Barfin Bob (Chrome store, 24 June 2014)

> Scrambles several websites I visit: Star-Telegram comment section in particular, slows down page loading, and the developer is an unknown. Uninstalled. [1-star rating]

The problem with the comment section at [Star-Telegram](http://www.star-telegram.com/) is due to the use of _EasyPrivacy_ list. I found the problem also occurs with _Adblock Plus_ if _EasyPrivacy_ is checked. ([test page](http://www.star-telegram.com/2014/06/24/5922649/us-plans-child-migrant-processing.html) where I spotted the problem.)

June 28: Found that problem is that `http://media.star-telegram.com/mistats/sites/dfw/startelegram.js` is being filtered by `/mistats/*` in _EasyPrivacy_. `@@||media.star-telegram.com/mistats/sites/dfw/startelegram.js^$domain=star-telegram.com` has been added to the project's own filters to fix the problem.