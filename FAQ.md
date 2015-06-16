收集一些我被问过的问题，有一些是我回答过的答案，还有一些是我想提供的答案。

#### 有什么样式能改善用户界面，提高它的使用性？

Yes, it is called [uBlock Deluxe](https://github.com/Gitoffthelawn/uBlock-Deluxe).  It is a pure UI overlay which does not impact the uBlock Origin filtering engine, so there is no harm in trying it.  To use it, install uBlock Origin, and then follow the instructions on the [uBlock Deluxe github repository](https://github.com/Gitoffthelawn/uBlock-Deluxe) to add the UI enhancement overlay.

#### uBlock Origin 能屏蔽 Youtube 的广告吗？

因为 EasyList 目前有这样的规则，所以没错，我们能屏蔽 Youtube 的广告。

#### 有了 uBlock 以后还需要安装其他过滤工具吗?

这完全取决于你使用哪些过滤规则列表，以及是否使用 uBlock 的动态过滤功能。我有针对屏蔽效率进行过基准测试，它或许有助于你判断是否要安装其他过滤工具作为 uBlock 的补充，或卸载其他工具并继续设置 uBlock 以便屏蔽更多内容，具体请见：[uBlock 和其他工具在屏蔽广告、跟踪行为和恶意域名方面的比较](https://github.com/fang5566/uBlock/wiki/uBlock-%E5%92%8C%E5%85%B6%E4%BB%96%E5%B7%A5%E5%85%B7%E5%9C%A8%E5%B1%8F%E8%94%BD%E5%B9%BF%E5%91%8A%E3%80%81%E8%B7%9F%E8%B8%AA%E8%A1%8C%E4%B8%BA%E5%92%8C%E6%81%B6%E6%84%8F%E5%9F%9F%E5%90%8D%E6%96%B9%E9%9D%A2%E7%9A%84%E6%AF%94%E8%BE%83)。还有里面的[测试结果差异](https://github.com/fang5566/uBlock/wiki/uBlock-%E5%92%8C%E5%85%B6%E4%BB%96%E5%B7%A5%E5%85%B7%E5%9C%A8%E5%B1%8F%E8%94%BD%E5%B9%BF%E5%91%8A%E3%80%81%E8%B7%9F%E8%B8%AA%E8%A1%8C%E4%B8%BA%E5%92%8C%E6%81%B6%E6%84%8F%E5%9F%9F%E5%90%8D%E6%96%B9%E9%9D%A2%E7%9A%84%E6%AF%94%E8%BE%83#%E6%95%B0%E6%8D%AE%E5%B7%AE%E5%BC%82)也对你做决定很有帮助。

#### 无法屏蔽 Google 搜索的广告

如果你开启了 EasyList，uBlock 就会屏蔽 Google 搜索结果中的广告。

如果你在 uBlock 控制面板的_"自定义规则 "_ 页面中添加了无效的修饰规则，它会破坏了整个修饰规则的功能，具体表现为 Google 搜索结果中的广告无法屏蔽。

#### 有考虑推出 Firefox 的稳定版吗？

是的。

#### uBlock 和 µTorrent 有关系吗？

没有。

#### uBlock 的规则列表多久更新一次？

这取决于过滤规则列表。目前来说，一份规则列表在四到六天后就认为是“过时了”。

#### 怎么才能显示 Google 的文字广告？

你可以*专门* 针对 Google 搜索页面建立一份白名单，我自己是这样子的：

    www.google.ca/search*

如果是你，只要将 `google.ca` 替换为你要的 Google 搜索域名。

在 uBlock 控制面板的_白名单_ 标签页下就是白名单，它可以用来在这些主机上完全禁用 uBlock。

#### 貌似网页只剩下文字了

可能是你在控制面板的_"我的规则 "_板块添加了错误的规则，你得找到并删除那条规则。比如说，像这样的规则：

    http:

肯定会引起上述问题。

#### 图标上显示的数量非常高，这不会减慢 uBlock 吗？

- 在纯文本编辑器中创建一个新文件
- 输入“1”
- 注意文本编辑器有没有卡
- 将“1”替换为“1,000,000”
- 文本编辑器卡了吗？

听起来很荒唐？但就是这样。声称图标上的数量很高会减慢 uBlock 是错误的。它就是一个已拦截网络请求的计数器，只是个数字。

#### 我很关心它是否稳定，我要等 1.0 版本出来再用吗？

其实 uBlock 挺稳定的。版本号主要是便于区分不同的发布版本，此外别无他用。

#### 有类似 ABP 的 YouTube 规则列表（或是类似 ABP 中的 Facebook 规则列表）吗？

这些规则列表没有标明符合“知识共享”许可协议，所以 uBlock 不会自带这些规则列表。不过你还是可以在“第三方规则列表”的“自定义”部分手动添加。你可以在该页面找到各种外部规则列表的 URL：[来自互联网各处的规则列表](https://github.com/fang5566/uBlock/wiki/%E6%9D%A5%E8%87%AA%E4%BA%92%E8%81%94%E7%BD%91%E5%90%84%E5%A4%84%E7%9A%84%E8%BF%87%E6%BB%A4%E8%A7%84%E5%88%99%E5%88%97%E8%A1%A8)。

#### 你开发 uBlock 有让人付过钱吗？

没有。

我喜欢写代码，想要的回报只是看到我的成果对别人有用，有时这种方式会[让人意想不到](https://www.youtube.com/watch?v=90NsjKvz9Ns)。

#### 为什么你在制作 Firefox 版之前先制作了 Chromium 版？

在尽可能少的语句中解释，并尽可能少地披露私人事项：

- 2013 年秋季
- 我是一名 Firefox/NoScript 用户
- 其他用户是 Chromium/ABP
- 担心 Chromium 用户不能防止 `iframe` 随意加载（相对于 Firefox/NoScript）
- 快速地查看了 Chrome 的 API [并自制了](https://news.ycombinator.com/item?id=6871331) 一个粗制的 `iframe` 拦截器
