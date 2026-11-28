# MCP 与 TIA Portal MCP：学习笔记

本文用于理解本项目中的 MCP、stdio、SSE、AI Agent、MCP Host、MCP Client、MCP Server，以及它们如何通过 Siemens Openness 操作 TIA Portal。

## 1. 整体关系

```text
用户自然语言需求
        ↓
AI 模型 / AI Agent
        ↓ 工具调用意图
AI Host（例如 Cursor、VS Code、Claude Desktop）
        ↓ 内置 MCP Client
MCP Protocol
        ↓
MCP Server（本项目中的 TiaMcpServer.exe）
        ↓
MCP 工具封装（McpServer）
        ↓
Portal 封装
        ↓
Siemens Openness PublicAPI
        ↓
TIA Portal V20 / V21
        ↓
PLC / HMI 工程
```

一句话概括：

- AI负责理解需求并决定调用什么工具。
- AI Host负责承载Agent、显示和批准工具、管理连接。
- MCP Client负责通过MCP协议与Server通信。
- MCP Server负责暴露工具并执行能力。
- Portal封装负责把工具映射到TIA Portal工程操作。

严格说法是：AI模型不是MCP协议中的Client；真正的协议角色是Host内部的MCP Client。

日常说法可以简化为：

```text
AI Agent是客户端
MCP Server是服务器
```

## 2. MCP 是什么

MCP（Model Context Protocol）是一套让AI应用发现和调用外部能力的标准协议。

MCP主要定义：

- 初始化和能力协商
- JSON-RPC 2.0消息格式
- 工具发现：`tools/list`
- 工具调用：`tools/call`
- 资源、提示词和通知等能力
- stdio、HTTP等传输方式
- 错误、取消和会话语义

MCP不是：

- 西门子TIA Portal协议
- PLC编程语言
- 工程编译器
- 自动推理或规划标准
- 确保AI不会犯错的机制

本项目的领域能力由下列内容实现：

```text
C# MCP工具方法
→ Portal封装
→ Siemens Openness API
→ TIA Portal工程对象
```

MCP负责“如何发现和调用工具”，并不直接理解TIA工程。

## 3. MCP Host、Client、Server

### MCP Host

Host是承载AI Agent和多个MCP连接的应用，例如：

- Cursor
- VS Code
- Claude Desktop
- Claude Code
- 自定义Web或桌面应用

Host负责：

- 管理用户会话和上下文
- 向模型提供工具列表
- 启动或连接MCP Server
- 控制工具审批和授权
- 接收工具结果并交给模型
- 管理超时、取消和多个MCP连接

一个Host可以连接多个Server：

```text
VS Code
├── TIA MCP Server
├── Git MCP Server
└── Database MCP Server
```

### MCP Client

MCP Client是Host内部负责实现MCP协议的组件。

它负责：

- 启动或连接Server
- 发送`initialize`
- 请求`tools/list`
- 转发模型选择的工具调用
- 接收JSON-RPC响应
- 处理Session、超时和取消
- 将执行结果返回Host或模型

### MCP Server

MCP Server提供能力并执行工具。

本项目中：

```text
TiaMcpServer.exe
```

就是MCP Server进程。

它负责：

- 暴露MCP工具
- 描述工具参数和用途
- 校验参数
- 执行只读策略和安全策略
- 调用TIA相关C#方法
- 通过Openness操作TIA
- 返回编译、导入、保存等结构化结果

## 4. AI Agent与MCP的关系

AI Agent负责：

- 理解自然语言需求
- 分解任务
- 查看工具定义
- 决定调用什么工具
- 组织工具参数
- 阅读工具返回值
- 决定下一步或修正参数
- 向用户总结结果

典型执行流程：

```text
用户：创建一个启停工程并编译
        ↓
Agent理解需求
        ↓
Agent选择ScaffoldProject工具
        ↓
Agent生成工具参数
        ↓
Host中的MCP Client发送工具调用
        ↓
MCP Server执行工具
        ↓
Server返回编译、保存和对象创建结果
        ↓
Agent决定任务是否完成
```

模型不直接执行：

