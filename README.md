# HAR Analyzer APK

HAR 抓包分析器的安卓客户端，基于 WebView 封装，**纯本地离线解析**，不申请网络权限。

## 功能

- 导入标准 HAR 与 Reqable 导出的 JSON 列表
- 概览统计：总请求、主机数、方法种类、可疑接口数、敏感信息数
- 多维筛选：关键字、主机、方法、状态码、响应类型，可勾选仅带参数 / 仅可疑接口
- 接口参数提取：汇总 Query、表单、JSON 体字段（含嵌套）
- 可疑接口分类：认证类、管理类、身份对象、文件类、查询类、高危动作
- 敏感信息标注：Authorization、Bearer、token、apikey、secret、password、session、csrf 等
- 请求 / 响应详情：头、参数、体分栏，JSON 自动格式化，一键复制 cURL
- 导出分析结果 JSON 与请求清单 CSV

## 工程结构

```
app/src/main/
├── AndroidManifest.xml
├── java/com/jiuyue/haranalyzer/MainActivity.kt   # WebView 容器 + 文件选择
├── res/values/strings.xml
└── assets/index.html                              # 分析器前端页面
```

## 构建

- Android Studio Ladybug 或更新版本，或命令行：JDK 17 + Gradle 8.13 + AGP 8.11.2
- `minSdk 26`（Android 8.0+），`targetSdk 35`
- 产物：`app/build/outputs/apk/debug/app-debug.apk`

## 边界

- 纯分析工具：不扫描、不发包、不注入，不做漏洞判定；仅用于自有资产、已授权 SRC 靶标或自建靶场。
- debug 签名包不能上架；正式发布需自备 keystore 出 release 包。
