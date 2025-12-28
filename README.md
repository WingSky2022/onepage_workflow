# onepage_workflow

```
onepage_workflow/                           # 根目录（主目录）
├─ .claude                                  # 启动入口配置（ClaudeCode 激活时读取）
├─ CLAUDE.md                                # 主工作流（启动后先确认主题 → 背景 → 进入下一模块）
├─ input/                                   # 启动时自动读取的用户素材摘要（每次启动读取全部）
├─ project/                                 # 所有一页纸项目的集合目录
│  └─ <简化主题名>/                           # 每个主题一个文件夹（简化主题命名）
│     ├─ input/                             # 项目内归档目录（手动归档根目录 input 的文件）
│     ├─ cards/                             # 知识卡片集合（每张卡片一个 md 文件）
│     ├─ drafts/                            # 草稿区（保留但不进卡片的内容）
│     ├─ cards_index.md                     # 卡片清单（集中索引所有卡片）
│     └─ 终稿.md                             # 完整拼装后的最终成稿
└─ agents/                                  # 各阶段 Agent 指引（主题/模块/卡片/组装）
   ├─ 主题Agent.md
   ├─ 模块Agent.md
   ├─ 卡片Agent.md
   └─ 组装Agent.md
```

## 适用说明

- **启动入口**：ClaudeCode 激活 `onepage_workflow/CLAUDE.md` 后，先确认本次一页纸主题。
- **素材读取**：每次启动自动读取 `onepage_workflow/input/` 下所有素材摘要；若为空，进入常规主题确认流程。
- **项目结构**：确认主题后在 `project/<简化主题名>/` 下创建项目结构，并写入卡片与终稿。
- **卡片整理**：每个模块结束后整理为单独卡片，集中记录在 `cards_index.md`。
- **终稿输出**：所有模块完成后，拼装输出为 `project/<简化主题名>/终稿.md`。
