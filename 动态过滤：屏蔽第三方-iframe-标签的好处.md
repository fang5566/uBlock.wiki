[返回 _屏蔽模式_ 页面](https://github.com/fang5566/uBlock/wiki/屏蔽模式)

***

<p align="center"><img src="https://cloud.githubusercontent.com/assets/585534/9136321/b78c227e-3ce3-11e5-9949-76e87e7e87e8.png" /><br><sup>所有网站默认屏蔽第三方 &lt;iframe&gt; 标签。</sup></p>

### 恶意域名保护

被攻击盗用 (Compromised) 的网站常常会使用 `iframe` 标签作为恶意代码 -- 使用第三方来源的 `<iframe>` 将渗透代码工具包注入到用户计算机是一种相当普遍的技术：

- [_"'Expert' hackers used 11 0-days to infect Windows, iOS, and Android users"_](https://arstechnica.com/information-technology/2021/03/expert-hackers-used-11-zerodays-to-infect-windows-ios-and-android-users/)
- [_"Malvertiser abused WebKit zero-day to redirect iOS & macOS users to shady sites"_](https://www.zdnet.com/article/malvertiser-abused-webkit-zero-day-to-redirect-ios-macos-users-to-shady-sites/)
- [_"Webkit zero-day exploit besieges Mac and iOS users with malvertising redirects"_](https://arstechnica.com/information-technology/2019/09/webkit-zeroday-exploit-besieges-mac-and-ios-users-with-malvertising-redirects/)
- [_"Kovter Group malvertising campaign exposes millions to potential ad fraud malware infections"_](https://www.proofpoint.com/us/threat-insight/post/kovter-group-malvertising-campaign-exposes-millions-potential-ad-fraud-malware)
- [_"Massive AdGholas Malvertising Campaigns Use Steganography and File Whitelisting to Hide in Plain Sight"_](https://www.proofpoint.com/us/threat-insight/post/massive-adgholas-malvertising-campaigns-use-steganography-and-file-whitelisting-to-hide-in-plain-sight)
- [_"Prince of pop trash PerezHilton pwned, visitors hit with cryptxxx"_](http://www.theregister.co.uk/2016/05/10/pop_prince_perezhilton_pwned_pours_cryptxxx/)
- [_"CBS-affiliated Television Stations Expose Visitors to Angler Exploit Kit"_](https://blog.malwarebytes.org/threat-analysis/2016/05/cbs-affiliated-television-stations-expose-visitors-to-angler-exploit-kit/)
- [_"Big-name sites hit by rash of malicious ads spreading crypto ransomware"_](http://arstechnica.com/security/2016/03/big-name-sites-hit-by-rash-of-malicious-ads-spreading-crypto-ransomware/)
- [_"Massive Admedia/Adverting iFrame Infection"_](https://blog.sucuri.net/2016/02/massive-admedia-iframe-javascript-infection.html?utm_campaign=Massive%20Admedia%20Adverting%20iFrame%20Infection%20blogpost&utm_medium=social&utm_source=twitter)
- [_"MSN Home Page Drops More Malware Via Malvertising"_](https://blog.malwarebytes.org/malvertising-2/2016/01/msn-home-page-drops-more-malware-via-malvertising/)
- [_"Malvertising Hits DailyMotion, Serves Up Angler EK"_](https://blog.malwarebytes.org/malvertising-2/2015/12/malvertising-hits-dailymotion-serves-up-angler-ek/)
- [_"Angler Exploit Kit Blasts Daily Mail Visitors Via Malvertising"_](https://blog.malwarebytes.org/malvertising-2/2015/10/angler-exploit-kit-blasts-daily-mail-visitors-via-malvertising/)
- [_"Malware With Your News? Forbes Website Victim of Malvertising Attack"_](https://www.fireeye.com/blog/threat-research/2015/09/malvertising_attack.html)
- [_"Malvertising Hits Online Dating Site PlentyOfFish"_](https://blog.malwarebytes.org/malvertising-2/2015/08/malvertising-hits-online-dating-site-plentyoffish/)
- [_"Firefox exploit found in the wild"_](https://blog.mozilla.org/security/2015/08/06/firefox-exploit-found-in-the-wild/)
- [_"Advert Strikes Out Via Copycat Gaming Site"_](https://blog.malwarebytes.org/malvertising-2/2015/07/advert-strikes-out-via-copycat-gaming-site/)
- [_"Celebrity chef Jamie Oliver’s website hacked, redirects to exploit kit"_](https://blog.malwarebytes.org/exploits-2/2015/02/celebrity-chef-jamie-olivers-website-hacked-redirects-to-exploit-kit/)
- [_"Malicious advertisements served via Yahoo"_](http://blog.fox-it.com/2014/01/03/malicious-advertisements-served-via-yahoo/)
- [_"jQuery.com Confirms Website Compromise"_](http://www.riskiq.com/blog/business/post/jquerycom-confirms-website-compromise)
- [_"Democracy in Hong Kong Under Attack"_](http://www.volexity.com/blog/?p=33)
- [_"Yet another case of malvertising on The Pirate Bay"_](https://blog.malwarebytes.org/exploits-2/2014/09/malvertising-on-the-pirate-bay/)
- [_"Hackers compromise official PHP website, infect visitors with malware"_](http://arstechnica.com/security/2013/10/hackers-compromise-official-php-website-infect-visitors-with-malware/).
- [_"Feds Are Suspects in New Malware That Attacks Tor Anonymity"_](http://www.wired.com/2013/08/freedom-hosting/)
- [_"willysy.com Mass Injection ongoing, over 8 million infected pages, targets osCommerce sites"_](http://blog.armorize.com/2011/07/willysycom-mass-injection-ongoing.html)
- 诸如此类问题。

<p align="center"><img src="https://cloud.githubusercontent.com/assets/585534/9136475/d8ba8bf6-3ce4-11e5-807c-5346e33c971a.png" /><br><sub>volexity.com 的 <a href="http://www.volexity.com/blog/?p=33">"Compromised Pro-Democratic Hong Kong Websites"</a> 博文。</sub><br><sup>uBlock Origin 会显示一个提醒帮助用户屏蔽第三方 &lt;iframe&gt; 标签。</sup></p>

**只要默认屏蔽第三方 `<iframe>` 就可以阻止被渗透。**

屏蔽第三方脚本通常效果会更好，这样恶意代码一开始就会被阻止执行。但考虑到部分用户难以容忍网页受损，默认屏蔽（所有网站）第三方 `<iframe>` 标签其实是最好的解决办法了。

最后，如果一个网站因为正常的第三方 `<iframe>` 被屏蔽而无法工作，你也只要一键点击就可以单独解除屏蔽：

<p align="center"><img src="https://cloud.githubusercontent.com/assets/585534/9136522/4455038c-3ce5-11e5-9e91-e8843f15c143.png" /><br><sup>所有站点默认屏蔽第三方 &lt;iframe&gt; 标签，<br><b>除了针对</b>当前站点（这里是指 github.com）<b>使用一条 `noop` 规则</b>。</sup></p>

但在此例中最好是能找出实际是哪条特定主机名需要用到 iframe 标签，然后只针对该主机名创建一条*本地* `noop` 规则，而不是放行整个网站所有第三方 `iframe` 标签。不过这个方法更适合那些高级用户使用。

### 跟踪保护

还记得 ProPublica 网站的 [_"Meet the Online Tracking Device That is Virtually Impossible to Block"_](http://www.propublica.org/article/meet-the-online-tracking-device-that-is-virtually-impossible-to-block) 这篇文章吗？

标题显然是夸张的说法，跟踪行为是可以屏蔽的。

`addthis.com` 这段特殊的 javascript 代码是通过藏在第三方 `iframe` 里执行来试图随时跟踪 (fingerprint) 你的浏览器。

不同于 Adblock Plus 在其[博客](https://adblockplus.org/blog/adblock-plus-and-the-canvas-fingerprinting-threat)以及一些[媒体](http://news.yahoo.com/adblock-plus-stop-canvas-fingerprinting-unstoppable-browser-tracking-191541979.html)宣称的那样，事实上使用 _EasyPrivacy_ **无法**避免 AddThis 跟踪你的浏览器，关于这点我已多次验证，而且在 2014 年 10 月 9 日又验证了一次：

在你访问 <http://www.ibtimes.com/> 时，以下 `<iframe>` 会被动态创建：

    <iframe id="_atssh478" title="AddThis utility frame" src="//ct1.addthis.com/static/r07/sh175.html#iit=1412897324950&amp;tmr=load%3D1412897319899%26core%3D1412897320635%26main%3D1412897324941%26ifr%3D1412897324955&amp;cb=0&amp;cdn=1&amp;chr=UTF-8&amp;kw=headline%20news%2Cdaily%20news%2Cbreaking%20news%2Cbusiness%20news%2Cpolitical%20news%2Csports%20news%2Ccurrent%20news%2Ceurope%20news%2Cworld%20news%2Casian%20news%2Ccomputer%20news%2Cairline%20news%2Cbanking%20news%2Cconsumer%20news%2Chealth%20news&amp;ab=-&amp;dh=www.ibtimes.com&amp;dr=&amp;du=http%3A%2F%2Fwww.ibtimes.com%2F&amp;dt=International%20Business%20Times%20-%20International%20Business%20News%2C%20Financial%20News%2C%20Market%20News%2C%20Politics%2C%20Forex%2C%20Commodities&amp;dbg=0&amp;md=0&amp;cap=tc%3D0%26ab%3D0&amp;inst=1&amp;vcl=1&amp;jsl=143585&amp;prod=undefined&amp;lng=en-GB&amp;ogt=title&amp;pc=flw%2Ctbx&amp;pub=ra-4fd117ff2700b0d1&amp;ssl=0&amp;sid=54371a28bc1109db&amp;srpl=1&amp;srcs=1&amp;srd=1&amp;srf=1&amp;srx=1&amp;ver=300&amp;xck=0&amp;xtr=0&amp;og=title%3DAmerican%2520Horror%2520Story&amp;aa=0&amp;csi=undefined&amp;rev=6.2&amp;ct=1&amp;xld=1&amp;xd=1" style="height: 1px; width: 1px; position: absolute; z-index: 100000; border: 0px; left: 0px; top: 0px;"></iframe>

这段代码会触发跟踪行为并将结果报告给 AddThis 的服务器：

- **所请求的 URL：** `http://ct1.addthis.com/static/r07/sh175.html`
- **Cookie：** `uid=54371180c23c9d63; __atuvc=1%7C41; uit=1; km_ai=543717496fd011.83307994`
- **主机：** `ct1.addthis.com`
- **Referer：** `http://www.ibtimes.com/`

上述结果是从开启了 _EasyList_ 和 _EasyPrivacy_ 的 Adblock Plus 那里测得的。请注意一旦你设置浏览器阻止第三方 cookie 和站点数据，连同跟踪信息在内的所有 cookies header 都会被自动阻挡，这说明你的隐私受到保护是因为你阻止了第三方 cookie，而不是开启了 ABP + _EasyPrivacy_。

所以屏蔽第三方 `<iframe>` 标签可以保护你避免被 AddThis 及其他第三方网站跟踪以进行数据挖掘（同时屏蔽第三方 `<script>` 标签效果会更好）。

一旦屏蔽了第三方 `<iframe>` 标签，你就不必为了选择退出某些功能而[征询它们](http://www.addthis.com/privacy/opt-out)，哪怕这些功能你一开始就没打算选择加入。（再说"选择退出"本来就是一个笑话，参见 [_"The web never forgets"_ (PDF)](https://securehomes.esat.kuleuven.be/~gacar/persistent/the_web_never_forgets.pdf) 里的 6.2 这段）

在任何情况下，别忘了一个长期固定分配的 IP 地址也会变成跟踪的对象，所以屏蔽第三方 `<iframe>` 标签对阻止跟踪行为大有帮助（屏蔽第三方 `<script>` 标签更有效，但更可能导致页面受损）。