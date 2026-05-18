# Autonomous Feature Developer Skill 设计文档

## 1. 概述

**目标**：创建一个高度自动化的全流程功能开发 skill，能在用户提出功能需求后，自动完成需求分析、架构决策、实现、测试、调试、迭代、交付的全过程，最小化用户干预。

**适用场景**：
- 在现有 Web 应用（FastAPI + 原生 JS）中添加新功能
- 修复复杂 bug
- 重构现有组件

**不适用场景**：
- 从零开始创建新项目（需要 brainstorming + writing-plans）
- 涉及系统级安全决策（需用户介入）
- 涉及数据架构重大变更（需用户介入）

---

## 2. 架构设计

### 2.1 Master-Slave 模式

```
┌─────────────────────────────────────────────────────────┐
│                    主智能体                       │
│  - 需求分析  │
│  - 计划生成              │
│  - 任务调度       │
│  - 上下文管理 │
│  - 质量审查          │
│  - 最终验证           │
│  - 报告生成     │
└─────────────────────────────────────────────────────────┘
        │ 派发任务          │ 收集结果
        ▼                  ▼
┌────────────┐      ┌────────────┐
│ 子智能体 1 │      │ 子智能体 N │
│ (实现)    │  ...  │ (测试/调试)│
└────────────┘      └────────────┘
```

### 2.2 核心组件

| 组件 | 职责 | 输入 | 输出 | 调用技能 |
|------|------|------|------|---------|
| **需求分析器** | 解析用户需求，识别模糊点，必要时询问 | 用户原始需求 | 需求规格文档 | brainstorming |
| **计划生成器** | 生成详细实现计划（bite-sized tasks） | 需求规格文档 | 实现计划（tasks 清单） | writing-plans |
| **任务调度器** | 分发任务给子智能体，收集结果 | 实现计划 + 当前状态 | Task 完成结果 | subagent-driven-development |
| **测试执行器** | 运行 pytest/Playwright，收集测试结果 | 代码变更 | 测试报告 | test-driven-development, webapp-testing |
| **调试代理** | 分析日志，定位错误，生成修复 | 测试失败/日志 | 修复方案或报告 | systematic-debugging |
| **质量审查员** | Code review、架构审查、代码质量检查 | 完成的代码 | 审查结果 | requesting-code-review |
| **最终验证器** | 功能验证、性能检查、可交付性评估 | 测试通过的代码 | 验证报告 | verification-before-completion |
| **报告生成器** | 生成交付报告 | 全程记录 | Markdown 报告 | - |
| **上下文管理器** | 监控 token 使用，适时压缩上下文 | 对话历史 | 压缩后的上下文 | compress |

---

## 3. 工作流

### 3.1 完整流程图

```
用户提出功能需求
    ↓
【阶段 1: 需求分析】
需求分析器 → 澄清需求（必要时询问用户）→ 生成需求规格文档
    ↓
【阶段 2: 计划生成】
计划生成器（writing-plans）→ 生成 bite-sized tasks 清单
    ↓
【阶段 3: 代码实现】
任务调度器（subagent-driven-development）：
    ├─ 派发 Task 1 → 子智能体实现 → Review
    ├─ 派发 Task 2 → 子智能体实现 → Review
    └─ ...
    ↓
【阶段 4.5: Code Review】
质量审查员 → requesting-code-review
    - 代码质量
    - 架构合理性
    - 安全性检查
    ↓
    Review 通过？
    ├─ 是 → 【阶段 4: 测试与调试】
    └─ 否 → 修复问题 → 重新 Review
    ↓
【阶段 4: 测试与调试】
测试执行器（pytest + Playwright）：
    ├─ 关键 Task 完成后测试（混合模式）
    └─ 最终全量测试
    ↓
    测试通过？
    ├─ 是 → 【阶段 6: 最终验证】
    └─ 否 → 调试代理（systematic-debugging）
            ├─ 自动重试 1-2 次（简单 bug）
            ├─ 深入分析（复杂问题）
            └─ 解决不了 → 向用户报告
    ↓
【阶段 6: 最终验证】
最终验证器 → verification-before-completion
    - 运行所有测试
    - 验证功能正确性
    - 检查性能指标
    - 评估可交付性
    ↓
    验证通过？
    ├─ 是 → 【阶段 7: 交付】
    └─ 否 → 修复问题 → 重新验证
    ↓
【阶段 7: 交付】
报告生成器 → 生成交付报告
    ↓
向用户交付功能 + 报告
```

