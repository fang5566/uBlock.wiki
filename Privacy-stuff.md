##### 简介

如果你真的很关心你的隐私（不希望成为跟踪、数据挖掘等行为的对象），uBlock 会是你的得力助手，甚至你还可以开启 _EasyPrivacy_（ 任何"广告过滤工具"都会这么做）。如果你有更高的要求，[HTTP Switchboard](https://github.com/gorhill/httpswitchboard#http-switchboard-for-chromium) 会是一种更好的选择：你可以用它完全展现和控制网页的行为。

##### 设置

与 HTTP Switchboard 不同的是 uBlock 无法拦截 cookie 标头。所以对隐私特别在意的用户来说，强烈建议按下面这么做...

- 启用_"内容设置 "_ / _"Cookies"_ 里的_"阻止第三方 cookie 和站点数据 "_选项。
    - 启用后的效果很好，详见[基准测试结果](https://github.com/gorhill/uBlock/wiki/%C2%B5Block-and-others:-Blocking-ads,-trackers,-malwares)里的"出站 cookies"。
    - 但它可能会破坏某些网站的功能，比如不能在 Youtube 进行评论。
    - 你还需要知道它会一并阻止本地存储数据，不单单是 cookie。
- 启用_"内容设置 "_ / _"插件 "_里的_"点击后运行 "_选项。
- 禁用_"预测网络行为以便改善页面载入性能 "_选项，因为即使请求被屏蔽，它仍会触发相关的 DNS 查询（参见 issue #232）。

##### 命令行开关

在意意思的用户可能会对下列命令行开关感兴趣：

- `--disable-component-extensions-with-background-pages`
    - _"禁用后台页面所使用的默认组件扩展 "_（[参考文章](http://peter.sh/experiments/chromium-command-line-switches/#disable-component-extensions-with-background-pages)）
    - 似乎会阻止浏览器以后台进程形式启动 Hangout 服务。原本就算你不使用 Google Hangout，Chromium 也会启动[该进程](https://code.google.com/p/chromium/codesearch#chromium/src/chrome/browser/resources/hangout_services/background.html)。
    - 对于其他基于 Chromium 的浏览器，有可能有更多功能会被禁用，你得自己判断这么做是好是坏。
- `--disable-background-networking`
    - _"禁用数个后台运行网络请求的子系统 "_（[参考文章](http://peter.sh/experiments/chromium-command-line-switches/#disable-background-networking)）
- [我会在发现有意思的新开关时添加到这里]

另一个功能强大的命令行参数是：

- `--host-rules="MAP *.google-analytics.com 0.0.0.0","MAP *.googleadservices.com 0.0.0.0","MAP *.doubleclick.net 0.0.0.0","MAP *.googletagservices.com 0.0.0.0"`
    - 此开关会将那些主机名（或其他任何主机名）定向到 0.0.0.0 这个 IP 地址（[参考文章](http://peter.sh/experiments/chromium-command-line-switches/#host-rules)），达到高效屏蔽的目的（甚至可以用在 uBlock 这类扩展被禁用的 Chrome 商店里）。
    - _但请注意用此开关屏蔽主机名可能会破坏部分网站的功能，所以最好是使用 HTTP Switchboard，因为你可以将这些出现无法使用问题的网站加为白名单。或者，你也可以使用下面提到的 `important` 规则选项_。

##### 有关 EasyPrivacy

In case you were not aware, using _EasyPrivacy_ doesn't protect completely against Google Analytics. So if you were using Adblock Plus with _EasyPrivacy_ (as [recommended by the EFF](https://www.eff.org/deeplinks/2012/04/4-simple-changes-protect-your-privacy-online)), you might have thought you were protected against Google Analytics. This is not necessarily the case.

If you are using µBlock, it protects you *more* against Google Analytics out of the box -- via _"Peter Lowe's Ad server"_ list. Yet, given that an exception filter may exist somewhere in one of the many lists, blocking Google Analytics (or similarly ubiquitous hostnames) is not possible with preset filter lists.

##### 覆盖例外规则

However, in [µBlock 0.5.5.0](https://github.com/gorhill/uBlock/releases/tag/0.5.5.0) a new filter option `important` was introduced with the consequence that corresponding exception rules are ignored. Example: Adding

    ||google-analytics.com^$important

to _"Your filters"_ blocks Google Analytics regardless of existing exception rules. You can restrict this rule to specific domains like

    ||google-analytics.com^$important,domain=example1.com|example2.com

Or to all third-parties:

    ||facebook.com^$important,third-party
    ||linkedin.com^$important,third-party

##### Twitter widget

It's unclear why this one is not blocked by Fanboy Annoyance, as the list already blocks many other twitter widget-related stuff. So if you use above list, you may want to add the following to your filters:

`||platform.twitter.com/widgets.js$third-party`

##### Gravatar (et al)

Each time you visit a site which pull cute little avatar images aside (typically) a commenter's name, there is a corresponding request to [Gravatar](https://gravatar.com)'s web site, and the HTTP `referer` header contains the site you are visiting. The tracking potential is too much for me, so I block all these requests:

`||gravatar.com^$third-party`

It's unclear if, and how much this breaks things. But will prevent your browsing habits to be disclosed to gravatar.com. We can live without these cute thumbnails, can't we?

But this applies to any domain which is ubiquitous enough, `gravatar.com` is just one example among so many. 

To deal with this easily, [HTTP Switchboard](https://github.com/gorhill/httpswitchboard) is the best tool, as to blacklist a ubiquitous domain with 100% certainty is simply a matter of point and click.