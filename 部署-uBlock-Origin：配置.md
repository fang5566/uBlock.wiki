uBO 支持通过中央策略进行配置，请参见以下管理员浏览器文档：

- Chromium：["Configuring Apps and Extensions by Policy"](https://www.chromium.org/administrators/configuring-policy-for-extensions)
- Firefox：["Managed storage manifests"](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_manifests#Managed_storage_manifests)

以下设置说明仅适用于 uBO 1.33.0 及更高版本。

## userSettings

`userSettings` 属性用于设置各个[用户设置](./控制面板的“设置”版块)的值。

数组中的每一项都由一对名称-值的字符串组成。每个名称的字符串都必须是一个已支持的用户设置项，每个值的字符串都必须正确配置为一个已支持的值。

每个有效的项都用于在启动阶段覆盖对应的默认用户设置。

例如：

    {
        "userSettings": [
            [ "contextMenuEnabled", "false" ],
            [ "dynamicFilteringEnabled", "false" ]
        ]
    }

## advancedSettings

`advancedSettings` 属性用于设置各个[高级设置](./高级设置)的值。

数组中的每一项都由一对名称-值的字符串组成。每个名称的字符串都必须是一个已支持的高级设置项，每个值的字符串都必须正确对应一个已支持的值。

每个有效的项目都用于覆盖对应的默认用户设置，并且是只读的，即用户无法更改。

例如：

{
         "advancedSettings": [ 
             [ "disableWebAssembly", "true" ] 
         ] 
}

## disableDashboard

设置为 `true` 可禁止访问 uBO 的控制面板。

## disabledPopupPanelParts

由字符串组成的数组，每个字符串都对应禁止显示的弹出界面的一部分。目前支持的几部分名称如下：

- `globalStats`：禁止访问 _“自安装后已拦截”_ 的统计信息。
- `basicTools`：禁止访问[基础工具](./快速指南：弹出界面#工具)。
- `extraTools`：禁止访问[基于站点的开关](./快速指南：弹出界面#基于站点的开关)。
- `overviewPane`：禁止访问[概要面板](./快速指南：弹出界面#概要面板)。

## toOverwrite

`toOverwrite` 分支里的属性将完全代替对应的本地设置。目前支持以下几种属性：

### filters

`filters` 属性是一个字符串数组，每行的文本都表示 [_“自定义静态规则”_ 版块](./Dashboard:-My-filters) 的内容。

### filterLists

`filterLists` 属性是一个字符串数组，每个字符串都是一个令牌，用于识别默认启用的规则列表。要启用一个自带的规则列表，就要基于 [`assets.json`](https://github.com/gorhill/uBlock/blob/master/assets/assets.json) 的内容使用该令牌识别对应的列表。对于外部列表，即不在 `assets.json` 出现的列表，令牌就是列表的 URL。

如果想让 _“自定义静态规则“_ 版块里的规则默认启用，请确认使用 `user-filters` 这个令牌。

作为参考，以下数组对应的是 uBO 默认启用的规则列表：

    [
      "user-filters",
      "ublock-filters",
      "ublock-badware",
      "ublock-privacy",
      "ublock-abuse",
      "ublock-unbreak",
      "easylist",
      "easyprivacy",
      "urlhaus-1",
      "plowe-0"
    ]

此外，根据当前语言，uBO 会启用一个或多个区域性规则列表。

### trustedSiteDirectives

`trustedSiteDirectives` 属性是一个字符串数组，每个字符串都必须是一个有效的受信任站点，用于指示 uBO 在该站点禁止生效。

这里所有的地址都将完全代替本地的受信任站点地址，包括内置的地址。

关于如何创建有效的受信任站点，请参见文档：[“如何标记为受信任站点”](./如何标记为受信任站点)

## toAdd

`toAdd` 分支里的属性会附在现有的本地设置后面。目前支持以下几种属性：

### trustedSiteDirectives

`trustedSiteDirectives` 属性是一个字符串数组，每个字符串都必须对应一个有效的受信任站点，用于指示 uBO 在该站点禁止生效。

这里所有的地址都将附在本地地址后面。

关于如何创建有效的受信任站点，请参见文档：[“如何标记为受信任站点”](./如何标记为受信任站点)

