![图 1](https://cloud.githubusercontent.com/assets/585534/8024482/4c6f01b0-0d03-11e5-942c-64fe9e2a3686.png)

### 一些没有额外解释的选项的说明

#### 加入右键菜单

如果勾选此项，uBlock 就可以在右键菜单中添加菜单项来改善它的易用性。目前 uBlock 只添加了一个右键菜单项 -- _"屏蔽元素 "_，目的是打开元素选择器隐藏页面上的特定元素。

#### 适合色盲人士

目前适合开启了 _"我是高级用户 "_（参见下方）选项的用户使用。

#### 我是高级用户

如果勾选此项，你就可以使用 [uBlock 的动态过滤](https://github.com/fang5566/uBlock/wiki/%E5%8A%A8%E6%80%81%E8%BF%87%E6%BB%A4)，同时 uBlock 的弹出菜单会显示动态过滤的面板。

取消勾选此项则会禁用动态过滤功能，uBlock 的弹出菜单也不再显示动态过滤面板。

在_高级用户_ 模式下，你还可以屏蔽[后台网络请求](https://github.com/fang5566/uBlock/wiki/%E5%90%8E%E5%8F%B0%E7%BD%91%E7%BB%9C%E8%AF%B7%E6%B1%82)。

#### 禁止预读取

Checking this will disable prefetching in your browser. When prefetching is enable, the browser _can_ still establish connections to remote servers even if the resource from these remote servers are meant to be blocked by uBlock.

This prevent the browser from bypassing uBlock's filtering engine before establishing connections to remote servers.

Mozilla's [_"Link prefetching FAQ"_](https://developer.mozilla.org/docs/Web/HTTP/Link_prefetching_FAQ):

> **Privacy implications** Along with the referral and URL-following implications already mentioned above, prefetching will generally cause the cookies of the prefetched site to be accessed.

Google's [_"Make webpages load faster"_](https://support.google.com/chrome/answer/1385029):

> If you turn this setting on in Chrome, websites (and any of their embedded resources) that are prerendered or prefetched may set and read their own cookies as if you had visited them before -- even if you don’t visit the prerendered or prefetched pages after all.

#### 禁止 hyperlink auditing/beacon

Checking this will prevent hyperlink auditing/beacon<sup>[1]</sup>. _Hyperlink auditing_ and _Send beacon_ are best summarized as "phone home" features (or even "phone anywhere"). The details are well explained [here](http://www.wilderssecurity.com/threads/hyperlink-auditing-aka-a-ping-and-beacon-aka-navigator-sendbeacon.364904/).

<sub>**[1] Important note:** _"Send beacon"_ can not be disabled in Chromium. Advanced users can filter behind-the-scene network requests, where the beacon-related network requests show up.</sub>

#### 备份和恢复

最下面这部分是方便你备份、恢复和重置所有 uBlock 的设置。

建议你定期备份所有 uBlock 的设置。