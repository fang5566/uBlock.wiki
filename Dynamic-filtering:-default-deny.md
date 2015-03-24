[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

默认拒绝是动态过滤特性提供的一种强大的屏蔽模式，适合用户准备好初次访问页面时就遇到需要恢复被屏蔽元素，并接受以下关于大多数第三方资源的看法，即大多数第三方资源：

- 并不_都_ 要获取
- 增加了隐私暴露

![默认拒绝](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-dd-01.png)<br>
<sup>开启默认拒绝模式，默认屏蔽所有第三方网络请求。</sup>

关于一条网络请求是否为第三方的定义如下：如果一条网络请求的域名与产生这条请求的网页的域名不一致，则为第三方请求。这里说的域名信息都来自官方的 [Public Suffix 列表](https://publicsuffix.org/)。

The benefits of using default-deny are plenty:

- Faster page load
- Reduction of bandwidth consumption
- Reduction of privacy exposure
- Increase browser security
- Easier on your browser's memory and CPU footprint

The advantages do not come for free. Often, default-deny will require a bit of work the first time you visit a web site. Using [The Guardian](http://www.theguardian.com/) as our current example:

![Default-deny](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-dd-03.png)

As seen in the picture above, a few 3rd-party domains related to `theguardian.com` had to be un-blocked for the page to display and behave properly. Notice that `noop` rules (dark gray) were used to un-block the domains.

A `noop` rule is different than an `allow` rule (green): an `allow` rule will cause all block filters from static filtering to be bypassed, while a `noop` rule will just disengage dynamic filtering and keep static filtering engaged.

~~Keep in mind that all rules are permanent as soon as they are set (or unset).~~ As of v0.8.8.0, you need to click the padlock to save your rules: all rules are now temporary by default. This allows users to fiddle with rules without worries about polluting their good ruleset. When you want to keep rules for a specific site, click the padlock. The padlock appears if and only if there is at least one temporary rules in the pane.

You can disengage default-deny for the current site with one click: set the "3rd-party" local setting to `noop` if you prefer to work this way:

![Default-deny](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-dd-02.png)<br>
<sup>Default-deny cancelled locally. Notice that the blocking of 3rd-party frames is still in effect: cells with higher precedence won't have their rules overriden by cells with lower precedence.</sup>

This results in default-deny being disengaged for the current site ([The Guardian](http://www.theguardian.com/) in our example), **while** keeping engaged static filtering (_EasyList_, _EasyPrivacy_, etc.). In this particular example, as can be seen in the picture, 3rd-party frames will still be blocked (usually a [good thing privacy- and security-wise](https://github.com/gorhill/uBlock/wiki/Dynamic-filtering:-Benefits-of-blocking-3rd-party-iframe-tags)).

***

This is an important aspect of  µBlock's dynamic filtering compared to [µMatrix](https://github.com/gorhill/uMatrix), [RequestPolicy](https://addons.mozilla.org/en-us/firefox/addon/requestpolicy/), [Policeman](https://addons.mozilla.org/en-us/firefox/addon/policeman/): in µBlock, rules are ternary, not binary.

***
> working on it.. topic to cover:
> 
> no need to use malware domain lists since all 3rd-parties are blocked by default = leaner uBlock
>
> ubiquitous servers blocked by default, i.e. no need to pre-emptively block facebook, google, twitter, linkdin, etc. to prevent tracking by these
>
> provide many real-life examples of how easy it is to un-break websites