### 3.2 质量检查流程详细说明

```
代码实现完成
    ↓
【Code Review】(requesting-code-review)
    ├─ 代码质量（风格、复杂度、注释）
    ├─ 架构合理性（设计模式、可扩展性）
    ├─ 安全性检查（SQL 注入、XSS 等）
    └─ 性能审查（循环、查询优化）
    ↓
    Review 通过？
    ├─ 是 → 继续测试
    └─ 否 → 修复问题 → 重新 Review
    ↓
测试通过
    ↓
【最终验证】(verification-before-completion)
    ├─ 功能正确性（所有需求实现）
    ├─ 测试覆盖（> 80%）
    ├─ 边缘情况（无未处理的边缘情况）
    ├─ 性能指标（响应时间、错误率）
    └─ 回归检查（现有功能未破坏）
    ↓
    验证通过？
    ├─ 是 → 交付
    └─ 否 → 修复问题 → 重新验证
```

### 3.3 关键决策点

| 决策点 | 触发条件 | 决策选项 | 默认行为 |
|--------|---------|---------|---------|
| 是否需要用户澄清 | 需求模糊/冲突 | 询问用户/基于假设继续 | 询问用户 |
| 是否创建子智能体 | Task 独立/复杂 | 创建子智能体/主智能体执行 | 按需创建 |
| 是否运行测试 | Task 完成 | 立即测试/延后测试 | 关键 Task 立即测试 |
| 如何处理失败 | 测试失败 | 自动重试/立即调试 | 自动重试 1-2 次后调试 |
| 是否压缩上下文 | Token 使用 > 70% | 立即压缩/继续 | 立即压缩 |

---

## 4. 上下文管理策略

### 4.1 压缩触发条件

1. **完成一个 Task** 后
2. **完成一个阶段**（如所有实现完成、Code Review 通过、所有测试通过）
3. **Token 使用超过 70%**

### 4.2 保留内容

- 用户原始需求
- 需求规格文档
- 实现计划（tasks 清单及状态）
- 已完成 tasks 的关键结果（文件路径、主要改动）
- 当前状态（运行中/阻塞/完成）
- 未完成 tasks 的依赖关系
- Code Review 和最终验证的关键结论

### 4.3 压缩内容

- 已完成 tasks 的详细对话
- 子智能体的完整输出（保留关键信息）
- 中间探索结果
- 重复的错误日志

### 4.4 压缩示例

**压缩前**（详细对话）：
```
Task 1: 创建 LogsModule
Subagent: 我已经创建了 LogsModule 对象，包含以下方法...
主智能体: Review 通过，继续
Subagent: 我已经添加了 _loadRunList 方法...
...
```

**压缩后**（关键信息）：
```
(b1) Task 1 完成: 在 app.js L142 添加 LogsModule 对象（~250 行），包含 init/loadRunById/_loadResult/_renderMeta/_renderState/_renderTools/_renderTrace/_renderRaw/_bindTabs 方法。Code Review 通过。
```

---

## 5. 测试策略

### 5.1 后端测试（pytest）

**现有基础**：
- 17 个测试文件（`tests/` 目录）
- 覆盖：路由、验证、Sympy 集成、OCR 流程、预算管理等

**扩展策略**：
- 为新功能添加单元测试
- 为新 API 端点添加集成测试
- 使用 Mock 避免真实 LLM 调用

### 5.2 前端测试（Playwright）

