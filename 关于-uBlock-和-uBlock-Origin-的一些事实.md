#### uBlock 才是主分支，uBlock Origin 只是修复了些 bug

证据：_"如果你正使用 uBlock Origin，我们更欢迎你转用我们的 **uBlock 主项目**"_（[ublock.org 常见问题解答](https://www.ublock.org/faq/)）。

完全不对。

两个项目各自的发布历史：
- [uBlock](https://github.com/chrisaljoudi/uBlock/releases)
- [uBlock Origin](https://github.com/gorhill/uBlock/releases)

摘要（[来自维基百科](https://en.wikipedia.org/wiki/UBlock)）：

| uBlock | uBlock Origin |
|--------|---------------|
| | 手动编辑基于站点的开关 |
| | [基于站点的修饰规则开关](https://github.com/fang5566/uBlock/wiki/%E5%BF%AB%E9%80%9F%E6%8C%87%E5%8D%97%EF%BC%9A%E5%BC%B9%E5%87%BA%E7%95%8C%E9%9D%A2#%E7%A6%81%E6%AD%A2%E4%BF%AE%E9%A5%B0%E8%A7%84%E5%88%99%E7%94%9F%E6%95%88) |
| [通过 FF 的查看器添加修饰规则](https://github.com/chrisaljoudi/uBlock/issues/1211#issuecomment-91652206) | |
| [修改用户界面](https://github.com/chrisaljoudi/uBlock/releases/tag/0.9.3.5)（更换了外观）  | |
| [去除字体图标](https://github.com/chrisaljoudi/uBlock/issues/1181) | |
| [~~基于站点的开关~~](https://github.com/chrisaljoudi/uBlock/issues/1306) ([已取消](https://github.com/chrisaljoudi/uBlock/commit/fa3666f85d7dddfc274f6f27d20c6787d8bc43b8#diff-305c2fdde2804d752c9bfde050f38df9)) | |
| [~~严格屏蔽~~](https://github.com/chrisaljoudi/uBlock/issues/1306) ([已取消](https://github.com/chrisaljoudi/uBlock/commit/fa3666f85d7dddfc274f6f27d20c6787d8bc43b8#diff-6e66de32e163ae59682ad852a7ca3762)) | |
| | [适合色盲用户的模式](https://github.com/chrisaljoudi/uBlock/issues/467#issuecomment-95177219) |
| | [统一的记录台](https://github.com/fang5566/uBlock/wiki/%E8%AE%B0%E5%BD%95%E5%8F%B0) |
| | 在记录台显示修饰规则 |
| [对老版本 Firefox 添加工具栏支持](https://github.com/chrisaljoudi/uBlock/pull/1321) | |
| [支持在 Safari 里屏蔽内联脚本](https://github.com/chrisaljoudi/uBlock/commit/82118cb075732549289d3accb8cf3ea6d9f9d9fc) | |
| 在记录台显示修饰规则 | |
| | [动态 URL 过滤](https://github.com/fang5566/uBlock/wiki/%E5%8A%A8%E6%80%81-URL-%E8%BF%87%E6%BB%A4) |
| [通过 FF 的查看器添加网络规则](https://github.com/chrisaljoudi/uBlock/pull/1324) |
| | [保护隐私，禁止浏览器预读取](https://github.com/fang5566/uBlock/wiki/%E6%8E%A7%E5%88%B6%E9%9D%A2%E6%9D%BF%E7%9A%84%22%E8%AE%BE%E7%BD%AE%22%E7%89%88%E5%9D%97#%E7%A6%81%E6%AD%A2%E9%A2%84%E8%AF%BB%E5%8F%96) |
| | [保护隐私，禁止超链接回传](https://github.com/fang5566/uBlock/wiki/%E6%8E%A7%E5%88%B6%E9%9D%A2%E6%9D%BF%E7%9A%84%22%E8%AE%BE%E7%BD%AE%22%E7%89%88%E5%9D%97#%E7%A6%81%E6%AD%A2-hyperlink-auditingbeacon%E8%B6%85%E9%93%BE%E6%8E%A5%E5%9B%9E%E4%BC%A0) |
| | [通过记录台创建静态规则](https://github.com/fang5566/uBlock/wiki/%E8%AE%B0%E5%BD%95%E5%8F%B0#%E9%9D%99%E6%80%81%E7%BD%91%E7%BB%9C%E8%A7%84%E5%88%99) |
| | [基于站点的禁止远程字体开关](https://github.com/fang5566/uBlock/wiki/%E5%BF%AB%E9%80%9F%E6%8C%87%E5%8D%97%EF%BC%9A%E5%BC%B9%E5%87%BA%E7%95%8C%E9%9D%A2#%E7%A6%81%E6%AD%A2%E8%BF%9C%E7%A8%8B%E5%AD%97%E4%BD%93) |
| | [查找静态规则所属的规则列表](https://github.com/fang5566/uBlock/wiki/%E8%AE%B0%E5%BD%95%E5%8F%B0#%E6%9F%A5%E6%89%BE%E9%9D%99%E6%80%81%E8%A7%84%E5%88%99%E6%89%80%E5%B1%9E%E7%9A%84%E8%A7%84%E5%88%99%E5%88%97%E8%A1%A8) |
| | [对老版本 Firefox 添加工具栏支持](https://github.com/gorhill/uBlock/issues/264)  |
| | [隐私：避免 WebRTC 泄露本地 IP 地址](https://github.com/fang5566/uBlock/wiki/%E6%8E%A7%E5%88%B6%E9%9D%A2%E6%9D%BF%E7%9A%84%22%E8%AE%BE%E7%BD%AE%22%E7%89%88%E5%9D%97#%E9%81%BF%E5%85%8D-webrtc-%E6%B3%84%E9%9C%B2%E6%9C%AC%E5%9C%B0-ip-%E5%9C%B0%E5%9D%80)  |
| | [DOM 查看器](https://github.com/gorhill/uBlock/releases/tag/1.0.0.0)  |
| | [云存储支持](https://github.com/fang5566/uBlock/wiki/云存储)  |

修复 Bug/issue 与添加有用的新特性一样至关重要，尤其对于一个自称一直在积极开发的项目来说。

对于已报告的 [issues，uBlock Origin 已经修复了，今后也会继续修复](https://github.com/gorhill/uBlock/issues?q=is%3Aissue+is%3Aclosed+sort%3Aupdated-desc)。

就在文本写作时 (2015-08-28)，uBlock 的开发基本上已停滞数周了，包括停止[修复 bug](https://github.com/chrisaljoudi/uBlock/issues?q=is%3Aissue+is%3Aclosed+sort%3Aupdated-desc)（虽然维护者在其[捐赠页面](https://donorbox.org/ublock)声称_"uBlock 小组一直致力于开发和设计 uBlock"_）。

***

#### "uBlock Origin 比 uBlock 更高效"或 "uBlock 比 uBlock Origin 更高效"

证据：[我以前见过此说法]

毫无意义。

uBlock 之所以高效是因为它由多部分所组成的核心过滤引擎。它在 fork 的时候业已成熟，并且在修复 [issue #58](https://github.com/gorhill/uBlock/issues/58) 和 [issue #59](https://github.com/gorhill/uBlock/issues/59) 过程中[代码得到 uBlock Origin 的重构](https://github.com/gorhill/uBlock/commit/2234933b82d1c17af42ba574b6515937c7515029#diff-522a16ddeed280252d7c3a351261b441)。所以这两个分支的核心过滤引擎基本上是一样的，即拥有几乎相同的性能。**更新** (2015-08-28)：静态过滤引擎可以更进一步地用来[修复 uBlock Origin 的 issue #621 ](https://github.com/gorhill/uBlock/issues/621).

- [uBlock: `static-net-filtering.js`](https://github.com/chrisaljoudi/uBlock/commits/master/src/js/static-net-filtering.js) vs [uBlock Origin `static-net-filtering.js`](https://github.com/gorhill/uBlock/commits/master/src/js/static-net-filtering.js)
- [uBlock: `cosmetic-filtering.js`](https://github.com/chrisaljoudi/uBlock/commits/master/src/js/cosmetic-filtering.js) vs [uBlock Origin `cosmetic-filtering.js`](https://github.com/gorhill/uBlock/commits/master/src/js/cosmetic-filtering.js)
- [uBlock: `contentscript-end.js`](https://github.com/chrisaljoudi/uBlock/commits/master/src/js/contentscript-end.js) vs [uBlock Origin `contentscript-end.js`](https://github.com/gorhill/uBlock/commits/master/src/js/contentscript-end.js)

***

#### Chris Aljoudi 是 "uBlock 的原作者"

证据：[这里](https://twitter.com/thenickde/status/614503721590898688)。

完全不对。

在 [Chris Aljoudi](https://github.com/chrisaljoudi) 于 4 月 1 日**接手**时他还是一名[较次要的贡献者](https://github.com/gorhill/uBlock/graphs/contributors)：

![a](https://cloud.githubusercontent.com/assets/585534/8421391/cbd59f96-1e9b-11e5-886d-278a00a32792.png)

在**接手**以前，他一直致力于进一步开发 Safari 版本的 uBlock，此版本[最初](https://github.com/gorhill/uBlock/commits/98464a56fe4fa2a28372018640d648a1f772ea36/meta/safariextz)是由另一名开发者 [Deathamns](https://github.com/Deathamns) [实现](https://github.com/gorhill/uBlock/commits/master/platform/safari?page=3)的。

在接管项目以后，他_自己_ 所做的_绝大部分_ 
工作只是[重新修改 uBlock 的外观](https://github.com/chrisaljoudi/uBlock/releases)而已。

所以称他为" uBlock 的原作者" 对那些真抓实干让 uBlock 有今日成就的人来说是一个不小的打击。

#### "Raymond Hill 离开了项目，大约一周后就又跑回来了"

证据：[这里](http://ubuntuforums.org/showthread.php?t=2284427)。

完全不对。

在我转移了**所有权**之后我_马上_ 又重新 fork 了项目，为的是能够在一个更安静的环境里继续工作，不必把全部时间花在回答 Github 里大量非我所意的 issue。

看看我 [commit 的历史](https://github.com/gorhill/uBlock/commits/master)就知道我从没停止 uBlock 的开发。而且就我个人而言，我最后也能够马上找出时间进行实际的代码开发解决[长期](https://github.com/gorhill/uBlock/issues/58)[遗留](https://github.com/chrisaljoudi/uBlock/issues/68)的 [issues](https://github.com/chrisaljoudi/uBlock/issues/308)，并带来新特性。具体参见[我的发布历史](https://github.com/gorhill/uBlock/releases)（0.9.3.0 以后的 fork 版本）。

#### uBlock Origin "更专注 chrome 版本的开发"

证据：[这里](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/reviews/722444/) [还有更多，我稍后添加]

完全不对。

我并不回避[开发 Firefox 用的代码](https://github.com/gorhill/uBlock/commits/master/platform/firefox)（包括重构有需要的代码）：
- [987a8d2b644ea445a0d64e78d7c2ab9c4d5da989](https://github.com/gorhill/uBlock/commit/987a8d2b644ea445a0d64e78d7c2ab9c4d5da989)
- [b084d796b50a4c5f930e5fbf9217a49322687c9e](https://github.com/gorhill/uBlock/commit/b084d796b50a4c5f930e5fbf9217a49322687c9e), [6470216530548cd3dfecdce7d9aa94816d10d863](https://github.com/gorhill/uBlock/commit/6470216530548cd3dfecdce7d9aa94816d10d863)
- [53fc1063f9281ebbe6d5c5c50ef6ba37bb22ffe9](https://github.com/gorhill/uBlock/commit/53fc1063f9281ebbe6d5c5c50ef6ba37bb22ffe9), [c285ace7d84115fdcac3e2b6009a481e4dc34b91](https://github.com/gorhill/uBlock/commit/c285ace7d84115fdcac3e2b6009a481e4dc34b91)
- [d41408ebbc8b14b77effaa40254a280c42390a3e](https://github.com/gorhill/uBlock/commit/d41408ebbc8b14b77effaa40254a280c42390a3e)
