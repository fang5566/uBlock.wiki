[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

有些人咨询我是否可以做到针对当前站点禁用修饰规则，而不禁用整个 uBlock，这样他们能继续屏蔽第三方资源避免被广告、跟踪和分析行为骚扰。

实际上用动态过滤就可以做到，只要针对当前站点创建一条本地的 `allow` 过滤（绿色）：

![启用/禁用修饰规则](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-turn-off-cosmetic.gif)<br>
<sup>只有 `twitter.com` 被允许， `google-analytics.com` 仍保持屏蔽。</sup>

针对当前站点使用 `allow` 规则可以禁止网络规则**和**修饰规则在第一方域名生效。 