我收到许多用户的反馈希望增加能将网站加为白名单的功能，也就是在特定的网站禁用 μBlock。

其实这项功能已经有了，就是那个巨大的电源按钮。点击这个按钮你可以将当前网站加入白名单，下次在你访问该网站时仍会记住你的选择。

![µBlock's popup](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/popup-1.png)

### 语法详细说明

所有的白名单规则都是根据网页的 URL 地址进行匹配。

从 0.8.2.0 版本开始，白名单规则的语法被分成三类：
- 普通语法
- 复杂语法
- 注释

普通语法是只使用主机名标识 (hostname label)，这表示只检查一条 URL 的主机名部分。在使用普通语法进行匹配时，白名单规则只会和一个页面主机名的最右侧部分进行比较，这时无法使用通配符。

复杂语法只表示那些至少有一个 `/` 出现的白名单规则，你也可以在复杂语法中使用通配符 `*`，这样使用起来更灵活。

注释是在规则的最前面加上 `#`，注释会自动被 μBlock 忽略。

如果白名单规则里面没有出现 `/`，或者白名单规则包含普通主机名不允许出现的字符，则这条规则会自动变成注释被 µBlock 忽略，这时你得先修复这条规则。

#### 普通的主机名

- `example.com`：针对所有 `example.com` 及其下级域名的网页，例如 `example.com`、`www.example.com`。
- `www.example.org`：针对所有 `www.example.org` 及其下级域名的网页，例如 `www.example.org`、`forums.www.example.org`，但不包括 `example.org`。
- `org`：将 `org` 这个顶级域名下的所有网页都加为白名单，例如 `example.org`、`wikipedia.org`。

#### 单个网页

- `http://www.twitch.tv/letofski`：仅仅将该网页加为白名单，也就是地址栏的 URL 必须**精确匹配** `http://www.twitch.tv/letofski` 才生效。

#### 网站的一部分

 - `http://www.twitch.tv/letofski*`：针对该网页以及以此打头的所有网页，也就是地址栏的 URL 必须严格以 `http://www.twitch.tv/letofski` **打头**。

#### 特殊情形

- `*reddit.com/r/privacy/*`

通配符可以放在任意位置，除了应用在白名单规则的主机名部分时不能放在主机名的末尾，并且要在主机名标识的边界位置。

#### Youtube 频道

- 先按 ["YouTube - whitelist channels in Adblock Plus"](https://greasyfork.org/en/scripts/4168-youtube-whitelist-channels-in-adblock-plus) 中的第一步到第四步操作
- 根据说明提取出作者名
- 一旦你有了作者名：
    - 打开 µBlock 控制面板的_白名单_标签页
    - 添加一行规则 `*youtube.com/*&user=[AUTHOR NAME]*`
    - 将 `[AUTHOR NAME]` 替换为你刚获得的作者名
    - 例如：`*youtube.com/*&user=jacksfilms*`

如何添加白名单的方法就是这样了。

### 其他细节

If you re-enable µBlock by clicking the whitelist button in the popup while a whitelist directive you handcrafted is in effect, your handcrafted whitelist directive will simply be commented out. This way you can bring it back to life if ever you un-whitelisted by mistake.