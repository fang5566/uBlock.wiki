**注意：**以下是使用 Firefox 41 和 Chromium 45 测试得到的最新结果。这篇文章内容和之前的那篇基本一致（测试浏览器：Firefox 35/Chromium 39，[原文章](https://github.com/fang5566/uBlock/wiki/Firefox-在基准测试中的内存占用值（2015-03-07）)），除了测试结果数据取自最新的浏览器版本。

***

[![Vim test](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/vim-test-abp-vs-ublock.png)](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/vim-test-abp-vs-ublock.png)<br><sup>“声名远扬”的 VIM test： ABP 370 MB vs. uBlock 373 MB，使用的是 64 位 Firefox 41。在基于 Chromium 的浏览器里，由于 ABP 仍会在每个页面和一个页面的每个内嵌框架里插入巨大的样式表，因此仍然会遇到内存占用大的问题。</sup>

#### 初始设置

1. 确保只启用一个广告过滤扩展（避免测试结果被其他扩展污染）
1. 确保在开始测试之前插件点击后运行或类似的功能已经启用
1. 在被测试的过滤扩展中选择下列过滤规则列表：
    - EasyList
    - Peter Lowe's Ad server list
    - EasyPrivacy
    - Fanboy's Social Blocking List
    - Malware domain lists
    - ABP 应关闭_"允许非侵入式广告 "_
    - uBlock 应开启 uBlock's filters（增加 140 条规则）以及额外的 malware domains 列表（增加 1,487 条规则）

#### 测试步骤

1. 启用测试所要用到的过滤扩展并正确设置
1. 只打开"新标签页"
1. 退出 Firefox
1. 启动 Firefox
1. 在地址栏粘贴上 <http://news.yahoo.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://news.google.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.huffingtonpost.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.cnn.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.nytimes.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.foxnews.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.nbcnews.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.dailymail.co.uk/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.washingtonpost.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <http://www.theguardian.com/>，等待页面载入完毕
1. 新建标签页并在地址栏粘贴上 <https://news.ycombinator.com/>，等待页面载入完毕
1. 保持浏览器处于空闲状态 2 分钟
1. 新建标签页并在地址栏粘贴上 `about:memory`，等待页面载入完毕
1. 对于 Firefox，点击 _"Free memory"_ 区域处的 _"Minimize memory usage"_ 按钮
1. 对于 Firefox，点击 _"Show memory reports"_ 区域处的 _"Measure"_ 按钮
1. 对于 Firefox，记录下 _"Explicit Allocations"_ 显示的值（参见下面的注意事项）/ 对于 Chromium：记录下 _Σ_ 的值

在测试不安装过滤扩展、ABP 和 uBlock 时我都**严格**按上述步骤操作。

#### 测试结果

- **Firefox**
    - 不安装过滤扩展：**751.22 MB**（将此作为参考值）
    - **Adblock Plus** 2.6.10：**639.49 MB**（比参考值_少_ 111.7 MB）
    - **uBlock Origin** 1.1.1：**465.86 MB**（比参考值_少_ 285.4 MB，比 ABP _少_ 173.6 MB）
- **Chromium**
    - 不安装过滤扩展：**1,342.87 MB**（将此作为参考值）
    - **Adblock Plus** 1.9.3：**1,525.4 MB**（比参考值_多_ 182.5 MB）
    - **uBlock Origin** 1.1.1：**1,110.02 MB**（比参考值_少_ 232.9 MB，比 ABP _少_ 415.4 MB）

**重要说明：** 你不能直接比较两款浏览器的内存占用值，它们各自的运行机制不尽相同。本基准测试更多的是比较同一个浏览器内不同过滤扩展的内存占用量。

#### 注意事项

本次测试是在 Linux Mint 系统的 64 位 Firefox 41.0 和 64 位 Chromium 45.0.2454.85 浏览器中进行的，并且不存在其他任何扩展。

本次测试是在 Linux Mint 系统的 64 位 Firefox 34 和 64 位 Chromium 39 浏览器中进行的，并且不存在其他任何扩展。

对于 Firefox，我之所以采用 _"Explicit Allocations"_ 的值是因为它是内存使用方面"最值得关注的一个数值"。

没有详细的细节说明，本次测试的硬件配置为 i5 四核 CPU 加 8 GB 物理内存。

如果任何人有兴趣重复我的测试，那很好，能确认一下我测试结果的正确性。