收集一些我被问过的问题，有一些是我回答过的答案，还有一些是我想提供的答案。

#### uBlock Origin 能屏蔽 Youtube 的广告吗？

因为 EasyList 目前有这样的规则，所以没错，我们能屏蔽 Youtube 的广告。

#### 有了 uBlock 以后还需要安装其他过滤工具吗?

这完全取决于你使用哪些过滤规则列表，以及是否使用 uBlock 的动态过滤功能。我有针对屏蔽效率进行过基准测试，它或许有助于你判断是否要安装其他过滤工具作为 uBlock 的补充，或卸载其他工具并继续设置 uBlock 以便屏蔽更多内容，具体请见：[uBlock 和其他工具在屏蔽广告、跟踪行为和恶意域名方面的比较](https://github.com/fang5566/uBlock/wiki/uBlock-%E5%92%8C%E5%85%B6%E4%BB%96%E5%B7%A5%E5%85%B7%E5%9C%A8%E5%B1%8F%E8%94%BD%E5%B9%BF%E5%91%8A%E3%80%81%E8%B7%9F%E8%B8%AA%E8%A1%8C%E4%B8%BA%E5%92%8C%E6%81%B6%E6%84%8F%E5%9F%9F%E5%90%8D%E6%96%B9%E9%9D%A2%E7%9A%84%E6%AF%94%E8%BE%83)。还有里面的[测试结果差异](https://github.com/fang5566/uBlock/wiki/uBlock-%E5%92%8C%E5%85%B6%E4%BB%96%E5%B7%A5%E5%85%B7%E5%9C%A8%E5%B1%8F%E8%94%BD%E5%B9%BF%E5%91%8A%E3%80%81%E8%B7%9F%E8%B8%AA%E8%A1%8C%E4%B8%BA%E5%92%8C%E6%81%B6%E6%84%8F%E5%9F%9F%E5%90%8D%E6%96%B9%E9%9D%A2%E7%9A%84%E6%AF%94%E8%BE%83#%E6%95%B0%E6%8D%AE%E5%B7%AE%E5%BC%82)也对你做决定很有帮助。

####  Firefox 的版本稳定吗？

是的。

#### uBlock 的规则列表多久更新一次？

目前来说，一份规则列表在四到五天后就认为是“过时”了。

#### 怎么才能在不禁用 uBlock 的情况下显示 Google 的搜索广告？

只要在搜索结果页面[关闭修饰规则的开关](https://github.com/fang5566/uBlock/wiki/%E5%BF%AB%E9%80%9F%E6%8C%87%E5%8D%97%EF%BC%9A%E5%BC%B9%E5%87%BA%E7%95%8C%E9%9D%A2#%E7%A6%81%E6%AD%A2%E4%BF%AE%E9%A5%B0%E8%A7%84%E5%88%99%E7%94%9F%E6%95%88)就可以了。这样 Google 搜索结果页面的修饰规则就全都被禁用了。

#### 貌似网页只剩下文字了

可能是你在控制面板的_"自定义规则 "_版块添加了错误的规则，你得找到并删除那条规则。比如说，像这样的规则：

    http:

肯定会引起上述问题。

#### 为什么 uBlock 会插入一个包含 "www.faceporn.net" 的 CSS 选择符？

关于在部分网页插入包含 `[href^="http://www.faceporn.net/free?"]` 的 CSS 选择符，参见：Github non-issue #161, [_"Style injection?"_](https://github.com/gorhill/uBlock/issues/161)。

篇幅太长不想看下去的话就记住：它是一条来自 _EasyList_ 的元素隐藏规则。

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
- 快速地查看了 Chrome 的 API [并自制了](https://news.ycombinator.com/item?id=6871331) 一个简陋的 `iframe` 拦截器
