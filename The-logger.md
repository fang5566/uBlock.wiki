uBlock Origin 附带了一个记录台，用户可以在此查看 uBlock 对网络请求和 DOM 元素所进行的操作、它们是否被屏蔽或允许，以及与之相匹配的过滤规则。这个记录台是_统一_ 的，意味着它会显示 uBlock 里所发生的_一切_。

你可以选择使用记录台来查看、理解、诊断和修复 uBlock 的各项功能。

点击 uBlock Origin 弹出界面中的_列表_ 图标即可进入网络请求记录台：

![图 1](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/popup-1c-1.png)

网络请求记录台会在新标签页中（即整合到自己的窗口当中）打开：

![图 2](https://cloud.githubusercontent.com/assets/585534/8034785/0cb141bc-0db9-11e5-9365-1e45ccc50263.png)

请注意 uBlock 的记录台是一个前视型记录台，它只记录打开以后才出现的请求。

从运行效率的角度出发，当且仅当 uBlock 打开了记录台，它才会记录日志。否则 uBlock 不会消耗任何 CPU 或内存资源。

***

### 组成部分

#### 页面选择菜单

![图 3](https://cloud.githubusercontent.com/assets/585534/8034873/fc489536-0db9-11e5-86ab-fb013ed91181.png)

上图中的下拉菜单是用来显示与某个特定页面有关的日志记录条目，同时隐藏所有无关页面的条目。如果你选择_全部_ 这项，所有日志记录条目又会重新显示出来。

请注意上图名为 "Behind the scene" 的菜单项：选中这项允许你查看后台的网络请求，后台请求是指那些不属于下拉菜单中指定标签页的请求，在表格第二列中用带 / 的''眼睛''表示。[关于后台请求的更多信息请查看这里](https://github.com/fang5566/uBlock/wiki/%E5%90%8E%E5%8F%B0%E7%BD%91%E7%BB%9C%E8%AF%B7%E6%B1%82)。

#### 重新载入

![图 4](https://cloud.githubusercontent.com/assets/585534/8035141/f5e4cc80-0dbb-11e5-9bb4-03a33c647c2f.png)

The big reload button aside the page selector is to force a reload of the content of the selected page. This button is enabled only for when a specific page is selected.

#### 展开

![图 5](https://cloud.githubusercontent.com/assets/585534/8035192/663e6932-0dbc-11e5-9df6-dd3143495bf8.png)

By default log entries in the logger are collapsed so as to take no more than one line. Some log entries however might be truncated as a result. This button is to force all those entries with truncated extraneous information to be fully visible.

#### 去除记录条目

![图 6](https://cloud.githubusercontent.com/assets/585534/8035264/fc8f467c-0dbc-11e5-8832-a2baf889af23.png)

The logger is _unified_, i.e. it display all network requests from all tabs at once. If you close a tab for which there are entries in the logger, these entries will be marked as _void_, i.e. a bold `X` will appear in the second column of these entries, to indicate the tab for these entries does not exist anymore.

The `X` button in the toolbar allows you to remove those void entries from the logger.

#### 清除

![图 7](https://cloud.githubusercontent.com/assets/585534/8035480/1735ce04-0dbf-11e5-91f4-d20be43af4a9.png)

点击图标后将清空记录台并删除所有条目。

#### 过滤

![图 8](https://cloud.githubusercontent.com/assets/585534/8035538/66077c8a-0dbf-11e5-9a1a-f2c6204ebbf7.png)

你可以在记录台使用表达式过滤显示日志记录条目。所有不匹配过滤表达式的日志条目都会被隐藏起来不显示。下面介绍一下过滤表达式所用的语法：

- 输入 `foo` 只显示包含 `foo` 字符串的条目。
- 输入 `|foo` 只显示包含以 `foo` 打头的字符串的条目。
    - 提示：使用 `|--` 则只显示被屏蔽的条目（`--` 大多数情况下都可以正常使用，有时会出现错误的匹配条目）。
- 输入 `foo|` 只显示包含以 `foo` 结尾的字符串的条目。
- 输入 `|foo|` 只显示精确匹配 `foo` 字符串的条目。
- 在任意表达式前面加上 `!` 表示与该表达式相反的意思。
    - `!foo` 表示只显示不包含 `foo` 字符串的条目。
    - `!|--` 表示只显示**没**被屏蔽的条目。
- 如果有一条以上过滤表达式出现，则默认表达式之间在逻辑上是_并且_ 的意思。
- 你也可以在多条表达式之间表示_或者_ 的意思：
    - `css || image` 表示显示精确匹配 `css` 或 `image` 的条目。
    - `xhr || other |http:` 表示显示精确匹配 `xhr` 或者 `other`，并且还要以 `http:` 打头的条目。
    - `!css || image` 表示显示不精确匹配 `css` 或 `images` 的条目（实际上等同于 `!css !image`）。
    - 警告：对于表示_或者_ 的表达式，(`!`) 这个操作符只表示与整个 _或者_ 表达式最后结果相反的意思。
- 如要显示后台请求，可以使用 `bts` 这个特殊的关键字，更严格的还可以使用 `|bts`。

请看下面一些例子：

- `!|-- facebook`：只显示包含 `facebook` 字符串的非屏蔽条目。
- `|xhr google`：只显示包含 `google` 字符串的 `XMLHttpRequest` 类型条目。
- `!|image !|css`：只显示既不是 `image` 类型，也不是 `css` 类型的条目。

#### 最大条目数

![图 9](https://cloud.githubusercontent.com/assets/585534/8035568/aecf93d0-0dbf-11e5-8435-75960644c0c9.png)

上面的数字是网络请求记录台所允许记录的最大条目数。一旦超过最大值，底部最早生成的记录会被清除，把空间腾给最上方新增的记录。

这么做有助于避免记录台打开时间过长而占用大量内存。通常最近的记录是最受关注的。如果未设置该值，则最多支持显示 5,000 条记录。

#### 打开特定页面的弹出界面

![图 10](https://cloud.githubusercontent.com/assets/585534/8037059/aa2717f4-0dc9-11e5-991e-e6381ef3400c.png)

You can access the popup UI of a specific tab by clicking the second cell in a log entry.

This will cause all entries in the logger which are unrelated to the currently opened popup to be dimmed.

#### 过滤工具

![图 11](https://cloud.githubusercontent.com/assets/585534/8037213/8bac33f8-0dca-11e5-8610-010d0f9ed030.png)

Clicking on the 4th cell of a log entry will give you access to the filtering tools dialog (modal), from where you can easily create dynamic URL filtering rules or just standard static filters, and launch the element picker.

##### 动态 URL 过滤

![图 12](https://cloud.githubusercontent.com/assets/585534/8037337/31bf8a2e-0dcb-11e5-8a23-aef78f943727.png)

Point-and-click to create dynamic URL filtering rules. These rules are temporary by default, you need to click the padlock if you want them to be permanent. Useful to find out which network requests need to be blocked or allowed on a page in order, to fix a broken page, or to further block more useless resources from a page.

See [_"Overview of uBlock's network filtering engine: details"_](https://github.com/gorhill/uBlock/wiki/Overview-of-uBlock's-network-filtering-engine:-details) for more details about where dynamic URL filtering fits in the overall filtering engine.

##### 静态过滤

![图 13](https://cloud.githubusercontent.com/assets/585534/8037377/6ed2d4d4-0dcb-11e5-826c-e5109f72b86b.png)

This dialog will assist you in creating static filters compatible with [ABP filter syntax](https://adblockplus.org/filter-cheatsheet). Note that creating static filters incur a significant overhead relative to dynamic URL filtering rules.

See [_"Overview of uBlock's network filtering engine: details"_](https://github.com/gorhill/uBlock/wiki/Overview-of-uBlock's-network-filtering-engine:-details) for more details about where static filtering fits in the overall filtering engine.
