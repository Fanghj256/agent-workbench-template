**中文** · [English](README.en.md)

![Agent Workbench Template · 放进 Agent 侧栏的轻量工作台模板](assets/readme/hero.webp)

# Agent Workbench Template

在 Agent 侧栏里筛选资料、读 Markdown 原文、记下判断。打开条目，详情就占满整栏。你的批注显示在原文上方，单独存成 JSON。

**Web** 用 Node.js 18+ 直接运行，免安装依赖、免构建。仓库另附 **OpenChamber** 扩展。**DSH / OpenCode** 可按宿主接口自行接入。

<details>
<summary>查看 1000px 资料库与 420px 批注编辑对照实拍（示例数据虚构）</summary>

[![左侧是 1000px 宽的资料库，右侧是 420px 宽的申报通知详情，正在编辑摘要和判断](assets/readme/workbench.png)](assets/readme/workbench.png)

*Web 版实拍，点击查看原图。右侧打开的是左侧第二条通知。示例机构、政策和数字均为虚构。*

</details>

| 视图 | 可以做什么 |
| --- | --- |
| [今日](examples/screenshots/today-1000.png) | 看近期新增、待研判数量和即将截止的条目。示例以最新一条的发布日期为基准。 |
| [资料库](examples/screenshots/library-420.png) | 按层级和类型组合筛选，再按状态、时间缩小范围。点开条目就能对照原文写批注。 |
| 报告 | 阅读已有的周报和专题分析，复制报告全文。 |
| 设置 | 查看数据路径、快捷键，以及宿主是否支持会话和剪贴板。 |

## 5 分钟跑起来

在仓库根目录启动本地服务，保持终端打开。

```bash
node server/server.mjs
```

打开 <http://127.0.0.1:8787>，用示例数据试四步。

1. 在**今日**查看统计。近 14 天新增 4 条，待研判 2 条，7 天内截止 1 条。
2. 切到**资料库**，第一行选「示例市」，第二行选「申报」。列表里只剩一条智能制造试点项目申报通知。
3. 打开通知，点**编辑**，在「判断」里写下「核对自筹资金比例，再决定是否申报。」按 `Ctrl+S` 或 `⌘S` 保存。
4. 把窗口收窄到 420px，按 `Esc` 回到列表。刷新页面，再打开同一条通知，确认判断还在。

对照 [annotations.json](workbench/annotations.json) 里的 `items["ex-002"]` 和[通知原文](workbench/items/ex-002/content.md)，就能看到这次保存改了哪里。

## 架构与宿主接口

![界面通过 window.workbenchHost 调用适配器。content.md 只读，annotations.json 按条目 ID 读写。](assets/readme/architecture.svg)

[core/app.js](core/app.js) 负责界面。接入新宿主时，在它运行前设置 `window.workbenchHost`。[core/host.js](core/host.js) 检查[接口约定](docs/host-api.md)中的 11 个方法。未注入或方法不全时，界面会使用内置 Web 适配器。

| 接入方式 | 数据与会话 |
| --- | --- |
| Web | [本地服务](server/server.mjs) 通过 `GET /api/item/:id` 读取原文，通过 `PUT /api/annotations` 原子替换整份批注。会话按钮将文本复制到剪贴板，供你粘贴到对话里。 |
| [OpenChamber](adapters/openchamber/README.md) | 按扩展说明构建并从本地文件夹加载，项目根目录选本仓库根目录。[独立面板](examples/screenshots/openchamber-420.png) 通过宿主读写文件、填入或发送消息。保存批注时还会写一份 `workbench/_notes/<id>.md`。 |
| [DSH / OpenCode / 自建宿主](adapters/README.md) | 可用 `window.WorkbenchHost.createWebHost()` 复用本地服务，只接管 `sendToAgent`。若要直接读写宿主文件，需实现完整接口。 |

## 换成自己的资料

以文献阅读为例，保留四个视图，把两行筛选换成「主题」和「文献类型」。

1. 在 [workbench/config.json](workbench/config.json) 调整标题、标签和 `dimensions`，把 `types` 换成论文、博客、报告，把 `statuses` 换成待读、在读、已读等状态。同步更新 `today.pendingStatuses`。
2. 在 [workbench/index.json](workbench/index.json) 给每条文献一个稳定的 `id`，填入两行筛选对应的字段和状态。用 `content_path` 指向相对路径 `items/<id>/content.md`。
3. 将 Markdown 原文放到上述路径，写好的综述放进 [workbench/reports.json](workbench/reports.json)。更新索引时保留原有 ID，批注才能继续对应到同一篇文献。

**接入政策数据**时，可用 [policy-monitor-workflow](https://github.com/Fanghj256/policy-monitor-workflow) 的[导出脚本](https://github.com/Fanghj256/policy-monitor-workflow/blob/main/scripts/export_workbench.py) 生成数据包。先导出到单独目录，再更新索引、正文和报告。保留本地配置，按 ID 合并批注。导出包也含有 `annotations.json`，整目录覆盖会丢失本地修改。

## 适用范围与限制

适合个人在本机跟进政策、整理线索或做阅读笔记。数据是本地 JSON 和 Markdown 文件，没有数据库或全文检索引擎。

- 服务默认监听 `127.0.0.1`，没有登录鉴权。请留在本机使用。
- 保存时会写入整份批注，没有多人编辑锁。两个窗口同时修改时，后一次保存可能覆盖前一次。

## 文档导航

| 要做的事 | 参考 |
| --- | --- |
| 启动与排错 | [安装指南](SETUP.md) · [安全说明](SECURITY.md) |
| 接入宿主 | [适配器示例](adapters/README.md) · [接口与错误处理](docs/host-api.md) |
| 更换数据 | [字段与校验](docs/data-contract.md) · [六种场景的定制示例](docs/customization.md) |
| 改界面 | [设计取舍](docs/design-principles.md) · [常见问题与经验](docs/lessons.md) |
| 用 Agent 搭建和检查 | [搭建提示词](prompts/build-workbench.md) · [验收清单](prompts/review-workbench.md) · [数据脱敏](prompts/desensitize.md) |

## 许可

代码采用 [MIT](LICENSE)，文档、图示和提示词采用 [CC BY 4.0](LICENSE-docs)，示例数据采用 [CC0](LICENSE-data)。随附的 markdown-it 保留其 [MIT 许可](core/vendor/markdown-it.LICENSE)。