```csharp
McpServer.CompileAndDiagnosePlc("PLC_1")
```

模型只是决定调用哪一个工具并生成参数；Host和MCP Client负责协议传输，Server负责执行代码。

## 5. stdio是什么

stdio表示：

```text
stdin  = 标准输入
stdout = 标准输出
stderr = 标准错误输出
```

MCP Host启动MCP Server子进程，通过管道通信：

```text
Host中的MCP Client
  | stdin：发送JSON-RPC
  v
TiaMcpServer.exe
  | stdout：返回JSON-RPC
  v
Host中的MCP Client

stderr：日志和诊断信息
```

典型stdio配置：

```json
{
  "mcpServers": {
    "tia-portal": {
      "command": "D:\\TIA\\TiaMcpServer.exe",
      "args": []
    }
  }
}
```

stdio调用示例：

```text
客户端向stdin写入：
{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}

Server向stdout写入：
{"jsonrpc":"2.0","id":1,"result":{"tools":[...]}}
```

stdio要求：

- 每条JSON-RPC消息独占一行
- 消息使用UTF-8
- 消息由换行符分隔
- `stdout`只能传MCP协议消息
- 日志、启动提示和调试信息写入`stderr`
- 管道断开意味着会话结束

本项目会强制设置：

```csharp
Console.InputEncoding = utf8NoBom;
Console.OutputEncoding = utf8NoBom;
```

stdio特点：

- 通信简单
- 不需要HTTP端口
- 天然适合本地桌面应用
- 不适合直接暴露到公网
- 进程生命周期由MCP Host管理

## 6. SSE是什么

SSE（Server-Sent Events）是基于HTTP的服务器事件流协议。

典型响应：

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream

event: message
data: {"jsonrpc":"2.0","id":1,"result":{}}

```

基本事件格式：

```text
event: <事件类型>
data: <数据>
id: <可选事件ID>
retry: <可选重连间隔>

空行表示事件结束
```

SSE不改变MCP角色：

- Host仍然运行MCP Client
- TiaMcpServer仍然是MCP Server
- SSE只是MCP Client与MCP Server之间的HTTP传输方式
- AI模型仍然不直接操作SSE或TIA

现代MCP推荐使用Streamable HTTP，常见端点包括：

```text
POST /mcp
GET /mcp
DELETE /mcp
```

本项目实现了：

```text
POST /mcp
GET /mcp/health
DELETE /mcp
GET /
```

如果HTTP请求要求：

```text
Accept: text/event-stream
```

响应会按SSE事件包装；否则可以返回普通JSON。

HTTP启动示例：

```powershell
TiaMcpServer.exe `
  --transport http `
  --http-prefix http://127.0.0.1:8765/ `
  --http-api-key secret
```

HTTP模式需要处理：

- `Content-Type`
- `Accept`
- `Origin`
- MCP协议版本
- `Mcp-Session-Id`
- API Key或Bearer认证
- 请求超时
- 请求体大小限制
- 并发请求和响应匹配
- SSE响应格式
- 非本地连接限制

本项目的安全规则包括：

- 回环地址可以不设置API Key
- 非回环监听必须设置API Key
- 支持`Authorization: Bearer <secret>`
- 支持`X-API-Key: <secret>`
- 支持`TIA_MCP_HTTP_API_KEY`
- 非本地Origin被拒绝
- 超时后返回504并发送取消通知

## 7. JSON-RPC与MCP请求

MCP基于JSON-RPC 2.0。

请求示例：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

响应示例：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": []
  }
}
```

工具调用示例：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "CompileAndDiagnosePlc",
    "arguments": {
      "softwarePath": "PLC_1"
    }
  }
}
```

JSON-RPC要求：

- 请求或响应必须包含`jsonrpc`
- 请求可包含唯一`id`
- 没有`id`的请求是通知
- 响应必须对应请求`id`
- 成功响应使用`result`
- 失败响应使用`error`
- 并发请求不能串线或混淆响应

本项目的HTTP实现通过：

```text
JsonRpcResponseRouter
```

根据请求ID匹配响应。

## 8. MCP生命周期

典型生命周期：

### 8.1 连接

通过stdio启动进程，或者通过HTTP连接端点。

### 8.2 初始化

Client发送：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {},
    "clientInfo": {
      "name": "ExampleHost",
      "version": "1.0.0"
    }
  }
}
```

