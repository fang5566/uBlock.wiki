[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/%E5%8A%A8%E6%80%81%E8%BF%87%E6%BB%A4)

***

下图显示的是动态过滤面板 ([只针对高级用户开启](https://github.com/fang5566/uBlock/wiki/%E9%AB%98%E7%BA%A7%E7%94%A8%E6%88%B7%E7%89%B9%E6%80%A7)):

![figure 1](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-01.png)

***

#### 注意

_静态过滤_ 是指存在于过滤规则列表中的过滤规则，例如使用 _EasyList_、_EasyPrivacy_、hpHosts 等等。_动态过滤_ 则是好比防火墙规则那样的过滤规则。

***

**第一列**是动态过滤的对象：

![figure 2](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-02.png)

如你所见，你可以按照对象类型或主机名的源地址创建动态过滤规则。

每个条目的颜色可以用来判断所有请求是被屏蔽（红色），被允许（绿色），还是部分屏蔽部分允许（黄色）。

加粗的是域名，域名可以看作是主机名，但主机名不能看成是域名，因为 uBlock 所认可的域名必须来自 [Mozilla Public Suffix 列表](https://publicsuffix.org/)。

**第二列**是**_全局_** 的动态过滤规则，所有在这列出现的过滤规则在_任何_ 网站的任何位置均可生效：

![figure 3](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-03.png)

**第三列**是**_本地_** 的动态过滤规则，所有在这列出现的过滤规则只在_当前_ 网站生效：

![figure 4](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-04.png)

第三列的单元格总体显示有多少请求被屏蔽或允许：

- `-` or `+`：分别有 1-9 条网络请求被屏蔽或允许
- `--` or `++`：分别有 10-99 条网络请求被屏蔽或允许
- `---` or `+++`：分别有 100 或更多网络请求被屏蔽或允许
- 空白单元格：该主机名没有任何网络请求被屏蔽或允许

所以动态过滤规则既有**全局**的规则，也有**本地**的规则。

出于对安全性和隐私的保护，默认所有网页的第三方帧框架都被屏蔽： 

![figure 5](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-05.png)

***

#### 注意

**_Dynamic filtering_ overrides _static filtering_**. This means a _block_ dynamic rule will override any existing _allow_ static filters. This means you can block with 100% certainty using dynamic filtering rules. Similarly, an _allow_ dynamic filtering rule will override any existing _block_ static filters, i.e. you can allow with 100% certainty with dynamic filtering (useful to un-break sites broken by some static filters).

***

All embedded 3rd-party frames were blocked on the page. Good. However it appears there was an embedded Youtube video in the article:

![figure 6](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-06.png)

If you want to block all 3rd-party frames by default, except for embedded Youtube videos on that particular site, two solutions.

##### First solution

Create a local  _noop_ rule for 3rd-party frames:

![figure 7](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-07.png)

It works, the embedded Youtube video can now be played.

However the above rule would result in all 3rd-party frames on the site to be unblocked. Not so good.

##### Second solution

Create a local _noop_ rule for `youtube.com`:

![figure 8](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-08.png)

This will prevent dynamic filtering rules to apply to anything from `youtube.com`, but only on that site.

***

#### Important

Remember that _noop_ rules bypass **only** broader dynamic filtering rules, static filtering is left completely intact, which means you won't see ads in the embedded Youtube videos.

***

What if you want to block 3rd-party frames everywhere by default, but want whatever embedded Youtube video to not be blocked by default on any site?

It is just a matter of creating a global _noop_ rule for `youtube.com`:

![figure 9](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-09.png)

Which means: do not apply any dynamically filtering rule to `youtube.com` by default (i.e. everywhere).

***

#### Important

**_Local_ dynamic filtering rules override _global_ ones.**

In other words: **More specific dynamic filtering rules override less specific ones.** For example, dynamic filtering rules for `youtube.com` (specific) override dynamic filtering rules for `3rd-party frames` (generic).

***

We covered the _block_ and _noop_ dynamic filtering rules. What about the _allow_ rule?

The dynamic filtering _allow_ rule is most useful to un-break sites broken by some static filters.

[Someone found out](https://twitter.com/r3volution11/status/549584186320117760) Boldchat site was broken when using µBlock:

![figure 10](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-10.png)

The content of the dynamic filtering pane makes it clear that there is a static filter somewhere blocking network requests to `boldchat.com`. Turned out there was static filter `boldchat.com` in _"Peter Lowe's Ad Server"_ list.

Using a local  _allow_ dynamic filtering rule fixes the breakage:

![figure 11](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/df-qg-11.png)

It is easier for a user to point-and-click for a quick fix then to actually craft an exception static filter like `@@||boldchat.com$~third-party` and force a reload of all static filters (big memory churning).

<sup>[Another example](https://www.youtube.com/watch?v=8bzB6tESynM) of un-breaking a site.</sup>
***

#### Important

Typically, use only narrow _allow_ dynamic filtering rules to un-break sites. As these _allow_ rules override any static filtering, this means if you use a too broad _allow_ dynamic filtering rule you could start to allow in ads/trackers/annoyances.

***

All dynamic rules are temporary by default: Click the padlock if you want to persist the ruleset for a specific web site.
- The padlock will be visible **if and only if** there is at least one temporary rule in the pane
- This is really the optimal way to use dynamic filtering, as using this feature is often a matter of trial and error
- This prevents ruleset pollution: your ruleset will be only those which you will have explicitly persisted
- If you <kbd>Ctrl</kbd>-click to set/unset a rule, it will be immediately persisted (<kbd>command ⌘</kbd>-click on Mac)

***
More: [Take control of your privacy in your own hands](https://github.com/gorhill/uBlock/issues/433#issuecomment-68488686) (will move this here eventually, I need a break)