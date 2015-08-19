最近我听到许多关于 uBlock 的不实消息，这些消息并不意外地都来自匿名的渠道。

我会将它们正式记录在这里。

最近有很多人在各种场合用低劣的手段抨击 uBlock，下面是一个典型的说辞：

> 最近有人发现 uBlock 实际上没有"屏蔽"广告，仅仅是在显示以后隐藏它们，而 Adblock 才真正是在广告显示之前就屏蔽了。 

这种说法是想通过歪曲事实引起人们对 uBlock 的担忧，这类不实消息也恰巧有利于现有的广告过滤工具，甚至有利于对现有广告过滤工具的用户有兴趣的一部分人。

Also another myth: I've seen in [many](https://np.reddit.com/r/AskReddit/comments/35s2je/whats_a_product_that_everybody_uses_but_nobody/cr7h8l6) [places](https://twitter.com/1v1MeInBed/status/611658444244951040) [lately](https://np.reddit.com/r/explainlikeimfive/comments/363569/eli5_how_come_adblockublock_doesnt_let_the_ad/crafo5p?context=3) [the](https://www.reddit.com/r/softwaregore/comments/3g8gg3/youtube_has_found_a_new_way_to_prevent_you_from/ctvybvc) following assertion:

> ublock blocks ads just like adblock plus, but triggers the ads API to think it got viewed

Completely false. uBlock Origin does not "trigger" any "ads API" (whatever that is). It prevents network requests from being made according to filter lists (or [dynamic filtering rules](https://github.com/gorhill/uBlock/wiki/Dynamic-filtering)) so that your browser does not connect to remote servers, period.

***

任何声称 uBlock 无法按照预期屏蔽网络请求的人都应该新建一个 [issue](https://github.com/gorhill/uBlock/issues) 并附带**所有**细节描述 。如果该 issue 无法得到满意处理，这些人应该向 [PRISM Break project](https://github.com/nylira/prism-break/issues) 报告他们发现的问题及证据以保证 [uBlock](https://prism-break.org/en/projects/ublock-origin/) 从该项目中移除。

***

uBlock 有两种[兼容 ABP 的过滤规则](https://adblockplus.org/zh_CN/filters)，分别是网络规则和修饰规则，其中_修饰规则_ 可以认为是 Adblock Plus("ABP") 的_元素隐藏_ 规则。

#### 网络规则

**简答：** 资源被屏蔽，网络请求在离开浏览器之前就已经被取消。

网络规则的目的是阻止网页发送网络请求给远端服务器来下载远端资源，uBlock 甚至可以阻止正在发送的网络请求，达到节省带宽，减少隐私暴露的目的，毕竟如果你没有连接远端服务器，它就无法记录你的任何信息。

#### Hosts 文件

**简答：** 资源被屏蔽，网络请求在离开浏览器之前就已经被取消。

uBlock 也支持解析和应用 hosts 文件，而这点 ABP 是做不到的。所有 hosts 文件中的条目都会被解析为网络规则，这就意味着网页不会从 hosts 文件中的远端服务器获取任何资源，甚至不会尝试建立连接。

![uBlock blocks reliably](https://raw.githubusercontent.com/chrisaljoudi/uBlock/master/doc/img/ublock-blocks.gif)<br><sup>已屏蔽的网络请求被扼杀在萌芽状态。</sup>

#### 修饰规则

**简答：** 用来隐藏资源，根据修饰规则的类型不同，实现方式也有所不同。

修饰规则的作用是移除网页上的 DOM 元素。在保护隐私方面它没什么价值，它基本上是用来移除无用的内容使网页更美观，而这些内容通常无法用网络规则来屏蔽。就像 ABP 一样，uBlock 会根据匹配的修饰规则隐藏网页上的 DOM 元素。不过，uBlock 使用一种与其他“大牌”过滤扩展[有所不同](https://github.com/fang5566/uBlock/wiki/uBlock-0.4.0.0-%E7%89%88%E6%9C%AC%E6%9B%B4%E6%96%B0%EF%BC%8C%E5%BC%95%E5%85%A5%E4%BF%AE%E9%A5%B0%E8%A7%84%E5%88%99)的方式隐藏 DOM 元素。

不同类型的修饰规则实现方式也有所不同：

- 特定的修饰规则：在网页最顶层 DOM 加载之前就插入规则
    - 不会有闪烁
- 通用的修饰规则：在网页最顶层 DOM 加载之后才插入规则
    - 规则可缓存
    - 由于这些修饰规则是在页面加载后被应用，DOM 元素**有可能**在它们被渲染之后才被隐藏
    - 注意上面加粗的"有可能"：一般情况下，你不会看到这种情况。计算机速度越慢，出现的可能性越高
- 缓存的通用修饰规则：在网页最顶层 DOM 加载之前就插入规则
    - 不会有闪烁

#### 有关网络过滤的更多细节

在一条网络请求被过滤时，uBlock 和 ABP **都会**折叠任何已屏蔽请求的 DOM 副本。在这种情况下，它们都以同样的方式工作，即用一条并不真实存在的修饰规则匹配这条已屏蔽请求的 DOM 副本。

对于 uBlock 和 ABP **两者**，这都是在 DOM 加载**之后**发生的，因此在这两种情况下，用户**可能**会直观地看到占位符在页面加载之后才被折叠。

然而，uBlock 在这种情况下有一个优点：因为它不会在页面中（以及页面的所有内嵌框架中）插入数千条 CSS 规则，这意味着它自己可以更快地处理折叠已屏蔽网络请求 DOM 副本这项任务。在这个[测试页面](http://raymondhill.net/ublock/tiles1.html)中可以更清晰地理解这点：

- Chromium + uBlock：最小的闪烁 (有时没有)
- Chromium + ABP：明显的闪烁
- Firefox + uBlock：没有闪烁
- Firefox + ABP：没有闪烁

uBlock 的另一个优点就在这里，这些已屏蔽网络请求的已折叠的 DOM 副本会在内部被临时缓存为特定的修饰规则。
