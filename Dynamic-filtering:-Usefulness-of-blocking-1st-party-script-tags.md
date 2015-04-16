<p align="center"><img src="https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/dynamic-filtering-5.png" /><br><sup>只屏蔽当前站点的第一方脚本。</sup></p>

### 例 1

URL：<http://www.eltiempo.com/>

就像有位用户在 Chrome 应用店反映的那样，在开启 _EasyPrivacy_ 的情况下，该站点的所有链接均无法正常打开。这类问题变得日益普遍，越来越多网站不惜采取各种手段跟踪你以便进行数据挖掘，如果你的浏览器禁止它们下载和执行 javascript 代码，它们就不让网站正常工作。

这时动态过滤就派上用场了，只要屏蔽第一方脚本就可以解除网页对链接的访问限制。虽然代价可能是网页部分受损，比如无法评论，但如果你只是想阅读文章，网页还是可以正常显示，而且打开速度还会大幅提升呢。