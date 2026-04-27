# 特殊日子 - Android APK 打包指南

## 方案 A：PWA（推荐，最简单）

你的应用已经是 PWA 了！可以直接在手机浏览器中使用：

### 使用方法：
1. 把 `special-days-app` 文件夹放到一个 Web 服务器上（或用 GitHub Pages）
2. 在手机浏览器打开网址
3. 点击浏览器菜单 → "添加到主屏幕"
4. 完成！体验接近原生 App

### 本地测试：
```bash
# 在 special-days-app 目录下运行
npx serve .
```
然后在手机浏览器访问 `http://你的电脑IP:3000`

---

## 方案 B：打包成 APK（需要安装 Android SDK）

### 方法 1：使用 PWABuilder（在线打包，推荐）

1. 先把应用部署到网上（GitHub Pages / Vercel / Netlify）
2. 访问 https://www.pwabuilder.com/
3. 输入你的网址
4. 点击 "Generate APK"
5. 下载 APK 安装

### 方法 2：使用 Bubblewrap（命令行）

```bash
# 安装 Node.js 后运行
npm install -g @anthropic/anthropic-vertexai @anthropic/sdk

# 安装 Bubblewrap
npm install -g @anthropic/bubblewrap

# 初始化项目
cd special-days-app
bubblewrap init --manifest https://你的网址/manifest.json

# 构建 APK
bubblewrap build
```

### 方法 3：使用 Capacitor（需要 Android Studio）

```bash
# 安装 Capacitor
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android

# 初始化
npx cap init "特殊日子" com.specialdays.app

# 添加 Android 平台
npx cap add android

# 复制 Web 文件
npx cap copy

# 打开 Android Studio
npx cap open android
```

然后在 Android Studio 中构建 APK：
- Build → Build Bundle(s) / APK(s) → Build APK(s)

---

## 方案 C：使用在线打包服务

### 1. GoNative (https://gonative.io/)
- 免费版有水印
- 上传网页或输入网址
- 自动生成 APK

### 2. WebIntoApp (https://webintoapp.com/)
- 免费在线打包
- 输入网址即可

### 3. Andromo (https://andromo.com/)
- 在线构建，无需编码
- 有免费套餐

---

## 推荐方案

**最简单：PWA + 添加到主屏幕**
- 无需安装任何工具
- 体验接近原生
- 跨平台（iOS/Android/桌面）

**想要真正的 APK 文件：PWABuilder**
- 免费在线打包
- 不需要 Android SDK
- 自动生成签名 APK

---

## 当前文件结构

```
special-days-app/
├── index.html        # 主应用
├── manifest.json     # PWA 配置
├── sw.js            # Service Worker（离线支持）
├── icons/           # 应用图标
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── README.md        # 本文件
```

## 部署到 GitHub Pages

1. 在 GitHub 创建新仓库
2. 上传 `special-days-app` 文件夹所有内容
3. Settings → Pages → Source: main branch
4. 等待部署完成
5. 访问 `https://你的用户名.github.io/仓库名/`

然后用 PWABuilder 打包成 APK！
