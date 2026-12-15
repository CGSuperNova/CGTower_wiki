# 琉璃之塔 服务器官方wiki

本项目用于存放和编写我的世界第三方服务器《琉璃之塔》的玩法相关wiki。

> 编写者：琉璃之塔 管理层 （或称琉璃最高议会）

## 项目结构

仓库内容按用途分为三大类，每类各占一个顶层文件夹；子服务器作为二级分类，单个玩法或功能作为一个文件：

| 文件夹 | 用途 | 格式 | 文件规模 |
| --- | --- | --- | --- |
| `knowledge-base/` | **给 AI 用的知识库**：面向检索重构，含 front matter、概要、术语别名、冲突与缺口标注 | Markdown（`.md`） | 31 篇 |
| `Markdown/` | **展示给玩家的 Markdown 版**：忠实于 Wiki 原文，仅做语法统一 | Markdown（`.md`） | 27 篇 |
| `MediaWiki/` | **展示给玩家的 MediaWiki 版**：可直接粘贴到 MediaWiki 站点 | MediaWiki（`.wiki`） | 27 篇 |

每个玩法在 `Markdown/` 与 `MediaWiki/` 下各有一份，内容一致、格式不同；`knowledge-base/` 是独立的 AI 重构产物，不与之逐字对应。

三大类内部均按子服务器组织：

```
knowledge-base/  Markdown/  MediaWiki/
├── 01-总览/        （同左）      （同左）
├── 02-琉璃阁/
├── 03-跑酷之域/
└── 04-双军对峙/
```

根目录另有以下文件：

- `服务器wiki编写准则.md`：玩家向 Wiki 的编写规范（定位、结构、表格、维护规则）。
- `CHANGELOG.md`：各次整理与同步的变更记录。
- `.gitignore`：排除本地缓存目录 `.workbuddy/` 与进度快照 `进度.md`。

> 说明：当前 wiki 仍在编写中，目前并不是完整版。已完成与待完成部分的清单见本地的 `进度.md`（不纳入版本库）。

各次整理与同步的变更记录见 [CHANGELOG.md](CHANGELOG.md)。
