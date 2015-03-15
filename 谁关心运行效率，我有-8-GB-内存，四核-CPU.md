做的更多，要的更少是软件的品质追求，对于 μBlock 的用户来说，这表示：

- 载入网页时 CPU 波动情况更少，意味着网页载入速度明显更快。
- 更高的内存消耗与更高的 CPU 循环消耗相关：所有额外消耗的内存都是需要通过垃圾回收进行分配/写入/读取（至少一次）的内存。
- 随意开启[更多的过滤规则列表](https://github.com/fang5566/uBlock/wiki/gorhill-%E7%94%A8%E7%9A%84%E8%BF%87%E6%BB%A4%E8%A7%84%E5%88%99%E5%88%97%E8%A1%A8)：
    - 例如，[ABP 会警惕使用太多的过滤规则列表](https://adblockplus.org/zh_CN/getting_started#subscription): _"需要注意的是请避免一次性添加太多的过滤规则列表"_
- 电池寿命更长：每次 CPU 占用一个时间单位，但很小，CPU 相对空闲，波动很少，意味着电池寿命得到延长。
- 随意在低端设备使用过滤工具
    - 例如：[Reddit：_"ABP 给我的 CPU 带来很大负担 "_](http://www.reddit.com/r/chromeos/comments/298jh1/just_a_tip_try_out_%C2%B5block_for_your_adblocking/)
- 随意添加更多有用的特性
- 随意安装更多扩展

Memory and CPU cycles are finite resources. A sure way for a developer to **not** be hired when being interviewed is to dismiss efficiency work because "memory is plentiful" or "CPU nowadays are fast enough".

***

> "Come on people, we are buying our hardware precisely for this - to be used" [[source](https://news.ycombinator.com/item?id=8803595)]

_Wasting_ is not _using_.

***

Not convinced yet? Try [this online tool](http://www.numion.com/StopWatch/index.html) to compare how fast web pages load when using one blocker compared to another.

If you have a multi-core CPU, and hence plenty of spare CPU cycles, granted, there may not be such a noticeable difference in page load, but other popular blockers will definitely make use of plenty of whatever spare CPU cycles available (see below) to perform the same job as µBlock.

CPU overhead<br>
![CPU overhead](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/cpu-usage-overall-chart-20141226.png)

Memory footprint<br>
![Memory overhead](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/mem-usage-overall-chart-20141224.png)