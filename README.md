# dsh-present-document

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

> DeepSeek Harness（DSH）插件：把一份 Markdown 文档**推到 Web GUI 右侧侧边栏**打开——只读展示
> 任何"正文需要独立阅读、聊天里只留索引"的场合都适用：审查报告、方案对比、长清单、宽表格。

- 宿主侧：模型工具 `present_document({ title, markdown })` + 只读回环服务。
- 浏览器侧：右栏标签页 `dsh-present-document`，轮询宿主、呈交时间戳变新就自动打开并渲染 Markdown（标题、列表、表格、围栏代码、段落）。有序列表按**作者写的序号**渲染（`4.` 就是 `4.`，跨段连续编号不会被重排），列表项下缩进 2 空格以上的续行归入同一条序号、另起一行。
- **按会话隔离**：文档只出现在发起调用的那个会话的右栏；在别的会话里浏览时不会弹出这份文档。
- 零 npm 依赖（只用 Node 内置 `node:http` 与浏览器 `fetch`）；文档不落盘。

## 安装

支持通过 DSH **插件管理器**安装

| 写法 | 说明 |
| --- | --- |
| `github:54AGE/dsh-present-document` | pnpm 的 GitHub 简写，默认取默认分支最新提交 |
| `https://github.com/54AGE/dsh-present-document.git` | 完整 git 地址，等价 |

也可在本机会话里让 agent 执行

`plugin_manager({ action: "install_bundle", target: "github:54AGE/dsh-present-document" })`。

**安装后需重启 DSH 桌面端**

## 使用

模型侧只有一个工具：

```json
{
  "title": "审查结论 · bsms",
  "markdown": "# 范围提示\n…\n## 严重\n1. …\n## 待定\n4. …"
}
```

调用后，立即将这份md文档显示至**发起调用的那个会话**的右侧侧边栏；同一会话再次调用**覆盖同一标签页**（不堆 tab），别的会话看不到它。返回值是 `{ delivered, title, length, session, port }`（`delivered: false` 时不返回 `port`）；`port` 是本次实际监听的回环端口（端口被占用时宿主会自动顺延到 17772、17773…），`delivered: false` 表示回环服务不可用——候选窗口 17771–17780 全部被占用，或宿主在启动途中被卸载——文档只留在宿主内存里，此时右栏会显示「未连上宿主回环服务」的提示。`session: false` 表示这次调用取不到会话 id（没有会话身份的调用），文档不会推到任何会话的右栏。

**端口**：宿主在 `127.0.0.1` 的 17771–17780 里挑第一个能监听的端口，浏览器侧并行探测同一张候选表并用应答里的身份标记 + 启动时刻确认「哪个端口上是本插件、哪个实例最新」，所以端口被占用不再需要人工处理。`DSH_PRESENT_DOCUMENT_PORT` 可以把宿主钉在窗口内的某个端口（例如 `17775`）；落在窗口外的值会被**告警后忽略**——浏览器侧读不到宿主的环境变量，窗口外的端口一定错位，与其静默错位不如明说。

推荐用法：把需要细读的**完整正文**整体塞进 `markdown`（标题、分节、依据、验证计划都在里面），聊天里只留「N. 文件路径 — 一句话问题」这类索引，用户按序号点开或追问，两侧不重复刷屏。

## 卸载 / 回退

在插件管理器里移除/禁用该插件，重启 DSH 桌面端即可。

## 开发

本机开发同步、机制与约束、装载踩坑、版本管理见 [dev.md](dev.md)。

## 社区

本项目是本人一时兴起喵，完全由大肥鱼开发的插件喵，本人仅有前端相关开发经验喵，没有dsh项目相关底层知识喵，有任何建议问题都可以在Discusssion/Issue中提出喵，当然您也可以Fork仓库自己修改喵，谢谢喵。

## License

MITNC-1.0
