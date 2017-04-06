**注意：**以下是使用 Firefox 52 和 Chromium 59 测试得到的最新结果。之前的基准测试情况参见：

- Firefox 41/Chromium 45: [参见该历史版本](https://github.com/fang5566/uBlock/wiki/Firefox-%E5%9C%A8%E5%9F%BA%E5%87%86%E6%B5%8B%E8%AF%95%E4%B8%AD%E7%9A%84%E5%86%85%E5%AD%98%E5%8D%A0%E7%94%A8%E5%80%BC/dbeb5a2a6b01411413d9b29071374c0b5d5bed79)
-***
+- Firefox 35/Chromium 39: [参见该文章](https://github.com/fang5566/uBlock/wiki/Firefox-%E5%9C%A8%E5%9F%BA%E5%87%86%E6%B5%8B%E8%AF%95%E4%B8%AD%E7%9A%84%E5%86%85%E5%AD%98%E5%8D%A0%E7%94%A8%E5%80%BC%EF%BC%882015-03-07%EF%BC%89)

#### 初始设置

1. 确保只启用一个广告过滤扩展（避免测试结果被其他扩展污染）
1. 确保在开始测试之前插件点击后运行或类似的功能已经启用
1. 过滤扩展中按如下方式配置：
    - uBlock Origin：默认设置。
    - Adblock Plus：开启 EasyList + EasyPrivacy，不开启“允许非侵入式广告”功能。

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

- **Firefox 52**（基准测试结果更新于 2017 年 4 月 3 日）
    - FF 52.0 需要测量两部分：主进程 + 网页内容
    - 不安装过滤扩展： 175 MB + 1,397 MB = **1,572 MB**（将此作为参考值）
    - **Adblock Plus** 2.8.2: 241 MB + 626 MB = **867 MB**（比参考值_少_ 705 MB）
    - **uBlock Origin** 1.11.4: 176 MB + 488 MB = **664 MB**（比参考值_少_ 908 MB，比 ABP _少_ 203 MB）
- **Chrome 59**（基准测试结果更新于 2017 年 4 月 3 日）
    - 不安装过滤扩展：**1,615 MB**（将此作为参考值）
    - **Adblock Plus** 1.13.2: **1,253 MB**（比参考值_少_ 362 MB）
    - **uBlock Origin** 1.11.4: **832 MB**（比参考值_少_ 783 MB，比 ABP _少_ 421 MB）

**重要说明：** 你不能直接比较两款浏览器的内存占用值，它们各自的运行机制不尽相同。本基准测试更多的是比较同一个浏览器内不同过滤扩展的内存占用量。

#### 注意事项

本次测试不存在其他任何扩展。

对于 Firefox，我采用 _"Explicit Allocations"_ （显式分配）的值，因为它是内存使用方面“最值得关注的一个数值”。

没有更多的细节说明，本次测试的硬件配置为 i5 四核 CPU 加 8 GB 物理内存。

如果任何人有兴趣重复我的测试，那很好，能确认一下我测试结果的正确性。