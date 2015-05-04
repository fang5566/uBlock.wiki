对我来说 0.4.0.0 版本是 uBlock 的一个重要里程碑，所以我将 0.3.2.3 版本号直接跳升到 0.4.0.0。

相比 Adblock Plus，uBlock **并没有**将**所有**通用修饰规则都插入到每个页面以及一个页面的每个内嵌框架，所以 uBlock 让页面加载速度更快，同时打开网页后的内存占用明显更少。

为了能够做到只插入和网页有关的修饰规则（而不是所有修饰规则），uBlock 会等待主 DOM 载入完毕，然后调查并收集页面的信息以便找出该页面需要插入哪些修饰规则。

这样做显著优化了内存占用，提升了页面加载效率，使得用户可以自由开启更多的过滤规则列表，却不会明显降低浏览器运行速度或导致低配置设备无法正常使用（例如：["Acer C720 running slow"](http://www.reddit.com/r/chromeos/comments/2d60ed/acer_c720_running_slow/cjmkbgy)）。

但它有一点稍显麻烦，就是本该通过修饰规则隐藏的 HTML 元素**有可能**在消失前短暂闪现一下（不过实际上我很少遇到），原因是经过调查所挑选的通用修饰规则可能在网页显示之后才生效。

解决该问题的一种办法是引入之前说的基于实体的修饰规则。这种新型修饰规则可在主 DOM 载入完毕以前插入，使得目标 HTML 元素早在网页显示之前就被隐藏。

到目前为止只有用于隐藏 Google 搜索页面广告的通用规则可从中受益，而且是这类修饰规则的最佳应用场景，因为所有广告肯定得在 `google.com`、`google.ca`、`google.com.br` 等 Google 搜索页面中隐藏。例如有些针对 `google.*` 的基于实体的修饰规则，它们只会插入到任意的 Google 域名。之所以 Adblock Plus 必须使用通用修饰规则来隐藏 Google 搜索页面的广告是因为它不支持在修饰规则的主机名后缀使用通配符。

还有就是基于实体的规则不适合应对大量的通用修饰规则（_EasyList_ 里可有 14,000 多条修饰规则啊）。

Version 0.4.0.0 introduces a cache mechanism for cosmetic filters. All generic filters which are picked as relevant will be remembered the first time they are encountered, and injected early in subsequent visits of pages with the same hostname. This brings µBlock much closer to ABP by the way web page behaves, while preserving the highly efficient approach of injecting only a handful of generic cosmetic filters on a web page.

Benchmarking heavy sites (such as `si.com` which I use as a reference benchmark for development purpose to find performance hot spots in the cosmetic filtering code) ~~suggests~~ I confirm that with version 0.4.0.0, web page will load even more efficiently than before ([changes in version 0.3.2.2](https://github.com/gorhill/uBlock/releases/tag/0.3.2.2) also probably contribute to this), despite the added overhead of caching. This caching mechanism will increase the memory footprint of µBlock, but only marginally from what I've seen.

This is the result of profiling `www.si.com` -- page loaded 10 times, hence timing values must be divided by ten to obtain per-page timings:

##### uBlock 0.3.0.0：

![uBlock 0.3.0.0](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/profiling-cosmetic-filters-v0.3.png)

##### uBlock 0.4.0.0：

![uBlock 0.4.0.0](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/profiling-cosmetic-filters-v0.4.png)

While at it, I decided to make use of this caching mechanism to also take care of hiding HTML elements linked to blocked net requests, such that elements which are destined to have their net request blocked will be hidden even before their net request is fired in the browser.