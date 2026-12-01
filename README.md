# Loon Rules

个人 Loon 插件仓库。目前只维护一个插件：

## 微信小程序去广告

- 适用：点点畅行 / 畅充等微信小程序
- 功能：移除弹窗、Banner、悬浮、插屏、激励视频和“外部合作”广告，不影响扫码充电、订单、余额等功能

### 一键安装

在 iPhone 的 Safari 中点击：

<https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Ffengzheng3%2Floon-rules%2Fmain%2Fplugins%2Fwechat-miniprogram-adblock.plugin>

对应的 `loon://` Scheme：

```text
loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Ffengzheng3%2Floon-rules%2Fmain%2Fplugins%2Fwechat-miniprogram-adblock.plugin
```

### 插件文件

<https://raw.githubusercontent.com/fengzheng3/loon-rules/main/plugins/wechat-miniprogram-adblock.plugin>

### 已知限制

- 已屏蔽 `page.m.shanhu188.com` / `ads.shanhu188.com` 等 shanhu188 广告聚合插件请求（`wechatAggregationPlugin`、`klmngAd`、adplus 上报等）。
- 首页自带的“广告退款”快捷入口以及点击后弹出的“请选择广告客服电话拨打”电话弹窗，是小程序自身页面里的静态 UI，不是网络广告；Loon 只能改网络请求，不能隐藏这类页面元素。若需要去掉它，需要修改小程序包或从页面入口避开。
