从 Google Chrome 127 版本开始，你会在 `chrome://extensions/` 页面看到一个关于 uBlock Origin (uBO) 的警告：

![a](https://github.com/user-attachments/assets/40c6c11f-aef5-4b97-ba2b-c63dc76f219e)

原因是 Chrome 即将弃用对 [Manifest v2 的支持](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline) ，转而支持[Manifest v3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)。

uBO 是一款 Manifest v2 扩展，因此 Google Chrome 浏览器有此警告。而 uBO 又没有 Manifest v3 版本的扩展，浏览器进而会建议你使用其他扩展替代：

![b](https://github.com/user-attachments/assets/2dc9d217-5c52-441a-b406-e29180707df8)

[uBO Lite (uBOL)](https://github.com/uBlockOrigin/uBOL-home) 是 uBO 的简化版，旨在尽最大努力将 uBO 所使用的过滤规则列表转换为适合 Manifest-v3 的方式，并专注于保证它的可靠性和效率与 2014 年 6 月首次发布的 uBO 一致。

However the focus on reliability and efficiency in a Manifest v3 environment meant having to sacrifice many features beyond those not possible within a Manifest v3 framework.

See the [official uBOL FAQ webpage](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ)) for more details about how uBOL compares to uBO.

Manifest v2 uBO will not be automatically replaced by Manifest v3 uBOL. uBOL is too different from uBO for it to silently replace uBO -- you will have to explicitly make a choice as to which extension should replace uBO according to your own prerogatives.

Ultimately whether uBOL is an acceptable alternative to uBO is up to you, it's not a choice that will be made for you.

### Will development of uBO continue?

Yes, there are other browsers which are not deprecating Manifest v2.