1. µBlock 会载入默认选择的过滤规则列表：
    - 这时会出现短时的内存波动（因为在载入、解析、排序和保存），但最终会被垃圾收集器回收
    - 所有这些短时内存波动会导致 μBlock 的基准内存占用值增加
1. **几分钟之后**，µBlock 会检查是否有过滤规则列表需要更新
1. 如果有一个或多个规则列表需要更新，µBlock 会启动后台任务以获取规则列表的最新版本，无论列表实际是否过期。
1. 一旦所有规则列表更新完毕，µBlock 就会从内存中刷新并载入最新版本的列表
    - 这时又会出现一轮短时的内存波动，但最终会被垃圾收集器回收
    - 同样地所有这些短时内存波动会导致 μBlock 的基准内存占用值增加
    - 你可以根据自己需要禁止自动更新，但建议让 μBlock 来管理，手动强制更新还是作为第二选择吧
1. **几分钟之后**，如果没再选择其他规则列表或列表内容没有发生变化，µBlock 会生成一个快照
    - 有了快照 µBlock 下次载入时就可以跳过解析和排列数据的步骤
    - 生成快照同样也会导致短时的内存波动，但最终也会被垃圾收集器回收
    - 同样地所有这些短时内存波动会导致 μBlock 的基准内存占用值增加
    - 任何更改规则列表的选择和列表内容发生变化都会使 μBlock 的快照作废
1. 即使基准内存占用值增加，在进行垃圾回收以后 μBlock 的_自身内存占用_依然要比 Adblock Plus 要少一些。
1. µBlock 在打开网页之后 _增加的一小部分内存占用_也远比 ABP 来的少
    - 打开网页以后增加的内存占用只是网页本身内存占用的一部分
    - 相对于用 Chromium 的_"任务管理器"_查看的扩展自身内存占用值，打开网页后增加的内存占用值用户是无法轻易查看到的
    - 虽然这个值不太直观，但已经足以得出 μBlock 比 ABP 节省内存的结论了，毕竟 µBlock **没有**将数千条 CSS  规则插入到网页和嵌入框架当中

所以如果你此时的 µBlock 已经有了一份有效的快照，µBlock 的运行效率就最高。

The next time you launch µBlock and there is a valid selfie, the load time will be a fraction of the load time when no selfie is available, and µBlock's baseline memory footprint will be smaller than when µBlock launches without a selfie available.

So my point is that µBlock will perform best efficiency wise if you leave it time to optimize itself after installation: In subsequent launches, µBlock will perform more efficiently than what you may have observed right after you installed it.

***

Also, if you want to look at memory figures, aside the above notes regarding garbage collection, keep in mind:

- The [Chromium bug](https://code.google.com/p/chromium/issues/detail?id=441500) which causes systemetically a memory leak when opening an extension popup UI.
- Currently opened extension option page(s) contribute to increase the extension's memory use
- Sometimes a browser's garbage collector ("GC") is lazier than others, i.e. it may takes longer to kick in.
    - In my benchmarks, it has happened I had to force a GC cycle using dev tools.

***

- Notes: the above is especially true for Chromium-based browser. However with the [early preview of the Firefox version](https://github.com/gorhill/uBlock/issues/27#issuecomment-67308172), the memory churning referred to above seems to result in much smaller memory peak usage.
- Related: ["Notes on memory benchmarks, selfies"](https://github.com/gorhill/uBlock/wiki/Notes-on-memory-benchmarks,-selfies)
- Beware: ["Popup UI of extensions causes systematic memory leaks"](https://code.google.com/p/chromium/issues/detail?id=441500)