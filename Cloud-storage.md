uBlock Origin 从 1.1.0.0 版本开始支持云存储特性。

uBlock Origin 对_云存储_的支持是通过浏览器的_同步_功能实现的，例如使用[_Firefox 同步_](https://support.mozilla.org/1/firefox/43.0a1/Linux/en-US/prefs-weave)，或[Chrome 浏览器的 Google 帐号](https://support.google.com/chrome/answer/165139)，通过你的浏览器在多个设备之间同步扩展的设置。

使用浏览器内建的同步功能意味着 uBlock Origin 不必自建远端服务器，只需使用浏览器指定的数据同步方案，前提是你已在浏览器里启用了这项功能。

对于 uBlock Origin，用户必须自行启用云存储支持，即在控制面板的_设置_版块勾选_"启用云存储支持"_ 选项。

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

> **Tip:** if you hold the <kbd>Shift</kbd> key when clicking the _"Import from cloud storage"_ button, uBlock will import and _merge_ with the current pane settings (as opposed to overwriting the pane current settings).

***

If ever an export operation causes the cloud storage capacity limit to be reached, typically the cloud storage providers will refuse the operation, and the data on the cloud storage will be left unchanged. This is what I have observed with Chromium-based browsers.

If you do not have a syncing account with your browser vendor, I have observed that the cloud storage feature can still be used as a local clipboard to save a pane settings. Might be convenient sometimes, but please do not use cloud storage as a replacement for [uBlock Origin's backup feature](https://github.com/gorhill/uBlock/wiki/Dashboard:-Settings#backuprestore-section). It is recommended you back up your settings regularly, this is especially true for those who have extensive custom static filters, custom rules, whitelist directives.

***

> **Important:** Some browsers offer the ability to use a passphrase for their sync feature, in order to enable end-to-end encryption of the data stored for sync purpose ([example](https://support.google.com/chrome/answer/1181035)). It is strongly suggested to make use of such passphrase.

***

#### Caveats

Cloud storage services offered by specific browser vendors have their own limitations and quirks -- and this is out of control of uBlock.

##### Chromium-based browsers

- Various size limits: for example, on Chrome storage space limit is 102,400 bytes.
- Various limits on the number of operations per unit of time.
- See [`chrome.storage` API](https://developer.chrome.com/extensions/storage#property-sync) for more technical details.

##### Firefox browsers

- I have observed that too large amount of per-pane data will cause a warning in the browser console (> 8K).
- A new installation of uBlock Origin will cause cloud storage data to be blanked.
    - See: <https://discourse.mozilla-community.org/t/how-to-sync-preferences-of-a-bootstrapped-extension-via-sync/3024>.
- There is not much doc about this for Firefox, so there might be undocumented limitations yet to be found.
- It appears Firefox for Android can't sync extensions settings (correct me if I am wrong).
- Other Firefox-related platform:
    - I have no clue whether this new feature will work for other brand of Firefox-based browsers.