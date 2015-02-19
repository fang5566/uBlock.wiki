#### "µBlock 只是 HTTP Switchboard 的简化版。"

不，µBlock 开发伊始确实提取了 [HTTP Switchboard](https://github.com/gorhill/httpswitchboard#http-switchboard-for-chromium) ("HTTPSB") 的 pattern-filtering 引擎用在网络规则和修饰规则上，但这些引擎还需要不断改进才能迈向成熟，而所有这些改进是无法回馈给 HTTPSB 的。详情可以查看 ["The road ahead"](https://github.com/gorhill/httpswitchboard/issues/378) 这个 issue。

#### "高内存占用实际上不是 ABP 的错，ABP 得解析 _EasyList_ 所有 40,000 多行规则。"

µBlock 默认也启用 _EasyList_、_EasyPrivacy_、_Malware domains_、和 _Peter Lowes's Ad server_ 规则列表，但消耗的内存仅有 
 [Adblock Plus](https://adblockplus.org/) ("ABP") 的一半，也比 
[AdBlock](https://getadblock.com/) 要高效许多，至少我在基于 Chromium 的浏览器中测出来是这样的。

#### "µBlock 囊括了 ABP 的所有功能！"

µBlock 做的是自己，并不想成为像 Adblock Plus 或其他一样的存在。

我们不支持 `$document` 规则选项，参见 [issue #405](https://github.com/gorhill/uBlock/issues/405)。在我写作本文时，我看到 _EasyList_ 里有 10 条这样的规则。

**请仔细阅读：** 不支持 `$document` 规则选项和 µBlock 比 ABP 更高效的事实之间**没有**一点儿关系。两者有本质上的不同：`$document` 规则选项的目的是在特定站点完全禁用扩展，而我可不想把何时完全禁用扩展的权限交给第三方的规则列表。

#### "ABP 囊括了 μBlock 的所有功能！"
不，µBlock 目前提供的功能更多：

- [扩充了规则的语法](https://github.com/fang5566/uBlock/wiki/Filter-syntax-extensions).
- [本地镜像](https://github.com/fang5566/uBlock/wiki/Experimental-features#privacy-exposure-reduction-local-mirroring)，目前是实验性功能，今后肯定会正式提供。
- [动态过滤](https://github.com/gorhill/uBlock/wiki/Dynamic-filtering), the ability to point-and-click to filter on/off `script` and `iframe` tags, on a 1st- or 3rd-party basis. I consider this to be a [key feature](https://github.com/gorhill/uBlock/wiki/Dynamic-filtering---examples) of µBlock.
- 更为新式的元素选择工具。
- 让你默认可以选择更常见的规则列表，无需先手动导入。
- 支持 hosts 文件（主机名会被翻译为像是 `||www.example.com^` 这样的规则）。
- 允许将单个网页或整个域名添加为白名单。
- 允许不加载修饰规则（节省较多内存）。
- 可在日志中显示哪些网络请求被允许或屏蔽，以及与网络请求匹配的规则。

#### "µBlock 比 Ghostery 或 Disconnec 更节省内存。"

No it doesn't. Last time I checked, µBlock has a larger memory footprint than both 
[Ghostery](https://www.ghostery.com) and [Disconnect](/disconnectme/disconnect). That's for their own memory footprint. I didn't look into their contributions to the memory footprint added to each web page.

Regarding CPU footprint, I don't know, I didn't measure yet (maybe I will), but my hunch at this point is that the CPU overhead is higher than that of µBlock. I did run [CPU benchmark a very long time ago](https://github.com/gorhill/httpswitchboard/wiki/Doesn't-HTTPSB-add-a-significant-overhead-to-network-traffic%3F), and this was the case -- but after such a long time, I have to assume things have changed and I would need to benchmark again -- a time-consuming task.

Keep in mind that µBlock, like ABP, Adguard, and some others allows users to enter their own filters, something not possible with Ghostery or Disconnect.

There are also other differences, or similarities: µBlock, _Disconnect_
and ABP are licensed under [GPL](http://en.wikipedia.org/wiki/GNU_General_Public_License). Also, there is [this](https://github.com/gorhill/uBlock/wiki/%C2%B5Block-and-others:-Blocking-ads,-trackers,-malwares).