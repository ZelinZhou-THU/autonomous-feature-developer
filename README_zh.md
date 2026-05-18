[![English](https://img.shields.io/badge/Language-English-blue)](README.md)

# Autonomous Feature Developer

自动化技能，可在对 webapp 项目提出新功能需求后，以最少的用户干预完成从需求分析到测试迭代再到交付报告的完整开发流程。

## 功能特性

- **自动化实现**：从需求到可投产代码，全程少量用户干预
- **完整测试流水线**：前端（Playwright）、后端 API、LLM 集成测试
- **智能调试**：自动错误诊断和迭代修复
- **质量门禁**：交付前代码审查和验证
- **开发报告**：完整的文档记录，包含实现路径、问题发现和修复过程

## 架构

```
用户需求 → 主智能体分析与计划 → 子智能体执行任务
        → 主智能体审查结果 → 迭代直到质量达标
        → 最终验证 → 交付报告
```

## 安装

1. 确保已安装 `opencode`
2. 安装 `superpowers` 技能包（本技能的依赖）：
   ```
   # 详见 https://github.com/obra/superpowers
   ```
3. 将本技能复制到你的 `.opencode/skills/` 目录：
   ```bash
   git clone https://github.com/ZelinZhou-THU/autonomous-feature-developer.git
   mv autonomous-feature-developer ~/.opencode/skills/
   ```

## 使用方式

当你需要对 webapp 项目添加新功能时，只需描述你的需求：

> "我想添加一个用户个人资料页面，支持头像上传和编辑功能"

该技能将自动完成：
1. 必要时澄清需求
2. 创建实现计划
3. 使用子智能体执行任务
4. 运行测试并调试问题
5. 迭代直到达到质量标准
6. 交付完整功能及开发报告

## 技能依赖

本技能依赖 `superpowers` 包中的以下子技能：

- `brainstorming` - 需求澄清
- `writing-plans` - 实现计划
- `subagent-driven-development` - 任务执行
- `test-driven-development` - 测试驱动开发
- `webapp-testing` - Playwright 前端测试
- `systematic-debugging` - 错误诊断与修复
- `requesting-code-review` - 代码质量审查
- `verification-before-completion` - 最终验证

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

## 支持的项目类型

- FastAPI + 原生 JavaScript webapps
- Playwright 前端测试

可根据需要进行适配。

## 许可证

Apache 2.0