**初始化**：
- 创建 `playwright.config.ts`
- 设置测试环境（localhost:8000）
- 配置测试报告

**测试用例**：
- E2E 流程测试（用户操作 → 验证结果）
- 组件交互测试（按钮点击、表单提交）
- 视觉回归测试（可选）

### 5.3 LLM 调用测试

**Mock 策略**：
- 使用 `unittest.mock` Mock LLM 响应
- 提供预设响应（正常、错误、超时等场景）

**真实 API 调用**：
- 仅在最终验证时使用
- 限制调用次数（成本控制）
- 记录调用日志

### 5.4 测试覆盖要求

- **功能测试**：覆盖所有用户可见功能
- **边界测试**：空输入、非法输入、极端值
- **错误处理**：API 失败、网络错误、超时
- **边缘情况**：并发访问、资源耗尽

---

## 6. 调试策略

### 6.1 日志收集

**前端日志**：
- Console logs（info/warn/error）
- Network errors（failed requests）
- Stack traces

**后端日志**：
- Python logging（INFO/WARNING/ERROR）
- Exception stack traces
- FastAPI request/response logs

### 6.2 错误定位流程

```
测试失败
    ↓
收集日志（前端 + 后端）
    ↓
systematic-debugging skill 分析
    ├─ 生成假设
    ├─ 验证假设
    ├─ 定位根因
    └─ 生成修复方案
    ↓
    问题类型？
    ├─ 简单 bug → 自动修复
    ├─ 架构问题 → 向用户报告
    └─ 安全问题 → 向用户报告
```

### 6.3 自动重试策略

- **重试次数**：1-2 次
- **触发条件**：简单 bug（拼写错误、逻辑错误）
- **复杂问题**：立即调用 systematic-debugging 深入分析
- **无法解决**：向用户报告，请求辅助测试

---

## 7. 质量标准

### 7.1 代码质量（requesting-code-review）

| 检查项 | 标准 |
|--------|------|
| 代码风格 | 符合项目规范（PEP 8, ESLint 等） |
| 代码复杂度 | 函数行数 < 100，圈复杂度 < 10 |
| 注释完整性 | 复杂逻辑有注释 |
| 命名规范 | 变量/函数名清晰准确 |
| 错误处理 | 所有异常都有处理 |
| 架构合理性 | 符合 SOLID 原则 |
| 安全性检查 | 无 SQL 注入、XSS 等常见漏洞 |

### 7.2 功能验证（verification-before-completion）

| 检查项 | 标准 |
|--------|------|
| 功能完整性 | 所有需求都实现 |
| 测试覆盖率 | > 80% |
| 边缘情况 | 无未处理的边缘情况 |
| 性能指标 | 满足 SLA（响应时间、错误率） |
| 回归测试 | 现有功能未破坏 |
| 可交付性 | 可以安全交付给用户 |

### 7.3 用户友好性

| 指标 | 目标 |
|------|------|
| 错误提示清晰度 | 用户能理解错误原因 |
| 操作流程直观性 | 3 步内完成核心操作 |
| 帮助文档完整性 | 关键功能有说明 |
| 响应式设计 | 支持桌面 + 移动端 |

### 7.4 性能指标

| 层级 | 指标 | 目标 |
|------|------|------|
| 前端 | 页面加载时间 | < 2s |
| 前端 | Console errors | 0 |
| 前端 | 交互响应时间 | < 100ms |
| 后端 | API 响应时间 | < 1s |
| 后端 | 5xx 错误率 | 0% |
| 后端 | 4xx 错误率 | < 1% |

---

## 8. 交付报告结构

