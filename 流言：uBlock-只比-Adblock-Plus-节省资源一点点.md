不，它比 Adblock Plus  ("ABP") 节省资源多了。

只有马虎的测试结果才会得出 uBlock 只比 Adblock Plus 节省资源一点点的结论。

只要是严格的测试都可以证明 uBlock 的运行效率比 ABP 高出许多。

以下是我所说的马虎问题：

- 在执行垃圾回收**之前**就得出内存占用值
- 没有采取措施避免内存占用值受到 [Chromium bug 441500](https://code.google.com/p/chromium/issues/detail?id=441500) 的影响
- 得出内存占用值时有扩展的选项页面打开着
- 没有注意到[打开网页时引起的内存占用值增加](https://github.com/gorhill/uBlock/wiki/Contributed-memory-usage:-benchmarks-over-time)
- 在扩展运行不同的一段时间后再比较内存占用值
- 得出内存占用值是在扩展曾经执行过耗费资源的任务（比如更新过滤规则列表等等）的情况下
- 没有考虑两个扩展各自开启的过滤规则数量