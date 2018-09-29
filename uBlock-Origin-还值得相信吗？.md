为了让 uBlock Origin 可靠地屏蔽网络请求，我帮它获取了 `privacy` 权限，此后有很多人问我 uBlock Origin 是否还可信。

首先，uBlock Origin 的开发是完全公开的，所有源代码及其每次变动都能在 Github 上找到。

其次，uBlock Origin 没有自己专门的服务器，不会“回传”你的浏览数据。所连接的只有 Github，但 Github 与 uBlock Origin 毫无关联。

再次，我无意利用 uBlock Origin 来赚钱，它起初是个人项目，也始终会是个人项目。所以 uBlock Origin 绝没有兴趣对你进行数据挖掘。

我觉得现在是时候向大家举例说明为什么获取 _较少_ 权限并**不能**保证它更可信。

#### Web Protector - Reliable Phishing Protection

Chrome 商店里有这么一个扩展：[Web Protector - Reliable Phishing Protection](https://chrome.google.com/webstore/detail/web-protector-reliable-ph/kfecnpmgnlnbmipaogfhoacoioifjgko)。

这个扩展获取的权限和 uBlock 的一样，除了少获取一个 `privacy` 权限。有些人倾向于认为它比 uBlock 更可信，因为 uBlock 会获取 `privacy` 权限。

但是 Web Protector 有自己的服务器，它会向服务器“回传”数据，而 uBlock 不会（本来就没有服务器）。

对于你访问的**每个**网页，你可以看到 Web Protector 会发送后台网络请求到 `webovernet.com`：

![c](https://cloud.githubusercontent.com/assets/585534/8253895/fe92dd8c-1661-11e5-9134-5c2b9159a57c.png)

***

上例只是为了说明这些权限 _本身_ 并不能反映事实真相，我们的评价标准还必须包括：

- 代码开发是否**完全**公开？
- 代码遵循何种许可协议？
- 是否有自己的服务器？
- 扩展会在后台发送何种网络请求？
    - uBlock Origin 的记录台允许你查看所有后台网络请求，包括扩展本身（例如更新过滤规则列表时连到 Github）的请求。
- 扩展是怎么通过自己来赚钱的？
    - 为了更好了解扩展的兴趣和你的兴趣是相近还是相左。
