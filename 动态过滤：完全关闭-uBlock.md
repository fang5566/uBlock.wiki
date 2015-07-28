[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

有很多人要求我增加完全关闭 uBlock 的功能，比如 [#40](https://github.com/gorhill/uBlock/issues/40) 和 [#403](https://github.com/gorhill/uBlock/issues/403)。

其实我并打算提供这项功能，既然浏览器本身可以禁用扩展，我又何必要在 uBlock 里面实现呢？

但不管怎样，我还是增加了完全"禁用" uBlock 的功能，只不过它是通过创建一条针对所有网络请求的全局 `allow` 规则来实现的：

![全局允许所有请求](https://cloud.githubusercontent.com/assets/6733770/7446377/d03b1ab4-f1ac-11e4-9a86-455a34bfca95.png)

虽然它更像是_"允许所有域名下的所有请求 "_，但作用和_"全局关闭 uBlock"_ 是完全一样的。你可以点击橡皮擦按钮回退此操作。

请记住[动态过滤的优先级逻辑](https://github.com/fang5566/uBlock/wiki/%E5%8A%A8%E6%80%81%E8%BF%87%E6%BB%A4%E4%BC%98%E5%85%88%E7%BA%A7)，这表示只要没有比全局_全部允许_ 更高优先级的规则存在，上述方法就依然可以正常使用。