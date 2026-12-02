Release v1.4.12（versionCode 43）

⚠ AI-generated module / 本模块由 AI 生成，代码未经人工长期审计，请自行评估风险。

## 更新内容 / What's new

- 适配荣耀应用市场 16.1.12.303：全部钩子按新版 APK 逐项复核，漂移的重新挂载，旧锚点
  保留兼容老版本市场。变化集中在「我的」/搜索发现页/详情页推荐流、首页搜索框滚动热词、
  运营与桌面卡片弹窗、顶部推送和配置中继。
  Adapted to Honor App Market 16.1.12.303: every hook re-checked against the new APK,
  drifted anchors re-attached, legacy anchors kept for older market versions.
- 个性化广告弹窗：市场删除了旧弹窗类，模块改在 UMP 决策入口拦截，同意弹窗不再出现。
  Personalized-ads dialog: the market removed the old class; the module now blocks at the
  UMP decision entry so the consent dialog no longer shows.
- 与 v1.4.11 同签名，可直接覆盖安装。
  Same signing key as v1.4.11 — install over it directly.

## 本版取证范围 / What this version is verified for

- 真机（LDY-AN00，市场 16.1.12.303）逐项驱动：滚动热词开/关双向、我的/搜索/详情页
  推荐流、搜索首位广告展位、个性化广告弹窗、设置页开关写入与实时生效，均有命中日志。
- 运营活动弹窗、桌面卡片弹窗、推送横幅本次未触发（服务端未推 / 设备无待更新应用），
  只确认钩子已装配；开屏广告未下发素材。若仍出现，请带 LSPosed 日志（过滤
  `HonorMarketTamer`）反馈。
  Verified on a real device with hit logs: rolling hot-words both ways, mine/search/detail
  feeds, the first search-result ad booth, the personalized-ads dialog and the settings
  write→live chain. Promo dialog, widget dialog and push banner were not triggered this
  round (no server push / no updatable apps); their hooks are armed only. Report with your
  LSPosed log if any still appear.
