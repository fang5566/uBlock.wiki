本篇文章从多角度图文对比两者的运行效率。就像图中唯一的扩展所示，每个扩展都是单独安装测试。基准测试运行于 64 位 Linux Mint 系统的 Chromium 浏览器。

- [自身内存占用值](#自身内存占用值)
- [处理网络请求所增加的 CPU 开销](#处理网络请求所增加的-cpu-开销)
- [打开网页时增加的内存占用值](#打开网页时增加的内存占用值)
- [打开网页时增加的 CPU 开销](#打开网页时增加的-cpu-开销)

顺便说一下，我I need to dispel a silly myth given how often it surfaces: [Adblock Edge uses Adblock Plus filtering engine](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/abp-abe.png), so it is **not** more efficient than ABP.

### 自身内存占用值

下面的截图显示的是通过一个相当[严苛的基准测试](https://github.com/gorhill/uBlock/wiki/Reference-benchmark)之后 ABP 和 μBlock 的内存占用值。一旦完成测试，我会多次点击废纸篓图标（位于开发控制台）来强制浏览器对内存进行垃圾回收 -- 这步非常重要，因为不这么做的话得出的内存占用值就不太可信。

##### Adblock Plus
![ABP](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/abp-own-mem.png)

##### µBlock
![uBlock](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/ublock-own-mem.png)

两个扩展都开启了 _EasyList_、_EasyPrivacy_、_Peter Lowe's Ad Server_ 列表和恶意软件防护规则(there are more filters in µBlock for this last one)。

### 处理网络请求所增加的 CPU 开销

<sup>Last updated on: 30 January 2015.</sup>

ABP 和 µBlock 都需要根据各自的过滤规则库来对每个网络请求进行判断，以便最终告诉浏览器这些请求取消与否。由于浏览器在等待回应，所以这段时间至关重要，它决定了请求是否会第一时间得到允许。

下面列出了两个扩展使用各自的 `chrome.webRequest.onBeforeRequest` 处理一条网络请求时所花费的平均时间（基于同一个[基准测试](https://github.com/gorhill/uBlock/wiki/Reference-benchmark)）。

##### Adblock Plus 1.8.10

    ABP> onBeforeRequest: 0.425 毫秒 (9141 个样本)
    ABP> onBeforeRequest: 0.423 毫秒 (9230 个样本)
    ABP> onBeforeRequest: 0.423 毫秒 (9233 个样本)
    ABP> onBeforeRequest: 0.423 毫秒 (9310 个样本)
    ABP> onBeforeRequest: 0.423 毫秒 (9390 个样本)
    ABP> onBeforeRequest: 0.423 毫秒 (9477 个样本)
    ABP> onBeforeRequest: 0.423 毫秒 (9524 个样本)
    ABP> onBeforeRequest: 0.422 毫秒 (9687 个样本)
    ABP> onBeforeRequest: 0.421 毫秒 (9704 个样本)
    ABP> onBeforeRequest: 0.421 毫秒 (9861 个样本)

##### µBlock 0.8.7.0

    µBlock> onBeforeRequest: 0.131 毫秒 (8664 个样本)
    µBlock> onBeforeRequest: 0.131 毫秒 (8763 个样本)
    µBlock> onBeforeRequest: 0.131 毫秒 (8839 个样本)
    µBlock> onBeforeRequest: 0.130 毫秒 (8914 个样本)
    µBlock> onBeforeRequest: 0.131 毫秒 (8988 个样本)
    µBlock> onBeforeRequest: 0.131 毫秒 (9033 个样本)
    µBlock> onBeforeRequest: 0.130 毫秒 (9192 个样本)
    µBlock> onBeforeRequest: 0.130 毫秒 (9206 个样本)
    µBlock> onBeforeRequest: 0.129 毫秒 (9324 个样本)
    µBlock> onBeforeRequest: 0.129 毫秒 (9329 个样本)

##### Methodology

Note that the results above are the tail end of running the [reference benchmark](https://github.com/gorhill/uBlock/wiki/Reference-benchmark), except `wait` set to 15, and `repeat` set to 1.  ABP 和 µBlock 都开启了 _EasyList_、_EasyPrivacy_、_"Peter Lowe’s Ad server list"_ 和 _"Malware domains"_ 规则列表。此外 ABP 关闭了_"可接受的广告"_功能，µBlock 使用的是默认设置。

处理器对测试结果的影响很大，我用的是 3.4 GHz 主频的四核 i5-3xxxK CPU 执行基准测试。

### 打开网页时增加的内存占用值

扩展本身会占用内存，但在打开网页后还会产生额外的内存占用。下面显示的是打开一个非常简单的网页 [Hacker News](https://news.ycombinator.com/) 时增加的内存占用值。第一幅图显示的是不安装任何扩展时所占用的内存，所以可以将它视作该网页所占用内存的参考值。其余两幅图是两个扩展各自额外增加的内存占用。网页载入后浏览器保持空闲状态以便垃圾回收功能自动运行。

**不安装扩展：**<br>
![No extension](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/hn-alone.png)

**Adblock Plus：**<br>
![ABP](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/hn-abp.png)

**µBlock：**<br>
![uBlock](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/hn-ublock.png)

别忘了这还是打开一个没有任何框架嵌入的简单网页时增加的内存占用值，嵌入了多少个框架就会增加多少倍内存占用，所以有框架嵌入的页面会额外增加大量内存占用，比如这个 [Acid3 的测试页](http://acid3.acidtests.org/)，它在一个非常简单的网页中嵌入了几个 `iframe`：

![uBlock](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/acid3test-mem.png)<br>
<sup>增加的内存占用值：左边是不安装扩展，中间是 Adblock Plus，右边是 µBlock。</sup>

A good stress test which further demonstrate this is the [infamous vim test](https://github.com/gorhill/httpswitchboard/wiki/Adblock-Plus-memory-consumption).

##### µBlock 和 Adblock 在参考基准测试中的内存占用值对比

![µBlock vs. Adblock: memory usage differential during reference benchmark](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/media/ublock-vs-abp-cpu-2.png)

上图大致是用来形容 Adblock Plus 比 μBlock 多占用了多少内存，它显示出 ABP 比起 μBlock 所占用的**额外内存** -- 所以基本上 μBlock 就是上图的横轴。如果 ABP 和 μBlock 内存占用完全相同，则不显示任何图形。The [reference benchmark](/gorhill/uBlock/wiki/Reference-benchmark) was used, which consists of visiting 60 front pages of high traffic web sites.

纵轴以 MB 为单位显示内存占用值，横轴是以秒为单位显示时间，而数据是在播放[这个视频](https://www.youtube.com/watch?v=DKM78oV_ftg)时提取出的（请将该视频视作原始数据 -- [这是它对应的 spreadsheet 文件](https://github.com/gorhill/uBlock/blob/master/doc/benchmarks/ublock-vs-abp-timeline.ods)，有疑问时还可以查看这个文件）。

蓝色区域表示 ABP 本身比起 μBlock 多占用的内存，而橙色区域表示 ABP 导致网页打开时多占用多少内存。ABP 会导致网页系统性地消耗更多内存，在打开某些网站时常常会多达 100MB。This kind of added short term memory overhead is not cheap, as it also means the CPU is working harder.

### 打开网页时增加的 CPU 开销

这是一个通过在后台载入 [si.com](http://www.si.com)十次来统计 CPU 占用情况的基准测试 (so you can shift one decimal to the left for per page figures).下一个页面都在上一个页面载入完毕后再开始载入。

**上面一张图** Adblock Plus 1.8.3  **下面一张图** µBlock 0.5.1.0

![CPU benchmark](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/bgpage-cpu-si.comx10.png)

I did measure CPU usage for content scripts (above benchmarks are for background pages), but given the web page used for the benchmark is quite a bloated one, the useful figures were drowned in a sea of noise. But the fact that ABP inserts 14,000+ CSS rules caused the CPU to used be much more than µBlock (2-3 to 1 ratio) when comparing content script CPU usage (again, above is background page CPU usage).

Also, the amount of work µBlock does in its content scripts is proportional to the complexity of a web page. So given µBlock did much better CPU-wise than ABP in its content script for such a bloated web site means it was a worst-case scenario for µBlock, and yet it did its job of hiding elements between 2 and 3 times faster.

### 相关的 wiki 页面

- [Counterarguments: Who care about efficiency, I have 8 GB](https://github.com/gorhill/uBlock/wiki/Counterarguments#who-care-about-efficiency-i-have-8-gb)
- [Net request filtering efficiency: HTTP Switchboard vs. Adblock Plus](https://github.com/gorhill/httpswitchboard/wiki/Net-request-filtering-efficiency:-HTTP-Switchboard-vs.-Adblock-Plus)
- [Adblock Plus memory consumption](https://github.com/gorhill/httpswitchboard/wiki/Adblock-Plus-memory-consumption)