Stable release of uBO/webext has been available on AMO since early September 2017. uBO/webext is compatible with Firefox 52 and above. With Firefox 52 specifically, some features in uBO/webext may be disabled.

- [Read carefully if using uBO/webext](#read-carefully-if-using-ubowebext)
- [Firefox for Android](#firefox-for-android)
- [Future of uBO/legacy](#future-of-ubolegacy)

### 使用 uBO/webext 的用户请仔细阅读

uBO/webext 最适合 Firefox 57 及更高版本，并开启多进程功能时使用。

有许多用户[报告](http://forums.mozillazine.org/viewtopic.php?p=14764474#p14764474)说使用时遇到部分网站无法正常显示，或图片无法正常加载等问题。我发现其中有许多问题是由于在 uBO/webext 以外还使用了一些旧式扩展。例如，在 [GreaseMonkey](https://www.reddit.com/r/uBlockOrigin/comments/6xl3em/image_links_suddenly_blocked_by_ublock_origin/) 里开启了 Reek's AAK 脚本[导致](https://www.reddit.com/r/firefox/comments/6x8hbe/ublock_origin_is_a_webextension_in_amo_stable/dmf6j5k/) 图片无法载入。

如果遇到这类问题，你必须禁用所有旧式扩展看看问题是否解决。如果问题解决，你再一个一个启用旧式扩展来查找是哪个扩展引起的问题。

部分旧式扩展会导致浏览器禁用多进程模式，显然**多进程被关闭**后会产生许多[页面载入失败](https://bugzilla.mozilla.org/show_bug.cgi?id=1348497#c27)问题。

所有扩展都在逐步过渡到 WebExtensions，现在正是你开启弃用旧式扩展的好时机，毕竟再过几周 Firefox 57 发布时就将停止支持旧式扩展。

还有一些特定的 webext 扩展会导致 Firefox 无法正确载入页面：

- [Extension with listener at webRequest.onHeadersReceived breaks navigation (crash/blank page) when the previous page performs sync XHR upon unload](https://bugzilla.mozilla.org/show_bug.cgi?id=1401516)
- [Empty page using uBo / ABP webext (even whitelisting the site)](https://bugzilla.mozilla.org/show_bug.cgi?id=1396226)
- [Presence of an Webextension makes the head element missing on (iframe) load](https://bugzilla.mozilla.org/show_bug.cgi?id=1375875)

另一个选择是安装 [uBO 1.13.8](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/versions/?page=1#version-1.13.8) 并取消它的自动更新功能。

Having issues with uBO's cache storage being wiped-out on every restart of the browser? See if <http://forums.mozillazine.org/viewtopic.php?f=9&t=3034189> helps.

### Firefox for Android

**Firefox for Android 56:** you can access the popup panel using the "uBlock Origin" menu entry. However, the dashboard can't be accessed through `about:addons`. This is fixed in Firefox for Android 57. The workaround is to open uBO's dashboard through uBO's popup panel. Once you access the dashboard, you could create a bookmark out of it to allow direct access in the future.

**Firefox for Android 55:** As per [documentation](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Differences_between_desktop_and_Android), only with Firefox Mobile 55 (beta) you can access uBO's popup panel.

### 与 uBO/legacy 的区别

- `script:contains` 过滤规则会失效
     - uBO 自带的规则列表早就停止依靠这种规则语法解决所报告的过滤问题。
- ~~修饰规则不再使用浏览器的用户样式~~ [已在 f32868766340e2fb8ec689f4b5683a413de847b6 中修复](https://github.com/gorhill/uBlock/commit/f32868766340e2fb8ec689f4b5683a413de847b6)
- uBO/webext 访问后台网络请求的能力受到限制，相比之下 uBO/legacy 可以完全访问所有后台网络请求。例如，你无法看到（和屏蔽）其他扩展建立的网络请求。相关的 bug 说明参见：["Support moz-extension: urls in MatchPattern"](https://bugzilla.mozilla.org/show_bug.cgi?id=1271354#c14).

### uBO/legacy 版本的未来

对于所有基于 Firefox 52 及以下版本的 Firefox 及其衍生浏览器，来自 <https://addons.mozilla.org/> 的 uBO 将无法使用，想继续使用 uBO 开发版本的用户都必须[手动安装 `xpi` 版本](https://github.com/gorhill/uBlock/tree/master/dist#firefox-legacy)。

就在写作本文时，我还没有计划停止开发 uBO/legacy 版本。但做一番假设，如果继续维护旧版变得不轻松的话，或许未来某个时候计划会有所改变。

我不希望使用旧版本 Firefox 的用户测试并汇报 uBO 的问题，因为我没有时间对所有老版本 Firefox 的用户进行测试。

如果你还是想使用 uBO/legacy 版本，这里有一个志愿者创建了一个扩展，允许 uBO/webext 实现自动更新：<https://github.com/JustOff/ublock0-updater>.

### 其他

[Issue #2795](https://github.com/gorhill/uBlock/issues/2795) 集合了当前一系列 [bugzilla.mozilla.org](https://bugzilla.mozilla.org/) 上只影响 uBO/webext 版本的问题。

记得备份你的 uBO 设置，如果从 uBO/legacy 转换到 uBO/webext 失败了，你还可以从备份的文件还原所有设置（参见 [控制面板的 _设置_ 版块里的备份/还原功能](https://github.com/fang5566/uBlock/wiki/控制面板的“设置”版块#备份和还原)）。