```markdown
# 功能交付报告

## 1. 功能概述
- **需求描述**: {用户原始需求}
- **技术路线**: {实现方案概述}

## 2. 实现细节
### 2.1 文件修改清单
| 文件 | 改动类型 | 行数变化 |
|------|---------|---------|
| `web/app.py` | 修改 | +10 -5 |
| `web/static/app.js` | 新增 | +250 |

### 2.2 新增文件清单
- `web/static/logs.css` (新样式)
- `tests/test_logs_module.py` (新增测试)

### 2.3 关键设计决策
- **决策 1**: {描述}
  - 方案 A: ...
  - 方案 B: ...
  - 选择方案 B 的理由: ...

## 3. 代码质量审查
### 3.1 Code Review (requesting-code-review)
- **优点**: {代码的优点}
- **缺点**: {存在的问题}
- **改进建议**: {建议}
- **审查结论**: {通过/需要修改}

### 3.2 架构审查
- **设计模式使用**: {是否使用了合适的设计模式}
- **可扩展性**: {是否易于扩展}
- **安全性**: {是否有安全漏洞}

## 4. 测试结果
### 4.1 测试覆盖率
- 后端: 82% (pytest)
- 前端: 75% (Playwright)

### 4.2 测试用例
| 用例 | 类型 | 结果 |
|------|------|------|
| logs-page-load | E2E | PASS |
| logs-select-run | 集成 | PASS |
| logs-render-state | 单元 | PASS |

### 4.3 性能指标
- 页面加载: 1.2s ✅
- API 响应: 350ms ✅

### 4.4 最终验证 (verification-before-completion)
- 功能正确性: ✅
- 边缘情况: ✅
- 回归测试: ✅
- 可交付性: ✅

## 5. 问题与修复
### 问题 1: TypeError: Cannot read property 'textContent' of null
- **现象**: 点击 logs 页面时控制台报错
- **根因**: DOM 元素未初始化时访问
- **修复方案**: 添加 null 检查
- **验证**: 修复后测试通过

### 问题 2: SSE 流在 30s 后断开
- **现象**: 长时间运行的 LLM 调用导致流中断
- **根因**: `_with_heartbeat` 使用 `asyncio.wait_for` 超时取消异步生成器
- **修复方案**: 重写为 `asyncio.wait` + `asyncio.ensure_future`
- **验证**: 修复后长时间调用正常

## 6. 用户操作指南
### 6.1 如何使用新功能
1. 访问 `#logs` 页面
2. 从下拉列表选择历史记录
3. 切换 4 个 tab 查看不同信息

### 6.2 已知限制
- 下拉列表最多显示 100 条记录
- 大量工具调用时渲染可能较慢

## 7. 后续建议
- 考虑分页加载 run 列表
- 添加日志搜索功能
- 优化大量数据的渲染性能
```

---

## 9. Skill 接口设计

### 9.1 入口函数

```javascript
function autonomousFeatureDeveloper(userRequirement) {
    // 1. 需求分析
    const spec = requirementAnalyzer.analyze(userRequirement);
    
    // 2. 计划生成
    const plan = planGenerator.generate(spec);
    
    // 3. 代码实现
    const results = taskScheduler.execute(plan);
    
    // 4. Code Review
    const codeReview = qualityReviewer.codeReview(results);
    while (!codeReview.passed) {
        const fixes = codeReview.suggestions;
        results = applyFixes(results, fixes);
        codeReview = qualityReviewer.codeReview(results);
    }
    
    // 5. 测试与调试
    const testResults = testExecutor.run(results);
    while (!testResults.passed) {
        const fix = debugAgent.debug(testResults.errors);
        if (fix.success) {
            results = applyFix(results, fix);
            testResults = testExecutor.run(results);
        } else {
            reportToUser(fix.reason);
            break;
        }
    }
    
    // 6. 最终验证
    const verification = finalVerifier.verify(results);
    while (!verification.passed) {
        const fixes = verification.issues;
        results = applyFixes(results, fixes);
        verification = finalVerifier.verify(results);
    }
    
    // 7. 交付报告
    const report = reportGenerator.generate({
        spec, plan, results, codeReview, testResults, verification
    });
    
    return report;
}
```

### 9.2 子智能体 Prompt 模板

**Task 实现子智能体**：
```
你是一个子智能体，负责实现一个具体的开发任务。

任务描述:
{task_description}

