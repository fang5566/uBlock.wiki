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

勾选此项允许你禁止浏览器的预读取功能。当预读取功能被开启时，即使 uBlock 打算屏蔽远端服务器的资源，浏览器依然能够与它们建立连接。

你可以使用此项阻止浏览器跳过 uBlock 的过滤引起与远端服务器建立连接。

Mozilla 关于[_"预读取链接功能的常见问题解答 "_](https://developer.mozilla.org/docs/Web/HTTP/Link_prefetching_FAQ)：

> **隐私影响：**除了上面提到的 referer 和 URL 对隐私的影响，预读取功能通常还会导致被预读取的站点的 cookies 被人访问。

Google 的[_"使网页更快载入 "_](https://support.google.com/chrome/answer/1385029)的回答：

> 如果你在 Chrome 里打开该选项，所有被预渲染或预读取的网站（以及任何内嵌的资源）都可能会设置和读取它们自身的 cookies 就好像你之前访问过这些网页 -- 即使你根本没有访问过它们。

#### 禁止 hyperlink auditing/beacon

勾选此项可以禁止 hyperlink auditing/beacon<sup>[1]</sup> 功能。_Hyperlink auditing_ 和 _Send beacon_ 完全可以概括为一项"回拨"功能（甚至可以是"外拨到任何地方"），关于它的详细解释请看[这里](http://www.wilderssecurity.com/threads/hyperlink-auditing-aka-a-ping-and-beacon-aka-navigator-sendbeacon.364904/)。

<sub>**[1]重要提示：**Chromium 无法禁用 _"Send beacon"_ 特性，不过高级用户可以屏蔽后台网络请求，包括与 beacon 有关的网络请求。</sub>

#### 备份和恢复

最下面这部分是方便你备份、恢复和重置所有 uBlock 的设置。

建议你定期备份所有 uBlock 的设置。