[返回"动态过滤"页面](https://github.com/fang5566/uBlock/wiki/动态过滤)

***

动态的 `allow`/`block` 规则会覆盖静态过滤规则。
- Use `allow` to force requests to be allowed regardless of whether they would normally be blocked by static filtering.
    - Useful to fix sites broken by false positives in _EasyList_, _EasyPrivacy_ (or any other static filter lists).
- Use `block` to force requests to be blocked regardless of whether they would normally be allowed by static filtering.
    - Useful to block with 100% certainty, to bypass exception filters with which you may disagree in _EasyList_, _EasyPrivacy_ (or any other static filter lists).

动态过滤的单元格有一个处理优先级的逻辑：

本地规则会覆盖全局规则。
- 本地的 `example.com` 设置会覆盖全局的 `example.com` 设置。

指定第几方或域名 (party-specific) 的单元格会覆盖指定类型的单元格。
- `3rd-party` 会覆盖 `images`
- `example.com` 会覆盖 `images`

指定的域名越精确，优先级越高。
- `example.com` 会覆盖 `1rd-party scripts`
- `www.example.com` 会覆盖 `example.com`

既指定第几方又指定类型的单元格会覆盖仅指定第几方的单元格：
- `3rd-party frames` 会覆盖 `3rd-party`

所有具体的单元格都会覆盖`全部`这个单元格。本地的`全部`单元格会覆盖全局的`全部`单元格。

用户界面经过这样设计，优先级逻辑便很清晰地应用到日常使用当中。