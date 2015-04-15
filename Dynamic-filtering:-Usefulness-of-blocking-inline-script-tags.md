<p align="center"><img src="https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/dynamic-filtering-6.png" /><br><sup>只屏蔽当前站点的内联脚本标签。</sup></p>

### 例 1

URL：<http://www.wetteronline.de/wetter>

这个页面嵌入的广告 CSS 样式使用了 `data:` URI 作为 `background-image` 的值，而且 CSS 选择符里的 ID 也是随机生成的（参见[原讨论主题](https://adblockplus.org/forum/viewtopic.php?f=2&t=25452)）。 所有 Adblock Plus 的过滤规则都无法对付这种情况。

其实只要屏蔽该页面的**内联 `<script>` 标签**就可以干掉广告， 这可能是因为随机 ID 是通过内联脚本生成的。这样做可能会一并屏蔽了其他有用的内容，但相信这么做是值得的。

### 例 2

URL：<http://www.vox.com/>

If you are using a blocker with _EasyPrivacy_, the above site, bent of having a 3rd-party track your activity on the site, will have all its hyperlinks disabled. Click on a link and nothing happens.

Disabling inline `script` tags will restore hyperlink functionality, though at the cost of the site layout being somewhat untidy. Other than this, the articles on the site can be read just fine with inline `script` tags disabled, though I did notice that in some articles some pictures didn't display.

To some users, this workaround is more acceptable than having to completely disable µBlock.