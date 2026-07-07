# 存钱规划 App - 安卓安装包构建指南

## 📱 项目说明

这是一个安卓原生 App，使用 WebView 加载存钱规划页面。
所有数据保存在手机本地（localStorage），无需联网。

---

## 🛠️ 构建方法（两种选一种）

### 方法一：用 Android Studio（推荐小白用这个）

#### 第一步：安装 Android Studio

1. 打开浏览器，访问：https://developer.android.com/studio
2. 点击 "Download Android Studio" 下载
3. 安装时全部选默认选项
4. 首次启动会自动下载安卓 SDK，等它下完（约 10-20 分钟）

#### 第二步：打开项目

1. 打开 Android Studio
2. 点击 "Open"（不是 "New Project"）
3. 选择 `savings-app` 这个文件夹
4. 等待右下角进度条跑完（Gradle 同步，首次约 5-10 分钟）
5. 如果弹出 "Gradle Sync" 提示，点 "OK" 或 "Trust"

#### 第三步：构建 APK

1. 菜单栏点击 **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**
2. 等待构建完成（约 2-5 分钟）
3. 右下角弹出通知，点击 **locate** 找到 APK 文件
4. APK 路径：`app/build/outputs/apk/debug/app-debug.apk`

#### 第四步：安装到手机

1. 用数据线连接手机到电脑
2. 手机上弹出 "允许USB调试" 点击 **允许**
3. 把 `app-debug.apk` 文件传到手机
4. 在手机的文件管理器中找到这个文件，点击安装
5. 如果提示 "不允许安装未知来源"，去 **设置 → 安全 → 允许安装未知应用**

---

### 方法二：在线构建（不用装软件）

如果不想装 Android Studio，可以用免费的在线构建服务：

1. 把整个 `savings-app` 文件夹压缩成 zip
2. 上传到 https://appetize.io （免费试用）
3. 或者用 GitHub Actions 自动构建（需要 GitHub 账号）

---

## 📁 项目结构

```
savings-app/
├── app/
│   ├── src/main/
│   │   ├── java/com/savings/app/
│   │   │   └── MainActivity.java    ← App 主程序（WebView 容器）
│   │   ├── assets/web/
│   │   │   └── index.html           ← 存钱规划页面（核心文件）
│   │   ├── res/
│   │   │   ├── values/              ← 颜色、文字、主题配置
│   │   │   └── mipmap-*/            ← App 图标
│   │   └── AndroidManifest.xml      ← App 配置文件
│   └── build.gradle                 ← App 构建配置
├── build.gradle                     ← 项目构建配置
├── settings.gradle                  ← 项目设置
└── gradle/wrapper/                  ← Gradle 构建工具配置
```

---

## ⚠️ 常见问题

**Q: 构建时提示 "SDK not found"**
A: 在 Android Studio 中点击 Tools → SDK Manager，安装 Android SDK 34

**Q: 手机上安装后白屏**
A: 确保 Android 系统版本 ≥ 7.0（Android 7.0+）

**Q: 数据会丢失吗**
A: 数据保存在手机本地，卸载 App 会清除数据。建议定期用"导出数据"功能备份

**Q: 需要联网吗**
A: 不需要。所有功能完全离线运行

---

## 📲 安装后

打开 App 后你会看到：
- **总览** - 查看存钱进度总览
- **预算** - 设置每月支出预算
- **记一笔** - 记录每月实际收支
- **规划** - 查看月度存钱计划
- **设置** - 修改工资、目标、深色模式等
