# Nook

一个可适用 Clawd 桌宠的 AI 聊天前端。

Nook 是一个私人聊天前端：自己填模型 API，自己保管数据，聊天记录存在本地。界面里住着一只 Clawd 像素桌宠，开场会跑进来，聊天时趴在输入框边上陪你。

## 功能

- AI 聊天：自填模型配置，支持 MCP 工具
- Clawd 像素桌宠：开场动画、桌宠互动、独立实验室
- 长期记忆与个性化设置
- 本地存储：聊天数据存在自己设备上，不上服务器
- 设置中心：模型配置、MCP、长期记忆、隐私

## 平台

- **Android**：支持。下载 APK 安装即可。
- **iOS**：暂不支持部署，等待上架应用商店。
- 网页版不在本仓库提供。

## 本地运行

```bash
npm install
npm run dev
```

打包：

```bash
npm run build
npm run sync   # 同步到 iOS / Android 工程
```

## 技术栈

Capacitor + Vite + React，一套代码出 Android / iOS / Web。

## 许可证

MIT
