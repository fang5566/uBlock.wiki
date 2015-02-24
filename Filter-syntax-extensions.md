µBlock 支持大部分的 [Adblock Plus 过滤规则语法](https://adblockplus.org/zh_CN/filter-cheatsheet)。对于一些很特殊的应用场合 μBlock 不计划支持，相反它对 ABP 的过滤规则语法进行了扩充，增加了一些自己的语法。

### 不支持的语法		

`document`：

Not supported. The purpose of the `document` option is to disable µBlock completely. The reason it is not supported is to be sure that users explicitly disable µBlock themselves if they wish (through [whitelisting](https://github.com/gorhill/uBlock/wiki/How-to-whitelist-a-web-site)), not having some external filter list decide for them.

### 扩充的语法

下面是 µBlock 针对 Adblock Plus 增加的语法。

#### 网络规则

`important`：

The filter option `important` means to ignore all _exception_ filters (those prefixed with `@@`).

It applies only to net _block_ filters. The `important` option will allow you to block with 100% certainty specific net requests.

Example: `||google-analytics.com^$important,third-party` will block all net requests to `google-analytics.com`, disregarding any existing network _exception_ filters. Another example: `||twitter.com^$important,third-party`. Etc.

`inline-script`：

专门用来屏蔽主页面里面内联的 script 标签，例如：`||example.com^$inline-script`。

#### 修饰规则

**Entity-based cosmetic filters:** Filters which are to be applied to a specific _entity_.

An _entity_ is defined as follow: a formal domain name with the Public Suffix part replaced by a wildcard.

Examples: `google.*`  will apply to all similar Google domain names: `google.com`, `google.com.br`, `google.ca`, `google.co.uk`, etc. Another example: `facebook.*` will apply to all similar Facebook domain names: `facebook.com`, `facebook.net`.
