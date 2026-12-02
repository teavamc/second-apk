# Second APK

临时公开分发，方便手机绕过 MIUI 系统下载器安装。

- `second-1.8.0.apk`：versionCode 9 / 1.8，内置应用内 APK 下载器
- `second-1.9.0-alpha.apk`：versionCode 10 / 1.9.0，Compose 原生壳
- `second-1.9.1.apk`：versionCode 11 / 1.9.1，应用内 APK 下载器 + 文件选择器
- `second-1.9.2.apk`：versionCode 12 / 1.9.2，下载器改为前台协程，绕开 MIUI JobScheduler
- `second-1.9.3.apk`：versionCode 13 / 1.9.3，下载完成比对版本号，同版本提示已是最新
- `second-1.9.4.apk`：versionCode 14 / 1.9.4，下载强制 HTTP/1.1 + 3 次重试，修 Connection reset
- `second-1.9.5.apk`：versionCode 15 / 1.9.5，HttpURLConnection 下载 + AppLog 本地/DSH 附件日志
- `second-1.9.6.apk`：versionCode 16 / 1.9.6，AppLog 上传补 Origin/Referer/CSRF

均使用同一发布签名，可直接覆盖安装。安装完成后建议删除本仓库。
