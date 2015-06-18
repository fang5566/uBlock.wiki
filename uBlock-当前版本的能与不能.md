#### "uBlock 只是 HTTP Switchboard 的简化版。"

不，uBlock 开发伊始确实提取了 [HTTP Switchboard](https://github.com/gorhill/httpswitchboard#http-switchboard-for-chromium) ("HTTPSB") 的 模板过滤（pattern-filtering）引擎用在网络规则和修饰规则上，但这些引擎还需要不断改进力求完善，而大多数的改进是无法回馈给 HTTPSB 的。详情参见 [issue #378 "The road ahead"](https://github.com/gorhill/httpswitchboard/issues/378)。

#### "高内存占用实际上不是 ABP 的错，ABP 得解析 _EasyList_ 所有 40,000 多行规则。"

uBlock 默认也开启了 _EasyList_、_EasyPrivacy_、_Malware domains_、和 _Peter Lowes's Ad server_ 规则列表，但消耗的内存仅有 
 [Adblock Plus](https://adblockplus.org/) ("ABP") 的一半，而 ABP 本就比 
[AdBlock](https://getadblock.com/) 要高效许多，至少我在基于 Chromium 的浏览器里测出来是这样的。

#### "uBlock 拥有 ABP 的所有特性！"

uBlock 只是它自己，并不想成为 Adblock Plus 们。

uBlock 不支持 `$document` 规则选项，参见 [issue #405](https://github.com/chrisaljoudi/uBlock/issues/405)。在我写作本文时，我看到 _EasyList_ 里有 10 条这样的规则。

**请仔细阅读：** 不支持 `$document` 规则选项和 uBlock 比 ABP 更高效的事实之间**没有**一点儿关系。两者有本质上的不同：`$document` 规则选项的目的是在特定站点完全禁用扩展，而我可不想把何时完全禁用自己的权限交给第三方的规则列表。

#### "ABP 拥有 uBlock 的所有特性！"

不，uBlock 目前提供的功能更多：

- [扩充了规则的语法](https://github.com/fang5566/uBlock/wiki/%E6%89%A9%E5%85%85%E7%9A%84%E8%BF%87%E6%BB%A4%E8%A7%84%E5%88%99%E8%AF%AD%E6%B3%95)。
- ~~[本地镜像](https://github.com/fang5566/uBlock/wiki/%E5%AE%9E%E9%AA%8C%E9%98%B6%E6%AE%B5%E7%89%B9%E6%80%A7#%E5%87%8F%E5%B0%91%E9%9A%90%E7%A7%81%E6%9A%B4%E9%9C%B2%E6%9C%AC%E5%9C%B0%E9%95%9C%E5%83%8F)，目前是实验阶段特性，今后会正式提供。~~（现阶段很可能会剥离为一个独立的扩展，因为有太多问题需要研究看看能否解决）。
- [动态过滤](https://github.com/fang5566/uBlock/wiki/%E5%8A%A8%E6%80%81%E8%BF%87%E6%BB%A4)，允许鼠标一指一点屏蔽/允许第一方或第三方的 `script` 和 `iframe` 标签。我认为这是 uBlock 的一项[关键特性](https://github.com/fang5566/uBlock/wiki/动态过滤示例)。
- 更为新式的元素选择工具。
- 允许你默认选择更常见的规则列表，无需事先导入。
- 支持 hosts 文件（主机名会被翻译为像是 `||www.example.com^` 这样的规则）。
- 允许将单个网页或整个网站添加为白名单。
- 允许不加载修饰规则（节省大量内存）。
- 可在记录台显示被允许或屏蔽的网络请求，以及与之匹配的过滤规则。

#### "uBlock 比 Ghostery 或 Disconnect 更节省内存。"

不会，上次我测的时候，uBlock 比
[Ghostery](https://www.ghostery.com) 和 [Disconnect](/disconnectme/disconnect) 都要占内存。不过这只是针对扩展本身占用的内存来说，我没测过它们在打开网页后的内存占用。

至于 CPU 占用，我不太清楚，因为我还没测过（也许今后会测），但我的直觉是 CPU 占用要比 uBlock 高。我[很早以前进行过 CPU 基准测试 ](https://github.com/gorhill/httpswitchboard/wiki/Doesn't-HTTPSB-add-a-significant-overhead-to-network-traffic%3F)，结论正如我所说的那样，但时间过了这么久，情况应该有所变化，我需要重测一遍， 但它真的很费时。

别忘了 uBlock、ABP、Adguard 和其他一些扩展允许用户自定义过滤规则，而 Ghostery 或 Disconnect 却做不到。

此外它们还有一些异同，比如：uBlock、_Disconnect_
和 ABP 都通过了 [GPL](http://en.wikipedia.org/wiki/GNU_General_Public_License) 许可，还有[这点](https://github.com/fang5566/uBlock/wiki/uBlock-%E5%92%8C%E5%85%B6%E4%BB%96%E5%B7%A5%E5%85%B7%E5%9C%A8%E5%B1%8F%E8%94%BD%E5%B9%BF%E5%91%8A%E3%80%81%E8%B7%9F%E8%B8%AA%E8%A1%8C%E4%B8%BA%E5%92%8C%E6%81%B6%E6%84%8F%E5%9F%9F%E5%90%8D%E6%96%B9%E9%9D%A2%E7%9A%84%E6%AF%94%E8%BE%83)。