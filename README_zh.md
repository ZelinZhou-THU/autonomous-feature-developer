[![English](https://img.shields.io/badge/Language-English-blue.svg?style=for-the-badge)](README.md)
[![OpenCode](https://img.shields.io/badge/OpenCode-技能-7B2FF7?style=for-the-badge)](https://opencode.ai)
[![Superpowers](https://img.shields.io/badge/Superpowers-驱动-FF6B35?style=for-the-badge)](https://github.com/obra/superpowers)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=for-the-badge)](LICENSE)

# Autonomous Feature Developer

> **"加一个登录页面" — 5 分钟内完成。**

一个自主 AI 智能体，接收 webapp 项目的功能需求并处理完整开发流程：需求分析、实现、测试、调试、迭代，并交付开发报告。

## 工作流程

```mermaid
flowchart LR
    A["💡 功能需求"] --> B["📋 需求<br/>分析"]
    B --> C["📝 实现<br/>计划"]
    C --> D{"子智能体<br/>执行"}
    D --> E["🧪 测试 &<br/>调试"]
    E --> F{"质量<br/>门禁"}
    F -->|"通过"| G["📊 交付<br/>报告"]
    F -->|"失败"| D
```

## 为什么选择 Autonomous Feature Developer？

| 传统开发 | Autonomous Feature Developer |
|---|---|
| 数小时的手动编码 | 几分钟的 AI 驱动实现 |
| 自己写测试、修 bug、迭代 | Agent 自动处理测试、调试和迭代 |
| 上下文切换打断思路 | 描述一次，获得可投产代码 |
| 无开发过程记录 | 每个功能附带完整开发报告 |

## 核心功能

### 🤖 自动化实现
从需求到可投产代码，全程少量用户干预。只需描述你想要的功能——Agent 自动规划、编码、测试和交付。

### 🧪 完整测试流水线
集成 Playwright 前端测试、后端 API 测试和 LLM 集成测试。测试是每个交付物的一部分。

### 🔍 智能调试
自动错误诊断和迭代修复。测试失败时，Agent 诊断根因、应用修复，并重新运行直到通过。

### ✅ 质量门禁
交付前自动代码审查和验证。每个功能经过测试覆盖率、代码质量和功能正确性检查。

### 📊 开发报告
每个功能附带完整的开发报告，记录实现路径、问题发现和修复过程，以及测试结果。

### 🔌 Superpowers 集成
基于 superpowers 工作流引擎构建，利用 8 个经过验证的子技能（brainstorming、writing-plans、TDD 等）。

## 快速开始

<details>
<summary>📖 点击展开</summary>

### 安装

1. 确保已安装 `opencode`
2. 安装 superpowers 技能包：
   ```bash
   # 详见 https://github.com/obra/superpowers
   ```
3. 将本技能复制到技能目录：
   ```bash
   git clone https://github.com/ZelinZhou-THU/autonomous-feature-developer.git
   mv autonomous-feature-developer ~/.opencode/skills/
   ```

### 使用

只需在 OpenCode 中描述你的功能：

> "我想添加一个用户个人资料页面，支持头像上传和编辑功能"

该技能将自动完成：
1. 必要时澄清需求
2. 创建实现计划
3. 使用子智能体执行任务
4. 运行测试并调试问题
5. 迭代直到达到质量标准
6. 交付完整功能及开发报告

</details>

## 技能依赖

<details>
<summary>📖 点击展开</summary>

本技能依赖 superpowers 包中的以下子技能：

| 技能 | 用途 |
|---|---|
| `brainstorming` | 需求澄清 |
| `writing-plans` | 实现计划 |
| `subagent-driven-development` | 任务执行 |
| `test-driven-development` | 测试驱动开发 |
| `webapp-testing` | Playwright 前端测试 |
| `systematic-debugging` | 错误诊断与修复 |
| `requesting-code-review` | 代码质量审查 |
| `verification-before-completion` | 最终验证 |

</details>

## 项目结构

<details>
<summary>📖 点击展开</summary>

```
autonomous-feature-developer/
├── SKILL.md                    # 核心技能定义
├── docs/
│   └── design.md               # 设计文档
├── LICENSE
├── README.md                   # 英文
└── README_zh.md                # 中文
```

</details>

## 支持的项目类型

- **FastAPI + 原生 JavaScript** webapps
- **Playwright** 前端测试
- 可根据其他技术栈进行适配

## 决策边界

**需要用户介入的场景：**
- 架构决策（组件连接方式、设计模式）
- 系统级操作（文件权限、环境配置）
- 数据安全决策（API 密钥、敏感数据）
- 第三方服务配置

**自动化完成的场景（无需用户干预）：**
- 实现细节
- 测试场景和边界情况
- Bug 诊断和修复
- 现有模式内的 UI/UX 优化

## 许可证

Apache 2.0 — 详见 [LICENSE](LICENSE)
