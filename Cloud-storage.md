uBlock Origin 从 1.1.0.0 版本开始支持云存储特性。

uBlock Origin 对_云存储_ 的支持是通过浏览器的_同步_ 功能实现的，例如使用 [_Firefox 同步_](https://support.mozilla.org/1/firefox/43.0a1/Linux/en-US/prefs-weave)，或 [Chrome 浏览器的 Google 帐号](https://support.google.com/chrome/answer/165139)，通过你的浏览器在多个设备之间同步扩展的设置。

使用浏览器内建的同步功能意味着 uBlock Origin 不必自建远端服务器，只需使用浏览器指定的数据同步方案，前提是你已在浏览器里启用了这项功能。

对于 uBlock Origin，用户必须自行启用云存储支持，即在控制面板的_设置_ 版块勾选_"启用云存储支持"_ 选项。

一旦你启用了云存储支持，在控制面板对应的设置版块会出现一个新的用户界面，允许你从云存储导入或导出设置：

![截图](https://cloud.githubusercontent.com/assets/585534/9213128/5f29f5f2-405d-11e5-92a9-b2d9e8db3d42.png)

***

> **重要提示：**即使你已启用了云存储支持，**当且仅当**你的浏览器也启用了同步功能，它才可以使用，这是因为 uBlock 本身不会连接任何远端服务器，你的浏览器启用了同步功能以后才会这么做。

***

你的 uBlock Origin 设置很宝贵，为了避免你宝贵的本地数据或云端数据被浏览器自动同步时错误覆盖，uBlock Origin 选择的方案是除非**用户手动点击**，uBlock Origin _绝不会_ 自行导入或导出云储存的设置。

因此本质上 uBlock 同步功能实现方式就像是一个全局的剪贴板（利用云存储），设置可以在此被剪切和粘贴，并且只有你才可以决定何时导入和导出设置。

在支持云存储时 uBlock 设置的颗粒度是简单易懂的：一个控制面板的版块等于一个专门的云存储条目。这样才可以保证用户可以使用云存储同步指定版块，而不是所有版块。考虑到云存储会受到不同浏览器的限制，用户可以选择不将某个指定的版块设置保留在云端。

某个版块在导入和导出云储存里的数据时是严格在用户界面层面进行的，也就是说在你导入云存储里的数据时，它会像你自己输入数据那样填入该版块：有的版块你还得检查和应用这些导入的数据。

***

> **小提示：**如果你按住 <kbd>Shift</kbd> 键再点击_"从云存储中导入"_ 按钮，uBlock 会导入及_合并_当前版块的设置，正好与覆盖版块当前设置相对应。

***

如果导出设置到云存储时出现容量不足的情况，通常云存储提供商会拒绝此项操作，但云端数据不发生任何变化。我在使用基于 Chromium 的浏览器时观察到了这一点。

如果你没有浏览器提供的同步帐号，据我观察，云存储功能依然可以作为一个本地的剪贴板用来保存各版块的设置。虽然这有时候蛮方便的，但请避免将云存储代替 [uBlock Origin 的备份功能](https://github.com/fang5566/uBlock/wiki/%E6%8E%A7%E5%88%B6%E9%9D%A2%E6%9D%BF%E7%9A%84%22%E8%AE%BE%E7%BD%AE%22%E7%89%88%E5%9D%97#%E5%A4%87%E4%BB%BD%E5%92%8C%E6%81%A2%E5%A4%8D) 。建议你定期手动备份你的设置，尤其是在你有自己的静态规则、动态规则和白名单规则的情况下。

***

> **重要提示：**部分浏览器同步时允许使用加密短语，为的是为同步启用端到端的数据加密（例如[这里](https://support.google.com/chrome/answer/1181035)），强烈建议你此时使用该加密短语。

***

#### 提醒

云存储服务是由不同的浏览器提供的，因此有各自使用特点和使用限制，在这方面 uBlock 无法控制。

##### 基于 Chromium 的浏览器

- 有各种容量限制：例如 Chrome 的存储空间限制在 102,400 字节。
- 在一个时间单位里会限制操作的次数。
- 更多技术细节参见 [`chrome.storage` API](https://developer.chrome.com/extensions/storage#property-sync) 。

##### Firefox 浏览器

- I have observed that too large amount of per-pane data will cause a warning in the browser console (> 8K).
- A new installation of uBlock Origin will cause cloud storage data to be blanked.
    - See: <https://discourse.mozilla-community.org/t/how-to-sync-preferences-of-a-bootstrapped-extension-via-sync/3024>.
- There is not much doc about this for Firefox, so there might be undocumented limitations yet to be found.
- It appears Firefox for Android can't sync extensions settings (correct me if I am wrong).
- Other Firefox-related platform:
    - I have no clue whether this new feature will work for other brand of Firefox-based browsers.