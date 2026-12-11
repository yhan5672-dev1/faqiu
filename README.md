# 法球 FaQiu

Android 全球法域与法律阅读应用，结合离线三维地球、法域导航和法律原文阅读。

[下载 Android 安装包](https://github.com/yhan5672-dev1/faqiu/releases/latest) · [法源覆盖表](coverage.csv) · [验证记录](verification.json)

## 功能

- 本地 Three.js 三维地球、国界与法域标签，支持旋转、缩放和定位。
- 根据手机时间计算实时昼夜，支持深浅主题。
- 法域、法律与 PDF 页面阅读，保留来源和版本提示。
- 收藏、笔记、历史与本机备份恢复。
- 按需在线翻译与本地译文缓存，需自行配置 Google Cloud Translation API 密钥。
- WebGL 不可用时使用 Canvas 兼容地图。运行中的上下文丢失优先恢复三维场景。

## 界面预览

<p><img src="dark.png" width="280" alt="深色三维地球界面" /> <img src="light.png" width="280" alt="浅色三维地球界面" /></p>

## 当前版本

当前版本为 **0.14.1**。本轮修复了运行中误回退旧地图的问题，解除原来的 24 帧上限，采用 60 帧目标调度，并优化标签布局和渲染像素开销。

60 Hz 与 120 Hz 模拟输入均在 3 秒内提交 180 帧，此测试隔离了 GPU 绘制。vivo X200 的实际帧率和 GPU 稳定性尚未完成真机验证。

APK 约 96.5 MB，安装包与释放后的离线数据库基础占用合计约 504 MB。覆盖升级后的实际总占用仍需在设备上核对。

## 法源范围

本批扩充涉及 **196 个法域、515 份来源文件的可提取正文**，新增 93,269 个 PDF 页文本。

| 类别 | 本批涉及法域数 |
| --- | ---: |
| 宪法 | 185 |
| 民法 | 63 |
| 刑法 | 116 |
| 诉讼法 | 86 |
| 商法 | 54 |
| 劳动法 | 11 |

这些数字表示来源覆盖，不代表已经补齐每个法域的全部核心法律。部分 WIPO Lex 文件只含相关条款，版本、完整性与效力待逐项核验。PDF 页码与法条号分开显示。逐国缺项见覆盖表。

## 开发与构建

下载并解压仓库中的 `Faqiu-0.14.1-Public-Source.zip` 后，主工程位于 `faqiu/`，采用 Expo、React Native、TypeScript、SQLite、Zustand 和 Three.js。当前交付采用独立 Android WebView 宿主。

```powershell
cd faqiu
npm ci
npm run check
node scripts/bundle.cjs
cd ..
python scripts/prepare-release-assets.py
```

资产准备脚本从本仓库的 v0.14.1 Release 获取安装包，核对 SHA-256 后提取离线库及已导出 HTML。大型数据库和安装包通过 Release 分发。

若修改了界面，再导出 Web 并内联：

```powershell
cd faqiu
node node_modules/expo/bin/cli export --platform web --output-dir ../build-world/web
node scripts/inline-web.cjs ../build-world/index.html ../build-world/web
cd ..
```

修改三维地球适配后运行 `python faqiu/scripts/adapt-atlas.py`。

使用 PowerShell 7、JDK 和 Android SDK 33 / Build Tools 36.0.0 构建：

```powershell
$env:FAQIU_SIGNING_KEY = "你的签名文件路径"
$env:FAQIU_KS_PASS = "你的签名口令"
./scripts/build-compact.ps1 -StageName build-world -VersionName 0.14.1 -VersionCode 22 -Output "Faqiu-local.apk"
```

签名文件和服务密钥由开发者自行保存。原包覆盖安装需使用原签名。

## 验证范围

已通过 TypeScript 检查、Android 编译与签名验证、SQLite 完整性和外键检查，以及浏览器中的法域选择、主题、PDF 阅读、翻译取消与缓存回归。地图修复还覆盖普通脚本错误与真实 WebGL 上下文丢失/恢复模拟。

设备安装、真实翻译服务响应、实际帧率和升级后的占用待真机验证。

## 数据和资源来源

- 地理边界来自既有 Natural Earth 数据。
- 法律来源包括各国发布网站及 WIPO Lex，记录来源网址与版本信息。
- 地球显示使用 Three.js 与其示例资源，资源许可和来源见 [第三方说明](THIRD_PARTY_NOTICES.md)。

边界与法域导航不代表法律适用范围，法律效力以发布机关和来源文件核验结果为准。

