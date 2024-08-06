uBO 可屏蔽与隐私/安全有关的内容，但主要目的并不是完全替代反指纹跟踪工具，因此多年来，绝大多数与此有关的 issues、讨论和功能请求都被我拒绝了，理由是：这应该由单独的专用工具来处理：
- (08.2015) [Please add option to block sites from tracking battery status](https://github.com/gorhill/uBlock/issues/557)
- (12.2015) [Add plugin fingerprinting protection](https://github.com/gorhill/uBlock/issues/1037)
- (03.2016) [disable canvas fingerprinting in browser and console error in ublock](https://github.com/gorhill/uBlock/issues/1509)
- (05.2016) [Suggestion: Prevent AudioContext fingerprinting](https://github.com/gorhill/uBlock/issues/1647)
- (06.2016) [Suggestion: Canvas Defender](https://github.com/gorhill/uBlock/issues/1696)
- (10.2016) [Canvas - AudioContext - Battery API](https://github.com/gorhill/uBlock/issues/2003)
- (02.2017) [Disable media device fingerprinting](https://github.com/gorhill/uBlock/issues/2378)
- (02.2017) [Leverage Firefox's upcoming All-in-One Fingerprint resistance](https://github.com/gorhill/uBlock/issues/2381)
- (10.2017) [[Feature Request] Random OS Spoofing](https://github.com/gorhill/uBlock/issues/3168)
- (06.2018) [Option to block ETag tracking](https://github.com/uBlockOrigin/uBlock-issues/issues/104)
- (06.2020) [reduce fingerprint produced by uBlock Origin](https://github.com/uBlockOrigin/uBlock-issues/issues/1121)
- (09.2020) [Does uBlock Origin protect against Canvas Fingerprints?](https://github.com/uBlockOrigin/uBlock-issues/issues/1261)
- (12.2020) [Canvas Blocker - Browser Fingerprint Protection](https://github.com/uBlockOrigin/uBlock-issues/issues/1428)
- (05.2021) [More uBlock Options](https://github.com/uBlockOrigin/uBlock-issues/discussions/1752)
- (05.2024) [Allow removing `Accept-CH` response headers](https://github.com/uBlockOrigin/uBlock-issues/issues/3230)

因此没必要在 issue 跟踪器一遍又一遍创建重复的 issue，只需在已有的主题下继续讨论和分享观点就可以了，新开的主题会被标记为 `invalid` or `duplicate` 并关闭。

不过，经过多年来大量的请求以后，作为特例，最近 uBO 实现了以下 2个小脚本：
- (05.2023) [`spoof-css`](./Resources-Library#spoof-cssjs-) (related discussion: [Scriptlet to spoof CSS property value](https://github.com/uBlockOrigin/uBlock-issues/issues/2618) )
- (09.2023) [`prevent-canvas`](./Resources-Library#prevent-canvasjs-)