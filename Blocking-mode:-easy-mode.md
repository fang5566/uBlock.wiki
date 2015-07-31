[返回 _Blocking mode_](https://github.com/gorhill/uBlock/wiki/Blocking-mode)

***

这是 uBlock Origin 的默认屏蔽模式。

这个模式大致和开启了多个过滤规则列表的 Adblock Plus 相类似。

_EasyList_ 和 _Peter Lowe’s Ad server list_ 负责屏蔽广告，_EasyPrivacy_ 则减少了隐私暴露。Some malware filter lists are selected by default. Also, uBlock Origin's own filter lists are selected as complement to the selected 3rd-party filter lists.

This mode is suitable for those who are concerned about reducing their privacy exposure, but yet still prefer an install-and-forget approach.

##### Characteristics

- Low likelihood of web pages being broken.
- Web pages should load somewhat faster compared to the [very easy mode](https://github.com/fang5566/uBlock/wiki/%E5%B1%8F%E8%94%BD%E6%A8%A1%E5%BC%8F%EF%BC%9A%E6%9E%81%E6%98%93%E6%A8%A1%E5%BC%8F).

##### How to enable this mode

_Settings_ pane:
- _I am an advanced user_: unchecked.

_3rd-party filters_ pane:
- All of uBlock origin's custom filter lists: checked
- _EasyList_: checked
- _Peter Lowe’s Ad server list_: checked
- _EasyPrivacy_: checked
- _Malware Domain List‎_: checked
- _Malware domains_: checked
- _All other filter lists_: unchecked

##### Tips

You can augment the blocking power in easy mode by merely enabling more filter lists. If you add more filter lists, keep in mind:
- the more filter lists one uses, the higher the probability of web page breakage.
- not all filter lists are of good quality:
   - some may cause too much web page breakage.
   - some may result in some network requests to unexpectedly become unblocked (example).

