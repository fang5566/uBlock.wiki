µBlock 支持大部分的 [Adblock Plus 过滤规则语法](https://adblockplus.org/zh_CN/filter-cheatsheet)，只是一些很特殊的应用场合不支持，但 μBlock 对 ABP 的过滤规则语法进行了扩充，增加了一些自己的语法。

### 不支持的语法		

`document`：

这个选项不再支持的原因是它是用来完全禁用 μBlock，但 μBlock 本身完全应该由用户自己根据意愿来禁用（通过[白名单](https://github.com/fang5566/uBlock/wiki/How-to-whitelist-a-web-site)），而不是让外部规则列表来替他们做决定。

### 扩充的语法

下面是 µBlock 针对 Adblock Plus 增加的语法。

#### 网络规则

`important`：

这个 `important` 选项的作用是忽略所有_例外_规则（`@@` 打头的过滤规则）。

这个选项只适用于屏蔽请求的网络规则，允许你百分之百屏蔽特定的网络请求。

例如：`||google-analytics.com^$important,third-party` 会屏蔽所有发送到 `google-analytics.com` 的网络请求，无视任何已有的_例外_ 规则。再比如： `||twitter.com^$important,third-party` 等等。

`inline-script`：

专门用来屏蔽主页面里面内联的 script 标签，例如：`||example.com^$inline-script`。

#### 修饰规则

**基于实体的修饰规则**：是指那些只在特定的 _实体_(Entity) 生效的规则。

所谓_实体_的定义是一个正式的域名，其公用后缀 (Public Suffix) 部分用通配符来代替。

例如：`google.*`  会对所有类似的 Google 域名生效，像是 `google.com`、`google.com.br`、`google.ca`、`google.co.uk` 等域名。再比如：`facebook.*` 会对所有类似的 Facebook 域名生效，像是 `facebook.com`、`facebook.net`。
