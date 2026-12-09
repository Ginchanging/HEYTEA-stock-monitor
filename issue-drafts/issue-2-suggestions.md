标题：优化建议：请求频率、本地安全加固与可维护性

---

你好，下面是读代码时整理的一些优化建议，按优先级排列，仅供参考。以下内容均为阅读代码得出，没有实际运行验证。

### 一、请求频率

- **最低间隔 1 秒偏激进**：界面提供 1s 预设（[static/index.html#L109](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/static/index.html#L109)），后端也允许 1 秒（[app.py#L63](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/app.py#L63)），而每次检查都会拉取门店的完整菜单。README 里也提到"请勿高频请求"，建议最低改为 10–15 秒，并去掉 1s / 5s 预设。
- **没有全局限速**：每个任务各自限制 4 个并发（[monitor_engine.py#L393](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/monitor_engine.py#L393)），Android 的任务轮询不限并发（[MonitorEngine.java#L578-L585](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/src/com/heytea/monitor/MonitorEngine.java#L578-L585)）。多个任务叠加时总请求量没有上限，建议在客户端层加一个全局限速（例如每秒最多 2 次）。
- **同一门店会被重复请求**：多个任务监控同一家门店时各自请求。可以给门店菜单加几秒的短缓存，并合并同时发出的相同请求。
- **菜单缓存只增不减**：内存中的 `_static_menus`、`_static_locks`（[heytea_client.py#L140-L141](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/heytea_client.py#L140-L141)）和磁盘上的 `static_menu_cache/` 都没有上限，Java 版也一样。菜单更新后 URL 会变，长期运行会持续增长。建议只保留最近使用的约 50 份，并定期清理磁盘旧文件。
- **临时网络错误不重试**（[heytea_client.py#L155-L158](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/heytea_client.py#L155-L158)）：超时或连接失败直接计为一次错误。可以对这类错误和 5xx 重试 1–2 次并加随机抖动，403 / 429 不重试。

### 二、本地安全加固

- **`/api/shutdown` 没有校验**（[app.py#L287](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/app.py#L287)），`/api/scan/stop`、`/api/tasks/{id}/check` 同理。服务虽然只监听 127.0.0.1，但理论上用户浏览的其他网页可以发出简单 POST 请求触发它们；另外服务没有校验 Host 头，存在 DNS rebinding 的可能。建议加上 `TrustedHostMiddleware(allowed_hosts=["127.0.0.1", "localhost"])`，并由启动器生成一个随机 token，所有写操作都需要携带。
- **Android WebView**（[MainActivity.java#L61-L62](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/src/com/heytea/monitor/MainActivity.java#L61-L62)、[#L72](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/src/com/heytea/monitor/MainActivity.java#L72)）：开启了 `setAllowFileAccessFromFileURLs(true)`，并且没有重写 `shouldOverrideUrlLoading`，页面跳转会在应用内打开，新页面仍可调用 `AndroidBridge`。建议改用 `WebViewAssetLoader` 加载本地页面、关闭文件访问，非本地链接交给外部浏览器打开。
- **签名密码有默认值**（[build_apk.py#L19](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/build_apk.py#L19)）：默认密码写在公开仓库里，建议改为必须由环境变量提供，缺失时直接报错。

### 三、Android

- `MonitorService.onStartCommand` 在没有活跃任务时直接 `stopSelf()`，没有先调用 `startForeground()`（[MonitorService.java#L106-L111](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/src/com/heytea/monitor/MonitorService.java#L106-L111)）。服务由 `startForegroundService` 启动时，部分系统版本上可能报错，建议总是先 `startForeground()` 再停止。
- 清单里声明了 `WAKE_LOCK`，但代码中没有使用。息屏深度休眠时 `Thread.sleep` 的计时会暂停，轮询可能被推迟。可以删掉这个权限，或者长间隔改用 `AlarmManager` / WorkManager。
- 动态菜单用 `optBoolean("is_enable")` 解析（[HeyteaApiClient.java#L506](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/src/com/heytea/monitor/HeyteaApiClient.java#L506)）。如果接口返回 `1/0`，所有商品都会被判为售罄。同一文件的商品详情（[#L629](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/src/com/heytea/monitor/HeyteaApiClient.java#L629)）已经兼容整数，建议这里也兼容。
- `build_apk.py` 只能在 Windows 上运行（`aapt2.exe`、`cmd /c`），而且 build-tools / platform 版本按字符串排序（[#L27](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/build_apk.py#L27)、[#L34](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/build_apk.py#L34)），`"9.0.0"` 会排在 `"35.0.0"` 前面。建议支持跨平台并按数值比较版本，或者迁移到 Gradle。
- 以后 targetSdk 升到 35 以上时，`dataSync` 类型的前台服务每 24 小时最多只能运行 6 小时，升级时需要留意。

### 四、可维护性

- **同一套逻辑有两份实现**：`monitor_engine.py` ↔ `MonitorEngine.java`、`heytea_client.py` ↔ `HeyteaApiClient.java`，前端 `static/` ↔ `android/assets/www/`。两边已经开始不一致，例如 Python 版解析了图片、简介、商品标签、门店经纬度，Java 版没有。
  - Android 版 `app.js` 已经有 `backend` 抽象层（AndroidBridge 和 fetch 二选一），`app.py` 也已经把它挂载在 `/mobile`，可以考虑只保留这一份前端。
  - 可以把匹配规则和状态转换写成 JSON 测试用例，Python 和 Java 共用同一组用例，保证两边行为一致。
- **版本号分散**在 `app.py`（两处）、`AndroidManifest.xml`、`build_apk.py`，建议统一来源。
- **没有测试和 CI**：建议加 `pytest`（覆盖 `match_menu_items`、`normalize_keywords` 和 `_poll_once` 的状态转换，用假客户端）、`ruff` 和 GitHub Actions。
- **依赖版本**：`requirements.txt` 只有下限，FastAPI / Starlette 发大版本时可能直接启动失败，建议加上限或提供 lock 文件；Windows 启动脚本建议使用 venv，而不是装进全局 Python。
- **可能同时开出两个实例**：默认端口被占时 launcher 会换端口启动（[launcher.py#L47](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/launcher.py#L47)），但下次启动只检查默认端口（[#L121](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/launcher.py#L121)），可能有两个实例同时写 `tasks.json`。可以把实际端口写入 `data/server.port`，或使用锁文件。
- **扫描大城市时界面会卡**：前端每收到一条 `scan_result`，都会对全部结果重新排序并整表重绘（[android/assets/www/app.js#L1050-L1060](https://github.com/luozhj53/HeyTeaMonitor/blob/43aa7c23b527bddaa0507d2e17f7c9e3ce57f480/android/assets/www/app.js#L1050-L1060)，桌面版同理），门店多时会明显变慢，可以用 `requestAnimationFrame` 合并刷新。

---

感谢开源这个项目！

---
_Generated by [Claude Code](https://claude.ai/code)_
