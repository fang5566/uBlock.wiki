[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

有很多人要求我增加完全关闭 uBlock 的功能，比如 [#40](https://github.com/gorhill/uBlock/issues/40) 和 [#403](https://github.com/gorhill/uBlock/issues/403)。

其实我并打算提供这项功能，既然浏览器本身可以禁用扩展，我又何必要在 uBlock 里面实现呢？

但不管怎样，我还是将完全"禁用" uBlock 的功能开放给了[高级用户](https://github.com/fang5566/uBlock/wiki/高级用户特性)，只不过它是通过创建一条针对所有网络请求的全局 `allow` 规则来实现的：

![全局允许所有请求](https://user-images.githubusercontent.com/886325/42134019-c298f4ba-7d33-11e8-8bba-f8f20aae8034.png)

虽然它更像是 _"允许所有域名下的所有请求 "_，但作用和 _"全局关闭 uBlock"_ 是完全一样的。你可以点击橡皮擦按钮回退此操作。

请记住以下事项：
 - [动态过滤的优先级逻辑](https://github.com/fang5566/uBlock/wiki/动态过滤优先级)，这表示只要没有比全局 _全部允许_ 更高优先级的规则存在，上述方法就依然可以正常使用。
 - 修饰过滤机制仍将生效，所以你也可以[默认完全禁止修饰规则生效](https://github.com/gorhill/fang5566/wiki/基于站点的开关#禁止修饰规则生效)。