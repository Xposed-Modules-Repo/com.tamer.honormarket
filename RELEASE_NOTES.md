## v1.4.14
versionCode 45

⚠ AI-generated module / 本模块由 AI 生成，代码未经人工长期审计，请自行评估风险。

## 更新内容 / What's new

- 适配荣耀应用市场 16.1.13.301：18 处锚点漂移重新挂载（「我的」页适配器、底栏交付回调、
  FrameInfoBO、我的/搜索推荐流、搜索结果广告、更新页发现卡、运营与桌面弹窗反混淆、
  更新提醒、消息中心红点），旧锚点保留兼容老版本市场。
  Adapted to market 16.1.13.301: 18 drifted anchors re-attached (mine-page adapter, tab
  delivery, FrameInfoBO, mine/search feeds, search-result ads, update-page card, de-obfuscated
  dialogs, update notify, msg-center red dot); legacy anchors kept for older markets.
- 消息中心未读抑制启用（真锚 `lp9`，历史错锚 `v56` 废弃），带命中日志便于取证；同一开关
  保留消息页页面级拦截的既有语义。
  Msg-center unread suppression enabled via the real `lp9` anchor (the old `v56` anchor was
  wrong and never fired), with hit logging; the same switch keeps its page-level message-page
  blocking semantics.
- 与 v1.4.13 同签名密钥，可直接覆盖安装。
  Same signing key as v1.4.13 — install over it directly.

## 本版取证范围 / What this version is verified for

- 真机（LDY-AN00，市场 16.1.13.301）：底栏仅「首页」「我的」；「我的」页仅余「应用更新」
  卡；搜索页无推荐流、结果首位无广告大卡；消息中心未读抑制命中
  （`msg-center unread suppressed (lp9#e)`）。
  Verified on a real device (LDY-AN00, market 16.1.13.301): Home/Mine-only tab strip; only the
  Updates card on the Mine page; no search feed and no first-position ad booth; msg-center
  unread suppression hit with log literal.