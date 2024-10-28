从 Google Chrome 127 版本开始，你会在 `chrome://extensions/` 页面看到一个关于 uBlock Origin (uBO) 的警告：

![a](https://github.com/user-attachments/assets/40c6c11f-aef5-4b97-ba2b-c63dc76f219e)

原因是 Chrome 即将弃用对 [Manifest v2 的支持](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline)，转而支持 [Manifest v3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)。

uBO 是一款 Manifest v2 扩展，因此 Google Chrome 浏览器有此警告。而 uBO 又没有 Manifest v3 版本的扩展，浏览器进而会建议你使用其他扩展替代：

![b](https://github.com/user-attachments/assets/2dc9d217-5c52-441a-b406-e29180707df8)

[uBO Lite (uBOL)](https://github.com/uBlockOrigin/uBOL-home) 是 uBO 的简化版，意在尽最大努力将 uBO 所使用的过滤规则列表转换为适合 Manifest-v3 的方式，并专注于保证它的可靠性和效率与 2014 年 6 月首次发布的 uBO 一致。

然而，在 Manifest v3 环境中关注可靠性和效率就意味着不得不放弃 Manifest v3 框架内无法实现的功能之外的许多功能。

请查阅 [uBOL 官方 FAQ页面](https://github.com/uBlockOrigin/uBOL-home/wiki/Frequently-asked-questions-(FAQ))，了解更多关于 UBOL 对比 uBO 的详细信息。

Manifest v2 uBO 不会自动被 Manifest v3 uBOL 取代。uBOL 和 uBO 有很大的不同，并不会悄悄取代 uBO -- 你得根据自己的优先权明确选择哪个扩展来替代 uBO。

最终 uBOL 是否能替代 uBO 取决于你，这个选择要由你来做出。

### uBO 还会继续开发吗？

是的，还有其他浏览器没放弃 Manifest v2 呢，比如 [Firefox](https://blog.mozilla.org/addons/2024/03/13/manifest-v3-manifest-v2-march-2024-update/)。