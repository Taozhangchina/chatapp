# 公共聊天室 Android 工程（GitHub Actions 自动编译 APK）

本项目使用 Android WebView 原生壳。GitHub Actions 会在推送代码或手动触发时自动编译 Debug APK。

## 先配置聊天服务器地址（必须）

打开 `app/src/main/java/com/example/publicchat/MainActivity.java`，找到：

```java
private static final String SERVER_URL = "http://10.0.2.2:3000";
```

替换成已部署的 HTTPS 聊天服务器地址，例如：

```java
private static final String SERVER_URL = "https://你的聊天服务器.onrender.com";
```

`10.0.2.2` 仅适用于 Android 模拟器访问开发电脑；普通手机安装 APK 后不能用这个地址。

## 上传 GitHub 并自动生成 APK

1. 解压这个 ZIP。
2. 在 GitHub 新建一个空仓库。
3. 把解压后的全部文件（包括隐藏的 `.github` 文件夹）上传到仓库根目录。
4. 推送到 `main` 或 `master` 分支后，Actions 自动开始编译。
5. 打开仓库的 **Actions** 页面，进入最新的 **Build Android APK** 运行记录。
6. 等待任务成功，在页面底部 **Artifacts** 下载 `public-chat-debug-apk`。
7. 解压下载的文件，得到 `app-debug.apk`，传到 Android 手机安装。

也可以在 **Actions → Build Android APK → Run workflow** 手动触发。

## APK 类型

当前工作流生成 Debug APK，适合测试和直接安装体验，不是 Google Play 发布用的正式 Release 包。正式发布需要配置 release keystore，并将签名信息安全地存入 GitHub Secrets。

## 聊天服务器

APK 只是 Android 客户端外壳；Node.js + Socket.IO 聊天服务器仍需单独部署。所有用户的 APK 必须连接同一个服务器地址，才能进入同一个公共聊天室。
