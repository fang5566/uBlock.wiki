我收到许多用户的反馈希望增加能将网站加为白名单的功能，也就是在特定的网站禁用 μBlock。

其实这项功能已经有了，就是那个巨大的电源按钮。点击这个按钮你可以将当前网站加入白名单，下次在你访问该网站时仍会记住你的选择。

![µBlock's popup](https://raw.githubusercontent.com/gorhill/uBlock/master/doc/img/popup-1.png)

### 语法详细说明

所有的白名单规则都是根据网页的 URL 地址进行匹配。

从 0.8.2.0 版本开始，白名单规则的语法被分成三类：
- 普通语法
- 复杂语法
- 注释

普通语法是只使用主机名标识，这表示只检查一条 URL 的主机名部分。在使用普通语法进行匹配时，白名单规则只会和一个页面主机名的最右侧部分进行比较，这时无法使用通配符。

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

Wildcards can be used at any position. However, when a wildcard is used within the hostname portion of a directive, it cannot be at the end of the hostname, and also must be at the boundary of a hostname label.

#### Youtube 频道

- Follow step 1 to 4 in ["YouTube - whitelist channels in Adblock Plus"](https://greasyfork.org/en/scripts/4168-youtube-whitelist-channels-in-adblock-plus)
- Extract the author's name as directed
- Once you have the author's name:
    - Go to the _Whitelist_ tab in µBlock's dashboard
    - Add the line `*youtube.com/*&user=[AUTHOR NAME]*`
    - Replace `[AUTHOR NAME]` with the author name you extracted earlier
    - Example: `*youtube.com/*&user=jacksfilms*`

That's all.

### 其他细节

If you re-enable µBlock by clicking the whitelist button in the popup while a whitelist directive you handcrafted is in effect, your handcrafted whitelist directive will simply be commented out. This way you can bring it back to life if ever you un-whitelisted by mistake.