Server返回：

- 协议版本
- Server名称和版本
- 能力声明
- 可选握手说明

### 8.3 初始化通知

初始化成功后，Client发送：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

### 8.4 能力发现

常见方法：

```text
tools/list
resources/list
prompts/list
```

本项目主要实现：

```text
tools/list
tools/call
```

### 8.5 工具调用

```text
Agent决定工具
→ Host转交MCP Client
→ tools/call
→ MCP Server执行
→ 返回result或error
→ Agent继续决策
```

### 8.6 关闭

- stdio：关闭管道或终止进程
- HTTP：发送DELETE或结束Session
- 进程内部再执行TIA断开和资源释放

## 9. 工具发现和工具调用

工具通常包含：

```text
name
title
description
inputSchema
outputSchema
annotations
```

本项目主要基于：

```text
McpServerToolAttribute
方法参数类型
Description特性
静态C#方法
```

声明工具的方式类似：

```csharp
[McpServerTool(Name = "GetState")]
public static ResponseState GetState()
{
    // 获取TIA状态
}
```

工具调用流程：

```text
收到tools/call
→ 根据名称查找工具
→ 检查参数名和类型
→ 执行参数诊断
→ 检查只读策略
→ 检查危险工具策略
→ 调用C#静态方法
→ 调用Portal或Siemens Openness
→ 返回MCP响应
```

## 10. MCP工具列表档位

本项目的工具使用Lite和Full两种档位。

默认Lite只列出核心工具：

```text
Bootstrap
GetState
Connect
ScaffoldProject
PlcBuildAndImport
CompileAndDiagnosePlc
SaveProject
...
```

其余工具通过：

```text
FindTools("watch table")
CallTool("ExportPlcWatchTable", "{...}")
```

动态发现和调用。

Lite档位主要解决：

- 降低工具Schema的上下文长度
- 防止弱模型面对大量工具而选错
- 避免VS Code/Copilot的128工具限制
- 避免某些宿主的100工具限制

Full档位可以暴露完整工具清单，但只有宿主支持大量工具时才建议使用。

档位只是决定哪些工具出现在`tools/list`中，不是写保护。

## 11. MCP工具注解和安全保护

工具注解可表达：

```text
readOnlyHint
 destructiveHint
 idempotentHint
 openWorldHint
```

这些注解可以帮助Host决定：

- 是否自动批准
- 是否询问用户
- 是否允许重试
- 是否是破坏性操作

本项目额外实现了：

```text
ReadOnlyPolicy
ToolSafety
ReflectionInvokeSafety
```

危险工具通常包括：

```text
DownloadToPlc
GoOnline
SetWatchTableModifyValue
DeletePlcBlock
DeletePlcType
DeletePlcTagTable
DeleteDevice
```

危险工具不能只依靠描述提示或Lite隐藏来保护；Server还会直接拒绝不安全调用。

部分危险工具不能通过泛用`CallTool`桥接，必须由Host直接调用它们，以便用户看到准确的批准名称。

## 12. stdio与SSE的选择

| 场景 | 推荐传输 |
|---|---|
| Cursor本地MCP | stdio |
| VS Code本地MCP | stdio |
| Claude Desktop | stdio |
| Claude Code | stdio |
| 自定义本地脚本 | stdio或HTTP |
| 自定义Web应用 | HTTP |
| MCP远程/内部服务 | HTTP + API Key |
| HTTP流式事件 | SSE或SSE响应格式 |

本项目支持：

- stdio
- HTTP JSON
- SSE包装响应
- CLI直接调用

## 13. MCP调用结果如何执行TIA操作

AI工具调用只是第一步。

完整调用链可以分为：

```text
Agent生成工具调用
        ↓
MCP JSON-RPC传输
        ↓
McpServer查找C#工具
        ↓
参数诊断和安全策略
        ↓
Portal封装调用Openness对象
        ↓
TIA工程在内存中创建或修改对象
        ↓
编译、保存或导出
        ↓
结构化诊断结果返回
        ↓
Agent决定修正、继续或停止
```

