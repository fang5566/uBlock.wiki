[![Vim test](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/vim-test-abp-vs-ublock.png)](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/benchmarks/vim-test-abp-vs-ublock.png)<br><sup>Infamous VIM test: ABP 1,900 MB vs. uBlock 392 MB. Firefox 35 64-bit. ABP systematically adds around 3.5 MB per page **and per-frame** on a page, when using only _EasyList_.</sup>

#### 预设置

1. 确保只启用这一个广告过滤扩展（避免测试结果被其他扩展污染）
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
    - No blocker: **1,169.35 MB** (reference memory usage)
    - **Adblock Plus** 1.8.8: **1,509.05 MB** (reference _plus_ 339.7 MB)
    - **µBlock** 0.8.2.0: **1,042.94 MB** (reference _minus_ 126.41 MB, ABP _minus_ 466.11 MB)

**Important:** You can't compare directly the figures between the browsers -- they are taken using different methodology from one browser to the other. The benchmarks are more to compare the figures for various blockers within the same browser.

#### Notes

Tested on Firefox 34 64-bit and Chromium 39 64-bit on Linux Mint. No other extensions were present.

For Firefox, I chose the _"Explicit Allocations"_  figure because as per Firefox, it is "the single best number to focus on" with regard to memory usage.

Without going into details, hardware is i5 quadcore + 8 GB

If other users feel like repeating the tests, it would be nice just to confirm I got everything right.

#### Raw data

<https://github.com/gorhill/uBlock/blob/master/doc/benchmarks/mem-usage-overall-20141224.ods>