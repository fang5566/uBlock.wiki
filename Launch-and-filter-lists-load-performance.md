解析原始过滤规则列表是一项很占用 CPU 和内存资源的任务。兼容 Adblock Plus 的过滤规则语法较为复杂，因此解析时要耗费大量 CPU 资源 。uBlock 还支持解析 hosts 文件，这无疑又提高了解析复杂度。虽然 uBlock 解析速度令人满意，但不代表它就不必继续提高这方面的性能。

所以 0.8.9.0 版本就着重提高解析性能。方法很简单，创建并缓存一份经过编译的过滤规则列表，这样下次加载到内存的时候就不必重新执行解析操作：

![图 1](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/setup-performance-internals.png)

经过编译的过滤规则列表内容基本确定不变，所以解析起来并不复杂，从而提高了启动性能（启动时间越小越好）：

![图 2](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/setup-performance-0.8.9.0.png)

就算规则列表需要重新加载，其性能也有所提升：

![图 3](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/filters-load-performance-0.8.9.0.png)

编译后的过滤规则列表是由一系列_原子_ 规则组成，也就是功能不能再继续分解的规则。兼容 ABP 的过滤规则语法允许使用多重合并的规则， 一条规则可以代替多条规则。比如 _EasyList_ 里面的一条原始规则：

    /advertisers.$image,script,subdocument

在 uBlock 看来，这实际上是三条不同的规则：

    /advertisers.$image
    /advertisers.$script
    /advertisers.$subdocument

它还很容易变得更复杂（以添加域名选项为例）：

    /advertisers.$image,script,subdocument,domain=example.com|whatever.org

它会在内部被翻译为：

    /advertisers.$image,domain=example.com
    /advertisers.$script,domain=example.com
    /advertisers.$subdocument,domain=example.com
    /advertisers.$image,domain=whatever.org
    /advertisers.$script,domain=whatever.org
    /advertisers.$subdocument,domain=whatever.org

这些都是原子规则，无法再分解为更细的规则。

编译过滤规则列表不只是将其_原子化_，还包括尽可能多地预先计算，使其更接近于内存中的过滤规则形式，这样可以减少编译列表翻译为内存数据所耗费的工作量。

大概情况就是这样。

There are nice virtuous side effects with using compiled filter lists. One of them is the very accurate counting of distinct filters, and the ability to _completely_ detect duplicates. Prior to 0.8.9.0, µBlock tried best to detect duplicate, but it wasn't perfect, as it was using the raw representation of a filter to decide whether the filter was already processed.

So this meant that the following duplicated filters would not have been seen as duplicates by µBlock, even though they essentially accomplish the same thing:

    /advertisers.$image,script
    /advertisers.$script,image

In 0.8.9.0, since all filters are normalized into atomic filter representation, µBlock is now able to detect 100% of filters which are functional duplicates.

And since µBlock's now report the number of atomic filters, expect the count to go up somewhat compared to previous versions. For instance, currently using default filter lists, 0.8.9.0 reports over 58,000 network filters, while previous versions reported around 55,000 network filters.