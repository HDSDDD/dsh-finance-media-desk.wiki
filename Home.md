# 财经自媒体工作台

**DeepSeek Harness 插件** · 把一期财经视频当成一个项目来管

> 选题 → 大纲 → 文案 → 配音 → 分镜 → 素材 → 切片 → 排期

当前版本 **0.7.1（公开预览版）** · [代码仓库](https://github.com/HDSDDD/dsh-finance-media-desk) · [npm](https://www.npmjs.com/package/dsh-finance-media-desk) · [问题反馈](https://github.com/HDSDDD/dsh-finance-media-desk/issues) · [变更日志](https://github.com/HDSDDD/dsh-finance-media-desk/blob/main/CHANGELOG.md)

## 三分钟上手

1. **安装**：`dsh plugin add dsh-finance-media-desk`（或在 DSH 的「插件 → 安装」里搜包名）
2. **打开**：左侧栏点「财经自媒体工作台」
3. **建项目**：首次使用点「扫描导入」填自己的期目录根，或「新建一期」

详细步骤见 [[安装与升级]]。

## 这个 Wiki 有什么

| 页面 | 什么时候看 |
|---|---|
| [[安装与升级]] | 装不上、想升级、想卸载、想回滚 |
| [[工作流总览]] | 刚上手，想知道八个阶段各自产出什么、什么情况该回退 |
| [[配音与分镜]] | 要打点、要对齐时间码、要导出分镜表 |
| [[数据与备份]] | 想知道数据在哪、多大、怎么迁移、卸载会不会丢 |
| [[常见问题]] | 遇到具体现象：图标没出来、AI 报错、保存失败…… |
| [[开发与贡献]] | 想改代码、提 PR、加提示词 |

完整使用手册（含提示词工程、各助手细节）在仓库里：[docs/MANUAL.zh.md](https://github.com/HDSDDD/dsh-finance-media-desk/blob/main/docs/MANUAL.zh.md)。

## 它是什么、不是什么

**是什么**：一个把「一期视频」当成项目的流水线工作台，八道工序对应八种真实产物，素材、录音时间点、分镜表、排期都在同一处。

**不是什么**：

- 不替你写整篇口播稿——文案是创作者的活，AI 只给参考与改法
- 不下载素材、不核版权、不做成片
- 不自动发布到平台
- 不上传录音文件（只在浏览器里本地播放）
- 不保存、不接收任何 API Key

## 数据在哪

全部在 `~/.dsh/finance-media-desk/`，卸载插件不会删除。详见 [[数据与备份]]。
