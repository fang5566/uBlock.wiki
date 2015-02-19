Collection of questions which have been asked, along with the answer I provided, or I would have provided.

#### 能用来屏蔽 Youtube 的广告吗？

如果 EasyList 有这样的规则，我们就能屏蔽 Youtube 的广告。

#### 无法屏蔽 Google 搜索的广告

如果你开启了 EasyList，µBlock 就会屏蔽 Google 搜索结果中的广告。

如果你在 μBlock 控制面板_"我的规则"_ 板块中添加了无效的修饰规则，它会破坏了整个修饰规则的功能，具体表现为 Google 搜索结果中的广告无法屏蔽。

#### 有考虑推出 Firefox 的稳定版吗？

有。

#### µBlock 和 µTorrent 有关系吗？

没关系。

#### 规则列表多久更新一次？

目前来说，一份规则列表四天后就认为是“过期”了。

#### 怎么才能显示 google 的文字广告？

你可以*专门* 针对 Google 搜索页面建立一份白名单，我自己是这样子的：

    www.google.ca/search*

如果是你，只要将 `google.ca` 替换为你要的 Google 搜索域名了。

在 μBlock 控制面板的_白名单_标签页下就是白名单了，它可以用来完全禁用 μBlock。

#### 貌似网页只剩下文字了

可能是你在控制面板的_"我的规则"_板块添加了错误的规则，你得找到并删除那条规则。比如说，像这样的规则：

    http:
    /

肯定会产生上述问题。

#### 我担心它不稳定，我要等 1.0 版本出来再用吗？

其实 µBlock 挺稳定的。版本号主要是便于区分不同的版本，此外就没什么用处了。

#### YouTube 规则的选项类似 ABP（或是 Facebook 规则的选项类似 ABP）

These filter lists do not come with a Creative Common license, thus µBlock is not shipping with these lists. But you can add them manually as custom filter lists. You can find URLs to various external lists on this pahe: [Filter lists from around the web](https://github.com/gorhill/uBlock/wiki/Filter-lists-from-around-the-web).
