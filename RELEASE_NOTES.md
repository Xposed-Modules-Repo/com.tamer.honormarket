## v1.4.13
versionCode 44

⚠ AI-generated module / 本模块由 AI 生成，代码未经人工长期审计，请自行评估风险。

## 更新内容 / What's new

- 底栏「发现」页签（16.1.12.303 由「抢鲜」更名）纳入既有屏蔽开关，可让底栏只剩
  「首页」「我的」。
  The "Discover" tab (renamed from Early-Access in 16.1.12.303) now matches the existing
  hide-tab switch, leaving Home + Mine only.
- 「我的」页 AppManage 合体卡适配：清理加速、安全检测可隐藏，新增「安装」「卸载」两个
  独立开关；卸载卡隐藏后自动补行距，布局不重叠。
  Mine-page app-manage card adapted: cleaner & security scan hide by resource id; new
  independent switches for the Install and Uninstall cards; the layout keeps its spacing
  when the Uninstall card is hidden.
- 与 v1.4.12 同签名，可直接覆盖安装。
  Same signing key as v1.4.12 — install over it directly.

## 本版取证范围 / What this version is verified for

- 真机（LDY-AN00，市场 16.1.12.303）：底栏仅「首页」「我的」（`tab dropped via R:
  name=发现,type=16`）；「我的」页四卡隐藏（`mine-hide clean_up_view/safety_check_view/
  install/uninstall`），更新卡保留；四开关全关后四卡恢复，部分隐藏组合无重叠。
  Verified on a real device (LDY-AN00, market 16.1.12.303): only Home/Mine tabs remain;
  all four mine-page cards hide with hit logs and come back when their switches are off;
  partial-hide layouts keep proper spacing.
