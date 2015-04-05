[![Vim test](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/vim-test-abp-vs-ublock.png)](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/vim-test-abp-vs-ublock.png)<br><sup>Infamous VIM test: ABP 1,900 MB vs. uBlock 392 MB. Firefox 35 64-bit. ABP systematically adds around 3.5 MB per page **and per-frame** on a page, when using only _EasyList_.</sup>

#### 预设置

1. 确保只启用一个广告过滤扩展（避免测试结果被其他扩展污染）
1. 确保开始测试之前启用了插件点击后运行或类似的功能
1. 测试所用的过滤扩展开启下列过滤规则列表：
    - EasyList
    - Peter Lowe's Ad server list
    - EasyPrivacy
    - Fanboy's Social Blocking List
    - Malware domain lists
    - ABP 需关闭_"允许非侵入式广告 "_
    - uBlock 开启 uBlock's filters（增加 80 条规则）以及额外的 malware domains 列表（增加 1,459 条规则）

#### 测试步骤

1. 启用测试所用到的过滤扩展并正确设置
1. 只打开"新标签页"这个空白页面
1. 关闭 Firefox
1. 打开 Firefox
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
    - 不安装过滤扩展：**613.55 MB**（将此作为参考值）
    - **Adblock Plus** 2.6.6：**625.05 MB**（比参考值**多** 11.5 MB）
    - **µBlock** 0.8.2.0：**426.85 MB**（比参考值**少** 186.7 MB，比 ABP **少** 198.2 MB）
- **Chromium**
    - 不安装过滤扩展：**1,169.35 MB**（将此作为参考值）
    - **Adblock Plus** 1.8.8：**1,509.05 MB**（比参考值**多**  339.7 MB）
    - **µBlock** 0.8.2.0：**1,042.94 MB**（比参考值**少** 126.41 MB，比 ABP **少** 466.11 MB）

**重要说明：** 你不能直接比较两款浏览器的内存占用值，它们各自的运行机制不尽相同。本基准测试更多的是比较同一个浏览器里不同过滤扩展的内存占用值。

#### 注意事项

本次测试是在 Linux Mint 系统的 64 位 Firefox 34 和 64 位 Chromium 39 浏览器中进行的，并且不启用其他任何扩展。

对于 Firefox，我之所以采用 _"Explicit Allocations"_ 的值是因为它是内存使用方面"最值得关注的一个值"。

不详细说明的情况下本次测试配置为 i5 四核 CPU 外加 8 GB 物理内存。

如果你有兴趣重复我的测试，不妨确认一下我测试结果的正确性。

#### 原始数据

<https://github.com/gorhill/uBlock/blob/master/doc/benchmarks/mem-usage-overall-20141224.ods>