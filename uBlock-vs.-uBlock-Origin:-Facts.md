[文章完善中]

#### uBlock 才是主分支，uBlock Origin 只是修复了些 bug

证据：[太多了...]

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
| [修改用户界面](https://github.com/chrisaljoudi/uBlock/releases/tag/0.9.3.5) | |
| [去除字体图标](https://github.com/chrisaljoudi/uBlock/issues/1181) | |
| [~~基于站点的开关~~](https://github.com/chrisaljoudi/uBlock/issues/1306) | |
| [~~严格屏蔽~~](https://github.com/chrisaljoudi/uBlock/issues/1306) | |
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

#### "uBlock Origin is more efficient than uBlock" or "uBlock is more efficient than uBlock Origin"

证据：[I see this once in a while]

Nonsense.

What makes uBlock efficient is the core filtering engine, which is composed of many parts. The filtering engine was mature at the time of the fork, and aside [some refactoring in uBlock Origin](https://github.com/gorhill/uBlock/commit/2234933b82d1c17af42ba574b6515937c7515029#diff-522a16ddeed280252d7c3a351261b441) to fix [issue #58](https://github.com/gorhill/uBlock/issues/58) and [issue #59](https://github.com/gorhill/uBlock/issues/59), the core filtering engine is essentially the same in both branches, i.e. virtually same performance.

- [uBlock: `static-net-filtering.js`](https://github.com/chrisaljoudi/uBlock/commits/master/src/js/static-net-filtering.js) vs [uBlock Origin `static-net-filtering.js`](https://github.com/gorhill/uBlock/commits/master/src/js/static-net-filtering.js)
- [uBlock: `cosmetic-filtering.js`](https://github.com/chrisaljoudi/uBlock/commits/master/src/js/cosmetic-filtering.js) vs [uBlock Origin `cosmetic-filtering.js`](https://github.com/gorhill/uBlock/commits/master/src/js/cosmetic-filtering.js)
- [uBlock: `contentscript-end.js`](https://github.com/chrisaljoudi/uBlock/commits/master/src/js/contentscript-end.js) vs [uBlock Origin `contentscript-end.js`](https://github.com/gorhill/uBlock/commits/master/src/js/contentscript-end.js)

#### Chris Aljoudi 是 "uBlock 的原作者"

证据：[这里](https://twitter.com/thenickde/status/614503721590898688)。

完全不对。

[Chris Aljoudi](https://github.com/chrisaljoudi) was [one of the lesser contributors](https://github.com/gorhill/uBlock/graphs/contributors) when he was handed over **maintainership** on April 1st:

![a](https://cloud.githubusercontent.com/assets/585534/8421391/cbd59f96-1e9b-11e5-886d-278a00a32792.png)

Before being handed over **maintainership**, he was taking care to further develop the Safari port of uBlock, which was first [brought entirely](https://github.com/gorhill/uBlock/commits/master/platform/safari?page=3) to [life originally](https://github.com/gorhill/uBlock/commits/98464a56fe4fa2a28372018640d648a1f772ea36/meta/safariextz) by another developer, [Deathamns](https://github.com/Deathamns).

Since being handed over the project, his _own_ uBlock work has _mostly_ consisted of [re-skinning uBlock](https://github.com/chrisaljoudi/uBlock/releases).

So to call him the "creator of uBlock" is a quite low blow to those who actually did all the real hard work to make uBlock what it is today.

#### "Raymond Hill 离开了项目，大约一周后就又跑回来了"

证据：[这里](http://ubuntuforums.org/showthread.php?t=2284427)。

完全不对。

I handed over **maintainership**, upon which I _immediately_ created a fork of my own project so that I could continue to work in a more quiet environment -- as my own time had become dedicated to answer spurious issues on GitHub.

See my [commit history](https://github.com/gorhill/uBlock/commits/master): at no point did I stop working on uBlock. And as far as I am concerned, this worked, as I finally could immediately find the time to do actual code and work to finally resolve [long](https://github.com/gorhill/uBlock/issues/58) [standing](https://github.com/chrisaljoudi/uBlock/issues/68) [issues](https://github.com/chrisaljoudi/uBlock/issues/308), while bringing in new features. See [release history](https://github.com/gorhill/uBlock/releases) for details (the fork occurred right before 0.9.3.0).

#### uBlock Origin "更专注 chrome 版本的开发"

证据：[这里](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/reviews/722444/) [还有更多，我稍后添加]

完全不对。

I don't shy away at [working on the Firefox code base](https://github.com/gorhill/uBlock/commits/master/platform/firefox) (including refactoring where needed):
- [987a8d2b644ea445a0d64e78d7c2ab9c4d5da989](https://github.com/gorhill/uBlock/commit/987a8d2b644ea445a0d64e78d7c2ab9c4d5da989)
- [b084d796b50a4c5f930e5fbf9217a49322687c9e](https://github.com/gorhill/uBlock/commit/b084d796b50a4c5f930e5fbf9217a49322687c9e), [6470216530548cd3dfecdce7d9aa94816d10d863](https://github.com/gorhill/uBlock/commit/6470216530548cd3dfecdce7d9aa94816d10d863)
- [53fc1063f9281ebbe6d5c5c50ef6ba37bb22ffe9](https://github.com/gorhill/uBlock/commit/53fc1063f9281ebbe6d5c5c50ef6ba37bb22ffe9), [c285ace7d84115fdcac3e2b6009a481e4dc34b91](https://github.com/gorhill/uBlock/commit/c285ace7d84115fdcac3e2b6009a481e4dc34b91)
- [d41408ebbc8b14b77effaa40254a280c42390a3e](https://github.com/gorhill/uBlock/commit/d41408ebbc8b14b77effaa40254a280c42390a3e)
