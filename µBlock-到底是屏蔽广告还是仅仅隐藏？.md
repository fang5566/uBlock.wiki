最近我听到许多关于 μBlock 的不实消息，这些消息并不意外地都来自匿名的渠道。

我会将它们正式记录在这里。

最近有很多人在各种场合用低劣的手段抨击 μBlock，下面是一个典型的说辞：

> 最近有人发现 uBlock 实际上没有"屏蔽"广告，仅仅是在显示以后隐藏它们，而 Adblock 才真正是在广告显示之前就屏蔽了。 

The statement above is plain fear-using-disinformation. That kind of disinformation also happens to be convenient to the incumbent blockers, and also to those who have an interest in people using those incumbent blockers.

μBlock 有两种[兼容 ABP 的过滤规则](https://adblockplus.org/zh_CN/filters)，分别是网络规则和修饰规则，其中_修饰规则_可以认为是 Adblock Plus("ABP") 的_元素隐藏_规则。

#### 网络规则

网络规则是用来阻止网页发送网络请求给远程服务器来下载远程资源，µBlock 甚至可以阻止发送中的网络请求，达到节省带宽，减少隐私暴露的目的，毕竟如果你没有连接远程服务器它就无法记录你的任何信息。

**简答：** 网络规则是用来屏蔽资源的，网络请求在离开浏览器之前就已经被取消。

#### 修饰规则

修饰规则的作用是移除网页上的 DOM 元素，在保护隐私方面它没什么价值。它基本上是用来移除无用的内容来让网页更美观，而通常网络规则无法屏蔽这些元素。就像 ABP 一样，µBlock 会根据匹配的修饰规则隐藏网页上的 DOM 元素，但 µBlock 的实现方式却[有所不同](https://github.com/gorhill/uBlock/wiki/Cosmetic-filtering-in-%C2%B5Block:-version-0.4.0.0-update)。

不同类型的修饰规则的实现方式也不同：

- 特定的修饰规则：在网页最顶层 DOM 加载之前就插入规则
- 通用的修饰规则：在网页最顶层 DOM 加载之后才插入规则
    - 规则可缓存
- 缓存的通用修饰规则：在网页最顶层 DOM 加载之前就插入规则

**简答：** 修饰规则是用来隐藏资源的，根据不同类型的修饰规则实现方式也有所不同。

#### Hosts 文件

µBlock 也支持解析和运行 hosts 文件，而这点是 ABP 是做不到的。所有 hosts 文件中的条目都会被解析为规则，这就意味着网页不会从 hosts 文件中的远程服务器获取任何资源，甚至不会尝试建立连接。

**简答：** 它是用来屏蔽资源的，网络请求在离开浏览器之前就已经被取消。
