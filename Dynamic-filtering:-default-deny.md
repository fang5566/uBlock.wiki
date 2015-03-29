[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

默认拒绝是动态过滤特性提供的一种强大的屏蔽模式，适合用户准备好初次访问页面时就遇到需要恢复被屏蔽元素，并接受以下关于大多数第三方资源的看法，即大多数第三方资源：

- 并不_都_ 要获取
- 增加了隐私暴露

![默认拒绝](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-dd-01.png)<br>
<sup>开启默认拒绝模式，默认屏蔽所有第三方网络请求。</sup>

关于一条网络请求是否为第三方的定义如下：如果一条网络请求的域名与产生这条请求的网页的域名不一致，则为第三方请求。这里说的域名信息都来自官方的 [Public Suffix 列表](https://publicsuffix.org/)。

使用默认拒绝模式的好处有很多，比如：

- 提高网页载入速度
- 减少带宽消耗
- 减少隐私暴露
- 提高浏览器安全性
- 节省浏览器内存和 CPU 占用

但这些好处并非唾手可得，通常默认拒绝模式需要你在初次访问网页时做些调整。以访问 [The Guardian](http://www.theguardian.com/) 网站为例：

![默认拒绝](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-dd-03.png)

如上图所示， 你需要解除对 `theguardian.com` 相关的一些第三方域名的屏蔽，否则网页无法正常显示和运行。注意那些深灰色的 `noop` 规则就是用来解除域名屏蔽的。

`noop` 规则与 `allow` 规则（绿色）的不同之处在于：`allow` 规则会忽略所有用于屏蔽的静态过滤规则，而 `noop` 规则只会忽略动态过滤规则，对静态过滤规则不会有任何影响。

~~别忘了所有规则一旦设置（或取消设置）完就立刻变成了永久规则。~~ 从 v0.8.8.0 开始你需要点击锁头图标才可以保存你的规则，因为默认所有规则都是临时规则。你可以随意把玩这些规则而不用担心污染了已有的规则集。如果你想保存某个站点的规则，只要点击锁头图标就可以了，但必须保证面板至少有一条临时规则图标才会出现。

你可以一键点击关闭当前站点的默认拒绝模式，只要点击 "3rd-party" 那里的本地单元格将其设置为 `noop` 即可，就像下面这样：

![默认拒绝](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-dd-02.png)<br>
<sup>默认拒绝模式已取消。请注意图中 3rd-party frames（第三方框架）仍处于屏蔽状态：高优先级单元格的规则不会被低优先级单元格的规则覆盖。</sup>

关闭当前站点（上例的 [The Guardian](http://www.theguardian.com/) 网站）的默认拒绝模式对静态过滤规则（例如 _EasyList_、_EasyPrivacy_ 等）**没有**任何影响。以上图为例，所有第三方框架仍处于屏蔽状态，[有利于保护用户隐私和安全](https://github.com/gorhill/uBlock/wiki/Dynamic-filtering:-Benefits-of-blocking-3rd-party-iframe-tags)。

***

与 [µMatrix](https://github.com/gorhill/uMatrix)、[RequestPolicy](https://addons.mozilla.org/zh-CN/firefox/addon/requestpolicy/) 和 [Policeman](https://addons.mozilla.org/zh-CN/firefox/addon/policeman/) 相比， uBlock 动态过滤特性最大的不同是规则都是三进制的，而不是二进制。

***
> working on it.. topic to cover:
> 
> no need to use malware domain lists since all 3rd-parties are blocked by default = leaner uBlock
>
> ubiquitous servers blocked by default, i.e. no need to pre-emptively block facebook, google, twitter, linkdin, etc. to prevent tracking by these
>
> provide many real-life examples of how easy it is to un-break websites