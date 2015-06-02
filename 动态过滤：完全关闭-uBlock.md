[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

有很多人要求我增加完全关闭 uBlock 的功能，比如 [#40](https://github.com/gorhill/uBlock/issues/40) 和 [#403](https://github.com/gorhill/uBlock/issues/403)。

其实我并打算提供这项功能，既然浏览器本身可以禁用扩展，我又何必要在 uBlock 里面实现呢？

但不管怎样，我还是增加了完全"禁用" uBlock 的功能，只不过它是通过创建一条针对所有网络请求的全局 `allow` 规则来实现的：

![全局允许所有请求](https://cloud.githubusercontent.com/assets/6733770/7446377/d03b1ab4-f1ac-11e4-9a86-455a34bfca95.png)

虽然它更像是_"允许所有域名下的所有请求 "_，但作用和_"全局关闭 uBlock"_ 是完全一样的。你可以点击橡皮擦按钮回退此操作。

补充：上述说法现在不对了，根据 gorhill 说的："这只是一个建议的临时解决办法，可能有效也可能无效，取决于当前是否有动态规则在用。而且现在有了严格屏蔽功能（本文写于严格屏蔽出现以前），在处理 `doc` 请求方面， 严格屏蔽优先级高于动态过滤。"（来源：https://github.com/gorhill/uBlock/issues/255#issuecomment-106779773）

换句话说，在启用严格屏蔽功能（建议启用）的情况下，即使采用这个临时解决办法，所有被屏蔽整个域名的站点仍旧无法使用。