例如编译：

```text
tools/call CompileAndDiagnosePlc
→ McpServer.CompileAndDiagnosePlc
→ Portal.CompileSoftware
→ TIA Openness编译
→ 返回ErrorCount和WarningCount
→ MCP返回JSON-RPC result
→ Agent读取编译结果
→ 决定保存、修正或停止
```

例如创建完整工程：

```text
tools/call ScaffoldProject
→ 解析JSON spec
→ 创建工程
→ 添加PLC和HMI硬件
→ 创建UDT/DB/变量表
→ 导入SCL/LAD
→ 创建HMI画面和变量
→ 编译PLC和HMI
→ 保存工程
→ 返回每一步的状态和错误数
```

## 14. MCP标准化与项目自定义内容

### MCP标准化内容

- initialize握手
- JSON-RPC 2.0
- tools/list
- tools/call
- 通知和取消
- 工具名称和参数Schema
- stdio传输
- HTTP传输
- SSE事件格式
- MCP Session头
- 错误响应
- 协议版本协商

### 本项目自定义内容

- `[L0]`、`[L1]`、`[L2]`工具分层
- Lite/Full工具档位
- `FindTools`和`CallTool`动态工具桥接
- `dryRun`离线验证
- 只读模式
- 危险工具直接调用限制
- 工程路径读回规则
- 真实PLC/HMI软件路径检查
- SCL、LAD、S7DCL和XML规范
- HMI designJson和变量绑定规范
- 编译、回读和保存流程
- V20/V21自动路由
- 用户打开工程保护
- TIA环境Doctor诊断
- VCI Git版本控制工作流

例如：

```json
{
  "projectName": "MotorDemo",
  "plcName": "PLC_1",
  "plcFamily": "S7-1500",
  "compile": true,
  "save": true
}
```

不是通用MCP标准格式。

MCP负责传输JSON；只有本项目的C#工具和Portal实现才能理解spec并操作TIA。

## 15. 项目如何降低AI执行错误

MCP不能保证模型每次都正确理解或正确执行任务。

本项目通过以下机制降低风险：

### 参数诊断

检查：

- 缺少参数
- 参数名拼写
- 参数大小写
- 常见别名
- 参数类型
- 重复参数

### Read-before-write

推荐顺序：

```text
Bootstrap
→ Connect
→ GetProjectTree
→ 从真实工程树读取PLC/HMI路径
→ dryRun校验
→ 最小修改
→ 编译
→ 回读
→ 保存
```

禁止猜测：

- `PLC_1`
- `HMI_RT_1`
- 块名称
- 变量表名称
- Device名称

除非这些值确实由工程树或工具结果回读得到。

### dryRun

复杂项目工具支持：

```json
{
  "dryRun": true
}
```

dryRun只验证：

- spec结构
- 必要文件
- 参数冲突
- 模板引用
- 必需对象

不会实际创建工程或修改TIA。

### 工程保护

OpenProject和CreateProject默认拒绝关闭用户已有工程。

只有明确传入：

```text
closeForeignProject=true
```

并且经过用户同意后，才允许关闭用户工程。

### 编译和回读

不能只依据“方法没有抛异常”判断成功。

项目会尝试读取：

- PLC错误数
- PLC警告数
- 编译状态
- 块是否存在
- 块属性是否一致
- HMI变量绑定是否已回读
- HMI屏幕是否真实创建

只有真正读回数据后，才能报告成功。

### 只读模式

启动：

```powershell
TiaMcpServer.exe --read-only
```

或设置：

```powershell
$env:TIA_MCP_READ_ONLY = "1"
```

只读模式拒绝：

- 创建和修改工程
- 导入和删除
- 编译和保存
- 下载到CPU
- 修改CPU状态
- 修改变量值
- 未知反射调用

只读模式不仅是隐藏工具，而是在Server端强制拒绝执行。

### 危险操作批准

以下操作需要额外小心：

