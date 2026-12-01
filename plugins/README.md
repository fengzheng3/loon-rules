# Loon Plugins

这里存放可导入 Loon 的插件文件（`.plugin` 或 `.lpx`）。

## 已有插件

| 文件 | 用途 | Raw 直链 |
| --- | --- | --- |
| `wechat-miniprogram-adblock.plugin` | 微信小程序去广告（汇总版，当前包含点点畅行/畅充） | <https://raw.githubusercontent.com/fengzheng3/loon-rules/main/plugins/wechat-miniprogram-adblock.plugin> |
| `diandian-changxing-adblock.plugin` | 点点畅行 / 畅充 小程序去广告（单应用版） | <https://raw.githubusercontent.com/fengzheng3/loon-rules/main/plugins/diandian-changxing-adblock.plugin> |

## 一键安装

- 微信小程序去广告插件：<https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Ffengzheng3%2Floon-rules%2Fmain%2Fplugins%2Fwechat-miniprogram-adblock.plugin>

## 命名建议

- `adblock-<app-name>.plugin`：去广告
- `rewrite-<app-name>.plugin`：重写
- `splash-<app-name>.plugin`：去开屏

每个插件文件内部的 `#!name`、`#!desc` 写清楚用途和适用 App。
