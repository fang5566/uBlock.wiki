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
 
相比 ABP，这些设计上的选择真的让 uBO 变得_“功能低劣”_ 吗？看看下面表格里的功能比较再来回答吧（就在写作本文的时候）：
 
 特性 |  ABP  |  uBO
 -------- | :---: | :---:
 **网络过滤**
 [多级过滤引擎](https://github.com/fang5566/uBlock/wiki/uBlock-的网络过滤引擎概览)<br><sup>允许用户轻松按不同的站点覆盖第三方列表中的过滤规则</sup> |     | 是
 `@@...$document` | 是 | [no](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#not-supported)
 可读取 hosts 文件 |     | 是
 `inline-script`<br><sup>可阻止执行内联的 Javascript</sup> | [否](https://issues.adblockplus.org/ticket/748) | 是
 `important`<br><sup>可覆盖白名单规则</sup> |     | 是
 `popunder` | [否](https://issues.adblockplus.org/ticket/2095) | 是
 `redirect`<br><sup>可重定向到本地资源，是保护隐私、对付反过滤工具的关键</sup> |     | 是
 [严格屏蔽](https://github.com/fang5566/uBlock/wiki/严格屏蔽) |     | 是
 基于特定规则的过滤<br><sup>通过相应的可一指一点的界面提供类似于防火墙或基于 URL 的规则</sup> |     | 是
 后台请求<br><sup>uBO 的记录台可报告后台请求，可选择是否过滤</sup> |     | 是
 **修饰过滤**
 基于实体的过滤规则 |     | 是
 `-abp-properties` | 是 | [否](https://github.com/gorhill/uBlock/issues/139)
 `:has` | [尚不支持](https://issues.adblockplus.org/ticket/2360) | 是
 `:has-text`<br>`:if` `:if-not`<br>`:matches-css` `:matches-css-before` `:matches-css-after`<br>`:xpath` |     | 是
 `:style` | [否](https://issues.adblockplus.org/ticket/756) | 是
 `script:contains` |     |仅支持 Firefox
 `script:inject`<br><sup>对付反过滤工具的关键</sup> |     | 是
 **隐私**
 pro-user default settings<br><sup>uBO is not monetized, it's under no pressure to [compromise](https://adblockplus.org/forum/viewtopic.php?f=17&t=50215) on pro-user interests</sup> |     | yes
 disable pre-fetching |     | yes
 disable hyperlink auditing |     | yes
 disable local IP addresses leakage through WebRTC |     | yes
 **other features**
 pre-compilation of filter lists for fast loading of filters |     | yes
 "acceptable ads" | yes | [no](https://github.com/gorhill/uBlock/blob/master/MANIFESTO.md)
 disable everywhere | yes |
 count filter hits | yes | [no](https://github.com/gorhill/uBlock/issues/1353)
 ability to globally ignore generic cosmetic filters<br><sup>useful for low-performance mobile devices</sup> |     | yes
 cloud storage |     | yes
 point-and-click firewall-like filtering<br><sup>allows for [relax](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-medium-mode) or [strict](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-hard-mode) default-deny approach</up> |     | yes
 logger | per-page | unified
 point-and-click per-site no-popups |     | yes
 point-and-click per site no-cosmetic-filtering |     | yes
 point-and-click per site no-large-media-elements |     | yes
 point-and-click per site no-remote-fonts |     | yes
integrated element picker | Chromium-based browsers only | yes
 easy backup/restore of all settings | Firefox only | yes