- DownloadToPlc
- GoOnline
- SetWatchTableModifyValue
- 删除块、类型、变量表或设备
- 修改或关闭用户工程

这些操作应直接暴露为具体工具，而不是让模型通过泛用CallTool隐藏执行。

## 16. MCP不能保证的内容

MCP不能保证：

- 模型一定理解用户需求
- 参数一定存在于真实工程
- PLC逻辑一定符合现场工艺
- HMI地址一定正确
- 编译一定没有业务逻辑问题
- 下载一定不会影响现场设备
- 工程一定符合客户规范
- 工程一定符合工业安全标准

模型本质上是生成合理文本和结构化参数的推理系统，不是形式化TIA工程证明器。

## 17. TIA Openness明确不能覆盖的部分

本项目文档列出的常见限制包括：

- 读取或修改CPU RUN/STOP/STARTUP状态
- 读取CPU故障或诊断缓冲区
- 清除或取消Force
- 自动触发Safety F-CPU编译
- 某些安全或专有硬件配置
- 替代现场安全回路验证
- 替代工程师对工艺逻辑的确认
- 自动证明程序符合现场IEC或Safety规范

这些操作必须在TIA UI、现场通信或人工验证中处理。

## 18. 最终执行链

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as AI Agent
    participant H as MCP Host
    participant C as MCP Client
    participant S as MCP Server
    participant P as Portal封装
    participant O as Siemens Openness
    participant T as TIA Portal

    U->>A: 描述工程需求
    A->>H: 决定调用工具
    H->>C: 将工具调用交给MCP Client
    C->>S: JSON-RPC tools/call
    S->>S: 参数诊断和安全检查
    S->>P: 调用业务工具方法
    P->>O: 调用Siemens API
    O->>T: 创建、导入、编译或保存
    T-->>O: 工程对象和诊断结果
    O-->>P: .NET对象或异常
    P-->>S: 结构化业务结果
    S-->>C: JSON-RPC result/error
    C-->>H: 工具执行结果
    H-->>A: 结果和上下文
    A-->>U: 解释结果并决定下一步
```

核心结论：

```text
stdio或SSE只负责Host中的MCP Client与MCP Server之间的通信。

MCP负责工具发现、参数传输、错误和会话协议。

Agent负责决定调用哪个工具。

MCP Server负责将工具调用转换为TIA业务操作。

Siemens Openness负责操作TIA工程。

编译、回读、保存、只读模式和人工确认负责降低执行风险。
```

## 19. 本项目中的推荐学习顺序

1. 阅读根目录`README.zh-CN.md`。
2. 阅读`docs/README.md`了解文档导航。
3. 阅读`tools/tiaportal-mcp/skill/SKILL.md`了解工具使用规范。
4. 阅读`docs/CLI_quickstart.md`理解CLI执行方式。
5. 阅读`McpServer.cs`理解工具声明。
6. 阅读`McpServer.Profile.cs`理解Lite/Full工具档位。
7. 阅读`ReadOnlyPolicy.cs`理解只读模式。
8. 阅读`ToolBridge.cs`理解FindTools/CallTool。
9. 阅读`Portal.cs`和`Portal.*.cs`理解TIA对象封装。
10. 阅读`Engineering.cs`理解V20/V21程序集解析。
11. 阅读`HttpMcpServer.cs`理解HTTP/SSE实现。
12. 阅读测试项目理解参数、安全和回归验证。

## 20. 快速参考

```text
stdio：本地进程管道传输JSON-RPC
SSE：HTTP服务器事件流传输响应或通知
MCP：AI应用发现和调用外部工具的协议
JSON-RPC：MCP使用的请求和响应格式

MCP Host：承载AI和管理MCP连接的应用
MCP Client：Host内部负责MCP协议通信的组件
MCP Server：暴露并执行工具的服务进程
AI Agent：理解需求并选择工具的智能执行逻辑

TiaMcpServer.exe：本项目的MCP Server
McpServer：工具声明与参数封装
Portal：TIA Portal会话和工程对象封装
Engineering：TIA V20/V21程序集解析
Openness：实际操作TIA工程的底层API
```
