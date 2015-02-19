Collection of questions which have been asked, along with the answer I provided, or I would have provided.

#### 能用来屏蔽 Youtube 的广告吗？

If there are filters to block Youtube ads in EasyList, then yes, it will block Youtube ads.

#### 无法屏蔽 Google 搜索的广告

If you have EasyList enabled, µBlock will block ads in Google Search results.

If you feed µBlock with an invalid cosmetic filter in the _"My filters"_ pane in the dashboard, this will break cosmetic filtering, and a symptom of this is that ads will not be blocked in Google Search results.

#### 有考虑推出 Firefox 的稳定版吗？

有。

#### µBlock 和 µTorrent 有关系吗？

没关系。

#### 规则列表多久更新一次？

Currently, after four days a filter list is deemed "obsolete".

#### 怎么才能显示 google 的文字广告？

You can create a whitelist directive *only* for Google Search page. For example, in my case it would be:

    www.google.ca/search*

In your case, just replace `google.ca` with whatever is your Google search domain name.

Whitelist directives are those appearing in the _Whitelist_ tab in µBlock's dashboard, and which serves to disable µBlock completely.

#### 貌似网页只剩下文字了

You probably have a bad filter entry in your _"My filters"_ pane in the dashboard. You will have to find it and remove it. For examples, filter entries which look like:

    http:
    /

Will cause that exact problem.

#### 我担心它不稳定，我要等 1.0 版本出来再用吗？

µBlock is considered stable. The version number is just a convenience to differentiate one release from another one. It doesn't have any more meaning than this.

#### YouTube 规则的选项类似 ABP（或是 Facebook 规则的选项类似 ABP）

These filter lists do not come with a Creative Common license, thus µBlock is not shipping with these lists. But you can add them manually as custom filter lists. You can find URLs to various external lists on this pahe: [Filter lists from around the web](https://github.com/gorhill/uBlock/wiki/Filter-lists-from-around-the-web).
