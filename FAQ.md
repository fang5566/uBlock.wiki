收集一些我被问过的问题，有一些是我回答过的答案，还有一些是我想提供的答案。

#### 能屏蔽 Youtube 的广告吗？

因为 EasyList 目前有这样的规则，所以没错，我们能屏蔽 Youtube 的广告。

#### 有了 uBlock 以后还需要安装其他过滤工具吗?

It all depends of the filter lists you use, and whether you use dynamic filtering in uBlock. I run benchmarks regarding blocking efficiency, this may help you decide whether you should keep another blocker to complement uBlock, or whether you should drop it and further configure uBlock to block more: [uBlock and others: Blocking ads, trackers, malwares](https://github.com/gorhill/uBlock/wiki/%C2%B5Block-and-others:-Blocking-ads,-trackers,-malwares). The [resulting diffs](https://github.com/gorhill/uBlock/wiki/%C2%B5Block-and-others:-Blocking-ads,-trackers,-malwares#data-diffs) are particularly useful in making a decision.

#### 无法屏蔽 Google 搜索的广告

如果你开启了 EasyList，uBlock 就会屏蔽 Google 搜索结果中的广告。

如果你在 uBlock 控制面板的_"自定义规则 "_ 页面中添加了无效的修饰规则，它会破坏了整个修饰规则的功能，具体表现为 Google 搜索结果中的广告无法屏蔽。

#### 有考虑推出 Firefox 的稳定版吗？

是的。

#### uBlock 和 µTorrent 有关系吗？

没有。

#### 规则列表多久更新一次？

目前来说，一份规则列表在四天后就认为是“过时了”。

#### 怎么才能显示 Google 的文字广告？

你可以*专门* 针对 Google 搜索页面建立一份白名单，我自己是这样子的：

    www.google.ca/search*

如果是你，只要将 `google.ca` 替换为你要的 Google 搜索域名。

在 uBlock 控制面板的_白名单_ 标签页下就是白名单，它可以用来完全禁用 uBlock。

#### 貌似网页只剩下文字了

可能是你在控制面板的_"我的规则 "_板块添加了错误的规则，你得找到并删除那条规则。比如说，像这样的规则：

    http:

肯定会引起上述问题。

#### 图标上显示的数量非常高，这不会减慢 µBlock 吗？

- 在纯文本编辑器中创建一个新文件
- 输入“1”
- 注意文本编辑器有没有卡
- 将“1”替换为“1,000,000”
- 文本编辑器卡了吗？

听起来很荒唐？但就是这样。声称图标上的数量很高会减慢 uBlock 是错误的。它就是一个已拦截网络请求的计数器，只是个数字。

#### 我担心它不稳定，我要等 1.0 版本出来再用吗？

其实 uBlock 挺稳定的。版本号主要是便于区分不同的发布版本，此外别无他用。

#### 有类似 ABP 的 YouTube 规则列表（或是类似 ABP 中的 Facebook 规则列表）吗？

这些规则列表没有标明符合“知识共享”许可协议，所以 uBlock 不会自带这些规则列表。不过你还是可以在“第三方规则列表”的“自定义”部分手动添加。你可以在该页面找到各种外部规则列表的 URL：[来自互联网各处的规则列表](https://github.com/fang5566/uBlock/wiki/%E6%9D%A5%E8%87%AA%E4%BA%92%E8%81%94%E7%BD%91%E5%90%84%E5%A4%84%E7%9A%84%E8%BF%87%E6%BB%A4%E8%A7%84%E5%88%99%E5%88%97%E8%A1%A8)。

#### 你开发 uBlock 有让人付过钱吗？

没有。

我喜欢写代码，想要的回报只是看到我的成果对别人有用，有时这种方式会[让人意想不到](https://www.youtube.com/watch?v=90NsjKvz9Ns)。

#### 为什么不是首先制作 Firefox 版而先制作了 Chromium 版？

在尽可能少的语句中解释，并尽可能少地披露私人事项：

- 2013 年秋季
- 我是一名 Firefox/NoScript 用户
- 其他用户是 Chromium/ABP
- 担心 Chromium 用户不能防止 `iframe` 随意加载（相对于 Firefox/NoScript）
- 快速地查看了 Chrome 的 API [并自制了](https://news.ycombinator.com/item?id=6871331) 一个粗制的 `iframe` 拦截器
