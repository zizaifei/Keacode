# Keacode

**Keacode**（原 mewcode）是一个轻量级终端 AI 编程助手（Coding Agent），基于 **ReAct 架构**驱动 LLM 自主完成编程任务，使用 **Java 21** 实现。

## 特性

- **ReAct 架构**：LLM 循环执行"思考 → 行动 → 观察"直到完成任务
- **五层分层架构**：支持多模型接入、MCP 工具扩展与多 Agent 协作
- **MCP 工具延迟加载**：上百个工具场景下，工具描述 Token 占用减少 85%
- **两层上下文压缩**：支持 8 小时以上连续编程会话不丢失关键上下文
- **五层安全隔离**：单次会话权限弹窗从平均 30 次降至 5 次以内；可选 OS 级沙箱支持全自动模式
- **多 Agent 协作**：文件级隔离 + 并行，跨文件重构任务耗时降低约 60%
- **评测驱动**：基于 SWE-bench-Live 数据集搭建自动化评测流水线，上下文信息保留率从 17% 提升至 100%

## 技术栈

- Java 21 / Gradle
- MCP（Model Context Protocol）
- ReAct 智能体架构
- Multi-Agent 协作

## 构建

```bash
./gradlew build
```

## 快速开始

```bash
./gradlew run
```

## 项目结构

```
src/main/java/com/mewcode/
├── agent/          # Agent 核心（ReAct 循环、流式执行）
├── command/        # 命令行交互
├── compact/        # 上下文压缩
├── config/         # 配置加载（模型/Provider/MCP/Sandbox）
├── conversation/   # 会话管理
├── llm/            # LLM 客户端（Anthropic/OpenAI/兼容）
├── mcp/            # MCP 工具管理
├── memory/         # 跨会话记忆
├── permission/     # 权限确认（五层安全隔离）
├── sandbox/        # OS 级沙箱
├── skill/          # Skill 系统
├── teams/          # 多 Agent 协作
└── tool/           # 工具实现
```
