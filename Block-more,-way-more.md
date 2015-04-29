uBlock 支持解析和执行 hosts 文件。例如，uBlock 默认会开启 [Peter Lowe’s Ad server](http://pgl.yoyo.org/) 列表，该列表包含 2,400 多条广告服务器的主机名。

不过 uBlock 默认并没有开启一份有意思的 hosts 文件列表：[hpHosts ad/tracking servers](http://hosts-file.net/) 列表。这份列表包含 20,000 多条与广告服务器、跟踪服务器和其他烦人内容有关的主机名。

![hpHosts](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/wiki-hphosts.png)

这份列表我已经用了几天了，很少发现有什么问题，比如很多网站意外"受损"情况。

我不肯刚安装就默认开启该列表是因为我还不清楚它是否会"破坏"网页，不过如果你想试试看，把这 20,000 多条广告服务器添加上去肯定对你有帮助。下面是我通过[基准测试](/fang5566/uBlock/wiki/参考基准测试)对开启 **hpHosts ad/tracking servers** 前后进行比较的结果（记住以下数值表示**未**屏蔽内容的数量，所以数值越低越好）。

开启 hpHosts ad/tracking servers **之前**：

> - 网域：**219** / 220
> - 主机：347 / 564
> - 脚本：558 / 832
> - 出站 cookie：36 / 158
> - 网络请求：2,329 / 4,864

开启 hpHosts ad/tracking servers **之后**（初始设置）：

> - 网域：**243** / 244
> - 主机：393 / 612
> - 脚本：596 / 871
> - 出站 cookie：48 / 175
> - 网络请求：2,513 / 5,099

参考一下 Adblock Plus 开启 _EasyList_、_EasyPrivacy_ 和 Malware protection 后的结果（关闭"可接受广告"）：

> - 网域：**250** / 251
> - 主机：401 / 619
> - 脚本：613 / 894
> - 出站 cookie：45 / 183
> - 网络请求：2,505 / 5,106

Eventually, if more users try the **hpHosts ad/tracking servers** list, and report any and all issues with it, we can create the appropriate exception filters to prevent web page breakages, and then it might become feasible to enable it out of the box.

For instance, the recent [hacking of Reuters through the Taboola content delivery network](https://medium.com/@FredericJacobs/the-reuters-compromise-by-the-syrian-electronic-army-6bf570e1a85b) would have left you unaffected if you were using this list, as **hpHosts ad/tracking servers** does contain the hostname `cdn.taboola.com`, which is from where the compromised javascript file was downloaded.

So if you wish to help in making it possible to enable this list out of the box, try it, and report any breakage (after verifying the same breakage doesn't occur when the list is disabled) in [issue #17](https://github.com/gorhill/uBlock/issues/17).