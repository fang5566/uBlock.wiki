相比大多数的过滤工具，uBlock 在内存使用上更高效，但在有些用户眼里却名不副实，或没有官方文档“标榜”那样令人印象深刻。

对此我写过相应的[文章](https://github.com/fang5566/uBlock/wiki/%E6%B5%81%E8%A8%80%EF%BC%9AuBlock-%E6%B6%88%E8%80%97%E8%B6%85%E8%BF%87-80MB-%E7%9A%84%E5%86%85%E5%AD%98)，但实际上影响因素不仅仅是垃圾收集，所以接下来我会在这里详细说明。

我在基准测试中所用到的方法主要是为了重现我认为最普遍的场景，即用户按照自身喜好完全设置好 uBlock 并打开浏览器，开启的过滤规则列表也不做任何修改，也就是打开后放任不管的场景。对于其他过滤工具我也是按这样的场景设定来进行测试。

但我发现有一些特定的操作会导致 uBlock 短期内存占用突增（我们称它为“内存波动”），虽然一旦操作完成 uBlock 就会释放这部分内存，但出于各种原因并非所有释放的内存都会被浏览器收集，其中一个因素可能是[内存碎片](http://en.wikipedia.org/wiki/Fragmentation_(computing)#External_fragmentation)。

引起内存波动的操作使得 uBlock 基准内存占用值始终有所增加，从浏览器的_任务管理器_ 就可见一斑。

所以基本上如果在你查看内存占用值之前就让 uBlock 发生内存波动，那你肯定不会测到和我相同的内存占用值，即使在内存波动之后你也进行了垃圾收集。

当然其他所有扩展也都会发生内存波动，不同之处在于是什么操作引起的。在 uBlock 里能引起最严重内存波动的操作是重新加载所有过滤规则。有以下几种操作会使得所有规则重新加载：

- 打开或重新启动 uBlock（这是最明显的）。
- 对过滤规则列表的选择发生了变化。
- 添加和删除自定义规则。
- 更新过滤规则列表（如果勾选了_自动更新_选项，那就会自动更新列表）。

此外，从 0.6 版本开始，uBlock 支持建立快照来改善它在下次浏览器打开时的载入时间，而建立快照同样也会引起内存波动，但一旦这个操作完成，后续 uBlock 启动时就会非常节省 CPU 和内存资源 -- 从原始文本文件下载和解析规则步骤就可以完全跳过，使得没有新快照时 uBlock 能在很短的时间内完全载入并准备就绪。

至于快照建立时间完全是由 uBlock 来决定，目前是在规则列表加载几分钟以后建立，主要是避免在建立快照之前用户可能会更改对过滤规则的选择。

请注意首页里的基准测试距离现在已经有段时间，期间 uBlock 有大量代码被添加或修改，而列表本身的规则条数也有所增加（我得检查一下）。所以下面我将通过测试找出 uBlock 0.6 何时更节省内存，比较对象为 ABP 1.8.3。

不包含有效的快照（快照是在测试过程中建立的）：<br>
![无快照](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/ublock-vs-abp-memory-201409-a.png)

包含有效的快照：<br>
![有快照](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/ublock-vs-abp-memory-201409-b.png)

基准测试细节：
- Google Chrome 37 的 64 位版本，Linux Mint 系统
- 插件设置为_"点击后运行"_
- 禁用第三方 cookie
- uBlock 使用默认过滤规则列表
- ABP 开启_EasyList_、_EasyPrivacy_ 和 _Malware Domains_。关闭_"允许非侵入式广告"_
- [参考基站测试](https://github.com/fang5566/uBlock/wiki/%E5%8F%82%E8%80%83%E5%9F%BA%E5%87%86%E6%B5%8B%E8%AF%95)完成至少 15 分钟以后再截图，同时关闭_扩展_页以外的所有页面。 

### 提醒事项

请记住上述测试的对象是扩展_自身_的内存占用，如果是打开网页以后的内存占用 Adblock Plus 会更大。The sum of all [contributed memory footprint by ABP to all opened web pages](https://github.com/gorhill/uBlock/wiki/%C2%B5Block-vs.-ABP:-efficiency-compared#added-memory-footprint-to-web-pages) relative to µBlock's contributed memory footprint can easily **dwarf** the difference shown above, due to the fact that ABP will inject 14,000+ CSS rules in every web page, and every `iframe` of every web page, and this is when using _EasyList_ only.