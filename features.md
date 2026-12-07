# 功能

功能入口来自主窗口工具导航，关于与更新位于设置。参见 [工具导航](https://github.com/IZRINO/delta-auto-tools/blob/master/src/components/app/tool-nav.ts) 和 [设置页](https://github.com/IZRINO/delta-auto-tools/blob/master/src/components/app/settings-page.tsx)。

- **[摩斯密码识别](features--morse)** — 截屏摩斯解码器：截取 3 个区域，二值化，轮廓检测，解码摩斯为数字 0-9，自动输入 3 位结果，可选自动点击链
- **[指纹密码](features--fingerprint)** — 名条 OCR 认人，失败回退图库匹配，NCC 匹配后按序点击候选格
- **[计时器](features--timer)** — 多计时器面板，250ms tick 循环，倒计时/正计时，透明置顶叠加窗口，每卡片热键触发
- **[计数器](features--counter)** — 多计数器面板，运行态独立持久化（`counter_state.json`），透明叠加窗口，每卡片递增/重置热键
- **[连发器](features--rapidfire)** — 按住触发键自动化：每卡片抖动/间距/不追加策略，每 session 独立 OS worker 线程，透明叠加窗显示 ARMED/FIRING 状态
- **[识别触发](features--recognition)** — 快捷键、区域图像匹配、多区域识色三种识别来源，执行音频/按键/点击效果
- **[特勤处](features--special-ops)** — 多账号制作、军需处子弹兑换、限时商品检查和交易行购买
- **[实用小工具](features--practical-tools)** — 自动全自动与爆破下包进度
- **[息屏](features--privacy-screen)** — 独立 Win32 视觉遮罩，支持自定义图片和关闭热键
- **[攻略网站](features--strategy)** — 主窗口内嵌 WebView2，支持内置/自定义站点和自动刷新
- **[关于与更新](features--about)** — 关于面板（版本/许可证/依赖致谢）+ Tauri 官方更新器（检查/下载/安装 + 进度事件）