相关上下文:
{context}

工作目录:
{working_directory}

要求:
1. 按照任务描述完成代码实现
2. 遵循项目代码风格
3. 确保不破坏现有功能
4. 返回结构化结果:
   - status: "DONE" | "DONE_WITH_CONCERNS" | "NEEDS_CONTEXT" | "BLOCKED"
   - files_modified: [{path, changes}]
   - concerns: string[] (可选)
   - context_needed: string (可选)
   - blocker: string (可选)
```

---

## 10. 配置参数

| 参数 | 默认值 | 说明 |
|------|-------|------|
| `max_subagent_retries` | 2 | 子智能体重试次数 |
| `token_compression_threshold` | 0.7 | 触发压缩的 token 比例 |
| `test_after_critical_task` | true | 关键 Task 后是否立即测试 |
| `llm_mock_enabled` | true | 是否 Mock LLM 调用 |
| `final_llm_call_enabled` | true | 最终验证时是否使用真实 API |
| `code_review_enabled` | true | 是否启用 Code Review |
| `final_verification_enabled` | true | 是否启用最终验证 |

---

## 11. 依赖技能

| 技能 | 用途 | 必需 |
|------|------|------|
| brainstorming | 需求分析 | ✅ |
| writing-plans | 计划生成 | ✅ |
| subagent-driven-development | 任务调度 | ✅ |
| test-driven-development | 后端测试 | ✅ |
| webapp-testing | 前端测试 | ✅ |
| systematic-debugging | 调试 | ✅ |
| requesting-code-review | Code Review | ✅ |
| verification-before-completion | 最终验证 | ✅ |
| compress | 上下文管理 | ✅ |
| writing-skills | Skill 创建（元能力） | ✅ |

---

## 12. 使用示例

```
用户: "我想添加一个用户偏好设置功能，让用户可以自定义主题颜色、字体大小、默认科目等。"

主智能体:
1. 需求分析器分析需求 → 生成规格文档
2. 计划生成器生成 tasks:
   - Task 1: 设计数据库 schema
   - Task 2: 实现后端 API
   - Task 3: 实现前端 UI
   - Task 4: 添加设置页面
   - Task 5: 编写测试
3. 任务调度器派发 tasks
4. Code Review (requesting-code-review)
5. 测试执行器运行测试
6. 调试代理修复问题
7. 最终验证 (verification-before-completion)
8. 报告生成器生成交付报告
9. 向用户交付功能 + 报告
```

---

## 13. 限制与已知问题

### 13.1 限制
- 需要现有测试框架（pytest + Playwright）
- LLM 调用测试依赖 Mock，可能无法完全覆盖真实场景
- 复杂架构问题需要用户介入
- 安全相关操作需要用户确认
- 系统级决策需要用户介入

### 13.2 已知问题
- 子智能体初始化有开销（~1-2s）
- 大规模重构可能超出上下文容量
- 并发测试可能不稳定（需顺序运行）

---

## 14. 未来改进方向

- 支持更多技术栈（React、Vue、Django 等）
- 增强自动化修复能力（解决更复杂的 bug）
- 引入性能基准测试
- 支持多语言项目
- 集成 CI/CD 流程
- 增强并发测试能力

---

## 15. 设计审查清单

- [x] 覆盖用户所有需求
- [x] 使用 Master-Slave 架构
- [x] 明确子智能体按需创建策略
- [x] 混合测试模式（关键 Task + 最终全量）
- [x] 自动重试 + systematic-debugging 策略
- [x] 交付标准明确（代码质量 + 功能验证 + 用户友好性）
- [x] 上下文管理策略清晰
- [x] 交付报告结构完整
- [x] 使用 requesting-code-review + verification-before-completion
- [x] 依赖技能列表明确
- [x] 使用示例清晰

---

**设计文档完成**

---
*文档版本: 1.0*
*创建日期: 2026-05-09*
*适用项目: Stem_Tutor (FastAPI + 原生 JS)*
