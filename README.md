<div align="center">
  <img src="HMCL/src/main/resources/assets/img/icon@8x.png" alt="HMCL-AE" width="80" />

  # HMCL-AE

  **内置 AI Agent 的 Minecraft 启动器，基于 Hello Minecraft! Launcher。**

  [下载](https://github.com/LeeWikie/HMCL-AE/releases/latest) · [更新日志](CHANGELOG.md) · [问题反馈](https://github.com/LeeWikie/HMCL-AE/issues) · [English (earlier version)](docs/README.md)

  <sub>v0.1.1-alpha · Java 17+ · Windows / macOS / Linux / FreeBSD · GPLv3</sub>
</div>

在 HMCL-AE 里，你可以让 Agent 安装 Minecraft 和模组、检查崩溃报告，或备份一个存档。Agent 通过工具调用读取所选实例的版本、加载器和文件，再调用 HMCL 的安装、下载或崩溃分析能力。对话界面会显示它调用了哪些工具，以及工具返回的结果。

## 快速开始

1. 从 [GitHub Releases](https://github.com/LeeWikie/HMCL-AE/releases/latest) 下载对应文件。Windows 可双击运行 `.exe`，其他平台可用 Java 17 或更新版本运行下载的 `.jar`。

   ```bash
   java -jar HMCL-0.1.1-alpha.jar
   ```

2. 打开侧栏 **AI 助手 → AI 设置 → 模型服务**，选择协议并填写 API 端点、API Key 和模型名。支持 **OpenAI 兼容接口**和 **Anthropic Messages API**。如需执行工具，请选择支持工具调用的模型。
3. 回到对话框，先试一句「列出我已安装的 Minecraft 实例，并告诉我各自的版本和加载器」。

AI 功能使用你配置的模型服务，API 费用由该服务商决定。项目未预置可直接使用的模型。

## Agent 能做什么

| 场景 | 示例请求 | Agent 可调用的工具 |
| --- | --- | --- |
| 安装游戏和模组 | 「建一个 Minecraft 1.21.1 的 Fabric 实例，装上兼容的 Sodium。」 | 查询游戏和加载器版本，从 Modrinth 或 CurseForge 查找兼容模组，调用 HMCL 安装。 |
| 排查崩溃 | 「看一下这个实例最近的崩溃报告，先告诉我可能原因。」 | 读取日志和崩溃报告，调用 HMCL 的已知错误匹配器，将诊断结果与日志线索一起返回。 |
| 管理实例和存档 | 「给这个生存存档建个备份，再列出已有备份。」 | 查看实例和世界、创建或恢复备份，也可管理资源包、光影和模组。 |

## Agent 架构

### 一次请求如何执行

选中实例后，启动器把该实例的上下文和可用工具交给模型。模型可以直接回复，也可以给出带参数的工具调用。项目在本地检查权限、执行获准的调用，再将结果送回模型，由模型决定下一步。工具失败或被拦截时，模型可以收到结构化的失败原因。

```mermaid
flowchart TD
    A["用户请求与实例上下文"] --> B["调用模型"]
    B --> C{"模型请求工具？"}
    C -->|否| D["显示回复"]
    C -->|是| E{"执行策略放行？"}
    E -->|是| F["执行 HMCL 或 MCP 工具"]
    E -->|否| G["返回阻断原因"]
    F --> H["回传工具结果"]
    G --> H
    H --> B
```

### 技术栈与源码入口

| 层 | 实现 |
| --- | --- |
| 桌面与构建 | Java 17+、JavaFX、Gradle Kotlin DSL。聊天、设置、工具活动和审批交互集成在 [HMCL 启动器模块](HMCL/src/main/java/org/jackhuang/hmcl/ui/ai)中。 |
| 模型接入 | [LangChain4j](https://github.com/langchain4j/langchain4j) 提供 OpenAI、Anthropic 的普通与流式模型客户端，以及 JDK HTTP 客户端。[模型工厂](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/langchain4j/LangChain4jModelFactory.java) · [依赖版本](gradle/libs.versions.toml) |
| Agent 编排 | [ChatAgent](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/agent/ChatAgent.java) 管理对话与上下文，[LangChain4jChatAdapter](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/langchain4j/LangChain4jChatAdapter.java) 实现多轮工具调用和结果回传。 |
| 工具与审批 | [ToolRegistry](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/tools/ToolRegistry.java) 注册工具，[AiExecutionPolicy](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/tools/AiExecutionPolicy.java) 判断是否允许执行。[Minecraft 工具](HMCL/src/main/java/org/jackhuang/hmcl/ui/ai/tools)复用 HMCL 的实例、仓库和下载服务。 |
| 扩展与诊断 | [MCP 客户端](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/mcp/McpClientManager.java) 使用 LangChain4j MCP，通过 stdio 或 Streamable HTTP 接入外部工具。项目还支持按需加载 [Skills](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/skills) 和记录 [JSONL Trace](HMCLAI/src/main/java/org/jackhuang/hmcl/ai/trace/TraceRecorder.java)。 |

[HMCLAI](HMCLAI) 承载 Agent 核心，[HMCL](HMCL) 承载桌面界面和 Minecraft 工具，[HMCLCore](HMCLCore) 提供游戏管理、下载和崩溃分析，[HMCLBoot](HMCLBoot) 负责启动引导。

### 执行权限与诊断

- **Auto、Manual、yolo** 控制工具需要多少人工确认。开启 **Plan** 后，Agent 可以先做只读调查，写入、安装、删除和启动等操作会等到你批准计划。无人值守时，危险操作会被拦截。
- **Trace** 记录模型请求、响应和工具调用，默认保存在本地，可在 AI 设置中关闭。模型服务会收到生成回复所需的对话和工具上下文，其中可能包含游戏日志或文件内容。
- **Alpha 阶段**的接口和行为可能变化。多步任务的执行质量取决于模型及其工具调用能力。涉及存档修改或删除时，请先备份并核对审批内容。

## 从源码构建

需要 **JDK 17 或更新版本**。仓库自带 Gradle Wrapper。

```bash
git clone https://github.com/LeeWikie/HMCL-AE.git
cd HMCL-AE
./gradlew :HMCL:run
./gradlew :HMCL:makeExecutables
```

Windows 使用 `gradlew.bat` 执行相同任务。打包后，`.jar`、`.exe` 和 `.sh` 文件位于 `HMCL/build/libs/`。

可以用下面的命令运行 Agent 和启动器模块的测试。

```bash
./gradlew :HMCLAI:test :HMCL:test
```

欢迎通过 [Issues](https://github.com/LeeWikie/HMCL-AE/issues) 反馈问题。提交 Agent 问题时，可附上模型名、复现步骤和检查过的日志片段。

## 许可与致谢

HMCL-AE 是 [Hello Minecraft! Launcher](https://github.com/HMCL-dev/HMCL) 的衍生项目，采用 [GPLv3](LICENSE) 分发。分发修改版时，应以合理方式修改软件名称或版本号以区分原版，并保留软件显示的版权声明。

感谢 HMCL 及其贡献者。
