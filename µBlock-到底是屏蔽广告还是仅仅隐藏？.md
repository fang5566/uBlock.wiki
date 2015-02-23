最近我听到许多关于 μBlock 的不实消息，这些消息并不意外地都来自匿名的渠道。

我会将它们正式记录在这里。

最近有很多人在各种场合用低劣的手段抨击 μBlock，下面是一个典型的说辞：

> 最近有人发现 uBlock 实际上没有"屏蔽"广告，仅仅是在显示以后隐藏它们，而 Adblock 才真正是在广告显示之前就屏蔽了。 

The statement above is plain fear-using-disinformation. That kind of disinformation also happens to be convenient to the incumbent blockers, and also to those who have an interest in people using those incumbent blockers.

μBlock 有两种[兼容 ABP 的过滤规则](https://adblockplus.org/zh_CN/filters)，分别是网络规则和修饰规则，其中_修饰规则_可以认为是 Adblock Plus("ABP") 的_元素隐藏_规则。

#### Network filters

The purpose of network filter is to prevent a network request to be made to a remote server, so as to prevent downloading a remote resource. µBlock will prevent the network request from even being made. This saves bandwidth, decrease privacy exposure -- as the remote server won't be able to log anything if you do not contact it.

**Short answer:** resources blocked: network requests are cancelled before they leave the browser.

#### Cosmetic filters

These filters serve to remove DOM elements from a web page. They have no value privacy-wise, it is essentially to make web page look better by removing unwanted content, which usually cannot be blocked using network filters. Just like ABP, µBlock will hide DOM elements on a web page which match cosmetic filters. µBlock uses a [different method](https://github.com/gorhill/uBlock/wiki/Cosmetic-filtering-in-%C2%B5Block:-version-0.4.0.0-update) than other big-name blockers to hide the DOM elements though.

Different classes of cosmetic filters are applied differently:

- Specific cosmetic filters: injected before page's root DOM is loaded
- Generic cosmetic filters: injected after page's root DOM is loaded
    - These are cacheable
- Cached generic cosmetic filters: injected before page's root DOM is loaded

**Short answer:** resources hidden -- in various ways depending on the class of cosmetic filters.

#### Hosts file

µBlock also support the parsing and enforcing of hosts files -- something which ABP does not. All entries in a hosts file are parsed as network filters, i.e. no resource will be fetch from a remote server which appear in a hosts file, no connection will even be attempted.

**Short answer:** resources blocked: network requests are cancelled before they leave the browser.
