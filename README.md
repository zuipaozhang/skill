# Project Flow — Claude Code Skill

非技术人员全流程项目开发方法论。从 Idea 到上线维护的 10 阶段完整流水线。

## 一句话

你说 `/project-flow`，Agent 告诉你现在到哪了、下一步该做什么、问你几个问题，你做决策，然后说 `continue`。

## 安装

```bash
# 复制到 Claude Code 的用户级 skills 目录（全局可用）
cp -r .claude/skills/project-flow ~/.claude/skills/project-flow

# 或者放到项目级（仅当前项目可用）
cp -r .claude/skills/project-flow 你的项目/.claude/skills/project-flow
```

## 使用

```
/project-flow           # 从零开始新项目
/project-flow continue  # 继续上次进度
/project-flow status    # 查看进度
/project-flow phase N   # 跳到特定阶段
```

## Pipeline

```
Phase 0  → 项目宪法初始化
Phase 1  → 需求挖掘与 PRD
Phase 1.5 → 寻找轮子（复用优先）
Phase 2  → 原型设计
Phase 3  → 技术架构选型
Phase 4  → 技术文档
Phase 5  → 代码开发（垂直切片 + 子 Agent + 审查 + 熔断器）
Phase 6  → 测试（Agent 自动 + 用户验收）
Phase 7  → 部署上线
Phase 8  → 运维与迭代
```

## 设计特点

- **门禁机制**：每个 Phase 有 Gate，不满足不前进
- **垂直切片**：按功能切片而非技术层切片，每切片独立可部署
- **子 Agent 委托**：开发、审查、测试、安全扫描全部委托独立子 Agent
- **熔断器**：同一切片修改 3 轮不通过 → 自动暂停，防死循环
- **文件系统即状态**：进度持久化在 PROJECT_STATUS.md，崩溃/换设备可恢复
- **Buy > Fork > Build**：写代码前强制搜索现成方案

## 文件结构

```
.claude/skills/project-flow/
├── SKILL.md                         # 主 orchestrator（1610 行）
└── references/
    ├── ears-syntax.md               # EARS 需求格式参考
    ├── tech-matrix.md               # 成熟技术方案速查矩阵
    ├── design-tokens-template.md    # 设计系统模板
    ├── find-wheels-checklist.md     # 复用优先检查清单
    ├── security-checklist.md        # 安全审查清单
    ├── deploy-checklist.md          # 部署前检查清单
    └── bug-report-template.md       # Bug 报告模板
```
