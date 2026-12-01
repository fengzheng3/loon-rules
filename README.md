# Loon Rules

个人 Loon 规则与插件仓库，按类型分类维护。

## 目录结构

```text
rules/
  adblock.list                    # 通用去广告规则
  wechat-miniprogram-adblock.list # 微信小程序去广告规则
  proxy.list                      # 自定义代理规则
  direct.list                     # 自定义直连规则
plugins/                          # Loon 插件（.plugin / .lpx）
```

## 使用方式

在 Loon 的「配置 → 规则 → 添加」中粘贴对应的 Raw 链接；插件在「配置 → 插件 → 添加插件」中粘贴 Raw 链接。

### 一键安装

- 微信小程序去广告插件（推荐）：<https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Ffengzheng3%2Floon-rules%2Fmain%2Fplugins%2Fwechat-miniprogram-adblock.plugin>
- 微信小程序去广告规则：<https://www.nsloon.com/openloon/import?rules=https%3A%2F%2Fraw.githubusercontent.com%2Ffengzheng3%2Floon-rules%2Fmain%2Frules%2Fwechat-miniprogram-adblock.list>

### Raw 链接

- 通用去广告：<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/rules/adblock.list>
- 微信小程序去广告：<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/rules/wechat-miniprogram-adblock.list>
- 自定义代理：<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/rules/proxy.list>
- 自定义直连：<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/rules/direct.list>
- 插件目录：[plugins/](https://github.com/fengzheng3/loon-rules/tree/main/plugins)

## 插件

- 微信小程序去广告（汇总版）：<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/plugins/wechat-miniprogram-adblock.plugin>
- 点点畅行 / 畅充 小程序去广告（单应用版）：<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/plugins/diandian-changxing-adblock.plugin>
