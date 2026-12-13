# EXAM-146 控制台 · Android

单文件控制台页面（终端 + 虚拟手机屏）被 Capacitor 装进 WebView 壳，由 GitHub Actions 出 debug APK。

- 壳：Capacitor 7（`mobile/`，webDir 指向 `../app`）
- 页面：构建时从线上拉取最新版本 → `app/index.html`（失败即中断，不会打空壳包）
- 产物：`exam146.apk`，同时挂到 GitHub Release，手机浏览器点开就能装

## 触发

推 `main` 或手动 `Actions → android-apk → Run workflow`。

## 本地复现

```bash
cd mobile && npm install && npx cap add android && npx cap sync android
cd android && ./gradlew assembleDebug      # 需 JDK 21 + Android SDK 35
```

## 已知边界

- debug 签名（`androiddebugkey`），装得上但不可上架；要正式包得自己做 keystore。
- 包内页面走 `https://localhost` 源，`http://127.0.0.1:8765` 那套 OAuth 中转在这版里不可用——
  安卓端只有 mock 四步演示；真实授权请用桌面网页版 + `oauth_relay.py`。

## 签名（重要）

`ci/debug.keystore` 是**固定**的 debug 签名，CI 每次构建前把它放到 `~/.android/debug.keystore`，
所以 build N 与 build N+1 是同一个签名，可以直接覆盖安装。

- alias：`androiddebugkey`，store/key 口令都是 `android`
- 第一次从「每构建一把新钥匙」的旧包升级会被系统拒绝（签名不一致），需要**卸载一次**再装
- 该 keystore 只适合自用/测试；要发布请换自己的 keystore，并且**不要**再提交进仓库
