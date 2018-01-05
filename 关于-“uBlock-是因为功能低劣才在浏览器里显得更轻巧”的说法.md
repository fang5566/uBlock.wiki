之所以我写这篇文章，完全是由于下面这种本着_制造假消息_（没有可支持的客观证据，只是说_“相信我吧”_ ）的精神所提出的说法：
 
 > [相比ABP]，ublock 是因为功能低劣才在浏览器里显得更轻巧[[原文](http://forums.mozillazine.org/viewtopic.php?p=14743232#p14743232)]
 
喜欢 ABP 胜过 uBO 没什么不对，但一些人因为喜欢 ABP 就忙着拿 uBO 以讹传讹就有一些不妥了。
 
下面是我对这些说法的回答，以供参考。
 
 uBlock Origin 更轻巧来自于我在它过滤引擎内部设计方面所做的诸多选择。这些选择我粗粗地列举如下：
 - 精简的内存中过滤规则表达
 - 尽可能使用普通字符串而非正则表达式进行比对
     - 绝大多数网络规则可以精简为普通字符串上的比对，这正是 uBO 内部处理这些规则的方式。相反，ABP 会将_所有_ 网络规则转换为正则表达式。
     - 例如 `&ad_zones=` 这条规则（来自于 EasyList）
         - ABP 的代码在概念上是：`/&ad_zones=/.test(url)` -- 整条 URL 都必须被扫描一遍
         - uBO'的代码在概念上是：`url.startsWith('&ad_zones=', i)` -- 无需将整条 URL 扫描一遍
 - 避免不加区分地将 18,000 多条（仅开启 EasyList）通用 CSS 规则插入到所有页面或帧框架里<br><sup>这表示不会产生过度的[内存占用问题](https://bugzilla.mozilla.org/show_bug.cgi?id=1320872)</sup>
 
相比 ABP，这些设计上的选择真的让 uBO 变得 _“功能低劣”_ 吗？看看下面表格里的功能比较再来回答吧（就在写作本文的时候）：
 
 特性 |  ABP  |  uBO
 -------- | :---: | :---:
 **网络过滤**
 [多级过滤引擎](https://github.com/fang5566/uBlock/wiki/uBlock-的网络过滤引擎概览)<br><sup>允许用户轻松按不同的站点覆盖第三方列表中的过滤规则</sup> |     | 是
 `@@...$document` | 是 | [否](https://github.com/fang5566/uBlock/wiki/静态过滤规则语法#不支持的语法)
 可读取 hosts 文件 |     | 是
 `inline-script`<br><sup>可阻止执行内联的 Javascript</sup> | [否](https://issues.adblockplus.org/ticket/748) | [是](https://github.com/fang5566/uBlock/wiki/静态过滤规则语法#内联脚本)
 `important`<br><sup>可覆盖白名单规则</sup> |     | [是](https://github.com/fang5566/uBlock/wiki/静态过滤规则语法#important)
 `popunder` | [否](https://issues.adblockplus.org/ticket/2095) | 是
 `redirect`<br><sup>可重定向到本地资源，是保护隐私、对付反过滤工具的关键</sup> |     | 是
 `csp=`<br><sup>参见[原理说明](https://github.com/gorhill/uBlock/issues/1930#issuecomment-301055346)</sup> |     | 是
 `badfilter`<br><sup>可禁用一条已有的过滤规则to disable an existing filter</sup> |     | 是
 [严格屏蔽](https://github.com/fang5566/uBlock/wiki/严格屏蔽) |     | 是
 基于特定规则的过滤<br><sup>通过相应的可一指一点的界面提供类似于防火墙或基于 URL 的规则</sup> |     | 是
 后台请求<br><sup>uBO 的记录台可报告后台请求，可选择是否过滤</sup> |     | [是](https://github.com/fang5566/uBlock/wiki/后台网络请求)
 **修饰过滤**
 基于实体的过滤规则 |     | [是](https://github.com/fang5566/uBlock/wiki/静态过滤规则语法#基于实体的修饰规则)
 `-abp-properties` | 是 | [否](https://github.com/gorhill/uBlock/issues/139)
 `:has` | ~~[尚未支持](https://issues.adblockplus.org/ticket/2360)~~ 是 (`:-abp-has`) | 是
 `:has-text` | [是](https://issues.adblockplus.org/ticket/5249) (`-abp-contains`) | 是
 `:if` `:if-not`<br>`:matches-css` `:matches-css-before` `:matches-css-after`<br>`:xpath` |     | 是
 `:style` | [否](https://issues.adblockplus.org/ticket/756) | 是
 `script:contains` |     | 是
 `script:inject`<br><sup>对付反过滤工具的关键</sup> |     | 是
 **HTML 过滤**
 可即时修改响应数据<br><sup>WebExtensions uBO 1.15+</sup> |     | [是](https://github.com/fang5566/uBlock/wiki/静态过滤规则语法#html-规则)
 **隐私**
 高级用户默认设置<br><sup>uBO 没有通过其变现，没有对高级用户[妥协](https://adblockplus.org/forum/viewtopic.php?f=17&t=50215)的压力</sup> |     | 是
 禁止预读取 |     | [是](https://github.com/fang5566/uBlock/wiki/控制面板的“设置”版块#禁止预读取)
 禁止超链接审计 |     | [是](https://github.com/fang5566/uBlock/wiki/控制面板的“设置”版块#禁止-hyperlink-auditing（超链接审核）)
 禁止通过 WebRTC 泄露本地 IP 地址 |     | [是](https://github.com/fang5566/uBlock/wiki/控制面板的“设置”版块#避免-webrtc-泄露本地-ip-地址)
 屏蔽 CSP 报告 |     | [是](https://github.com/fang5566/uBlock/wiki/控制面板的“设置”版块#屏蔽-csp-报告)
 **其他特性**
 预编译规则列表以便更快加载过滤规则 |     | [是](https://github.com/fang5566/uBlock/wiki/启动性能和过滤规则列表加载性能)
 “可接受的广告” | 是 | [否](https://github.com/fang5566/uBlock/blob/master/MANIFESTO.md)
 完全禁用 | 是 |
 过滤规则生效计数 | 是，[默认禁用](https://issues.adblockplus.org/ticket/5298) | [否](https://github.com/gorhill/uBlock/issues/1353)
 允许全局忽略通用修饰规则<br><sup>适用于低性能移动设备的体验</sup> |     | 是
 云存储 |  仅支持 Firefox   | 是
 可一指一点实现类似于防火墙的过滤<br><sup>允许使用[休闲](https://github.com/fang5566/uBlock/wiki/屏蔽模式：中等模式)或[严格](https://github.com/fang5566/uBlock/wiki/屏蔽模式：困难模式)的默认拒绝方式</up> |     | 是
 记录台 | 每个页面一个 | [统一的](https://github.com/fang5566/uBlock/wiki/记录台)
 可一指一点实现每个站点禁止弹出窗口 |     | [是](https://github.com/fang5566/uBlock/wiki/基于站点的开关#禁止弹出窗口)
 可一指一点实现每个站点禁止修饰规则生效 |     | [是](https://github.com/fang5566/uBlock/wiki/基于站点的开关#禁止修饰规则生效)
 可一指一点实现每个站点禁用大型媒体元素 |     | [是](https://github.com/fang5566/uBlock/wiki/基于站点的开关#禁止大型媒体元素)
 可一指一点实现每个站点禁用远程字体 |     | [是](https://github.com/fang5566/uBlock/wiki/基于站点的开关#禁止远程字体)
 整合元素选择工具 | 仅支持基于 Chromium 的浏览器 | [是](https://github.com/fang5566/uBlock/wiki/元素选择器)
 元素去除器 | | [是](https://github.com/fang5566/uBlock/wiki/元素去除器)
 轻松备份和恢复所有设置 | 仅支持 Firefox | 是