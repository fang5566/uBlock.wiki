做的更多，要的更少是软件的品质追求，对于 μBlock 的用户来说，这表示：

- 载入网页时 CPU 波动情况更少，意味着网页载入速度明显更快。
- 更高的内存消耗与更高的 CPU 消耗相关：所有额外消耗的内存都是需要通过垃圾回收进行分配/写入/读取（至少一次）的内存。
- 随意开启[更多的过滤规则列表](https://github.com/fang5566/uBlock/wiki/gorhill-%E7%94%A8%E7%9A%84%E8%BF%87%E6%BB%A4%E8%A7%84%E5%88%99%E5%88%97%E8%A1%A8)：
    - 例如，[ABP 警惕使用太多的过滤规则列表](https://adblockplus.org/zh_CN/getting_started#subscription): _"需要注意的是请避免一次性添加太多的过滤规则列表"_
- 电池寿命更长：每次 CPU 占用一个时间单位，但很小，CPU 相对空闲，波动很少，意味着电池寿命得到延长。
- 随意在低端设备使用过滤工具
    - 例如：[Reddit：_"ABP 给我的 CPU 带来很大负担 "_](http://www.reddit.com/r/chromeos/comments/298jh1/just_a_tip_try_out_%C2%B5block_for_your_adblocking/)
- 随意添加更多有用的特性
- 随意安装更多扩展

内存和 CPU 都有限的资源， 如果一个程序员在面试时忽视对运行效率的优化，说"内存都很大"或"CPU 足够快"，那他肯定不会通过面试。

***

> "来吧，哥们儿，我们花钱买硬件就是为了用它们" [[原文](https://news.ycombinator.com/item?id=8803595)]

这是_浪费_ 而非_使用_。

***

还不够有说服力？试试用[这个在线工具](http://www.numion.com/StopWatch/index.html)来比较一下不同过滤工具在网页载入速度上的差别。

如果你有一个多核 CPU，当然就有大量空闲的 CPU 资源，那你可能感受不到明显的差别，但比起 μBlock，其他过滤工具绝对会使用更多空闲的 CPU资源（见下图）来执行相同的任务。

CPU 占用<br>
![CPU overhead](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/cpu-usage-overall-chart-20141226.png)
统计在基准测试中扩展本身累计的内存占用
基准测试中收集到的CPU占用率样本（每秒的百分比）总和

内存占用值<br>
![Memory overhead](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/mem-usage-overall-chart-20141224.png)
打开 11 个高流量网页时的总体内存占用(MB)（64 位 Chromium）