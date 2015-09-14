为求方便，以下会将 "uBlock Origin" 简称为 "uBlock"。

#### 10 款广告屏蔽扩展的性能比较测试

<sup>原文链接：<https://www.raymond.cc/blog/10-ad-blocking-extensions-tested-for-best-performance/></sup>

作者有提到参与测试的扩展使用的是各自的默认设置，除了 Ghostery 还开启了"过滤广告"的选项。

使用扩展各自的默认设置对于 uBlock 来说既有优势也有劣势：

- 屏蔽的内容越多，减少网页加载时间的可能性也越大。
- 解析和应用的规则越多，增加 CPU 和内存占用的可能性也越大。

uBlock **坚决维护的是用户的利益**，所以它默认安装以后就开始屏蔽广告、跟踪和恶意软件等内容。<sup>[1]</sup>就在写作本文时，uBlock 默认安装以后就加载了超过 46,000 条网络规则和超过 34,000 条修饰规则。

同样是使用各自默认的设置，加载数量如此巨大的规则使得 uBlock 的屏蔽能力超过了其他任何扩展，因此网页载入速度也更快。

另一方面，这也使得 uBlock 在资源占用方面居于劣势，毕竟比较对象单纯屏蔽的是广告--参与测试的其他扩展默认设置就是如此。<sup>[2]</sup>比较一下，Ghostery 在测试中只加载了大约 1,000 条规则哦。

尽管如此，uBlock 在 CPU 和内存性能方面的表现仍然高居首位或位居前列。如果 uBlock 和其他扩展设置的屏蔽能力大体相当，那在运行效率方面 uBlock 就会得到更多的褒奖，因为如果默认设置下其他扩展和 uBlock 屏蔽得一样多，那它们的 CPU 和内存占用又会更大。

uBlock 从零开始写起就始终关注使用效率。无论有什么新特性加入，uBlock 都不会因此而对使用效率作出妥协--在资源使用上保持高效是 uBlock 的最主要特性，在这点上 uBlock 绝不会搞砸的。

***

[1] 什么是"坚决维护用户利益"？不妨看看[这里](https://github.com/chrisaljoudi/uBlock/issues/564#issuecomment-70843550)。

[2] Adblock Plus 和 Adguard 实际上默认会放行许多广告，这是由于它们默认开启了"可接受广告"功能。我认为这是一项反用户的功能，因此在 uBlock 这儿留不得它（参见[这个说明](https://github.com/gorhill/uBlock/blob/master/MANIFESTO.md)、[这里](https://github.com/chrisaljoudi/uBlock/issues/66)还有[这里](https://github.com/gorhill/uBlock/issues/541#issuecomment-126721395)）。