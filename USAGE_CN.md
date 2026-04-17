# Claw Code 使用指南 (中文版)

## 🎯 项目概述

`claw-code` 是一个基于 Rust 开发的 CLI Agent 工具，支持通过 AI 助手进行代码分析、自动修改、文档生成等任务。

---

## ✅ 当前配置状态

| 配置项 | 值 |
|--------|-----|
| **API 类型** | OpenAI-compatible (Ollama) |
| **远程地址** | `http://172.16.164.200:11434/v1` |
| **模型名称** | `qwen3.5:35b` |
| **构建状态** | ✅ 编译成功 (dev profile) |

---

## 🚀 快速开始

### 1. 设置环境变量

```powershell
# PowerShell 会话中
$env:OPENAI_BASE_URL = "http://172.16.164.200:11434/v1"
$env:OPENAI_API_KEY = "ollama"
```

### 2. 进入项目目录

```powershell
cd D:\Projects\Github\claw-code\rust
```

### 3. 验证连接

```powershell
.\target\debug\claw.exe --model "qwen3.5:35b" prompt "test connection in one word"
```

**预期输出**: 
```
Test successful! 🎯
```

---

## 💼 常用命令

### 🔍 基本查询

```powershell
# 单条提示 (非交互模式)
.\target\debug\claw.exe "explain the Rust workspace structure"

# 指定模型
.\target\debug\claw.exe --model "qwen3.5:35b" prompt "what's in this directory"

# 读取文件并分析
.\target\debug\claw.exe "read crates/runtime/src/lib.rs and summarize it"

# JSON 输出 (适合脚本)
.\target\debug\claw.exe --output-format json prompt "status of the project"
```

---

### 🧩 交互式会话

```powershell
# 启动 REPL
.\target\debug\claw.exe

# 在提示符下输入:
/testbed                        # 查看项目结构
/review crates/api/src/lib.rs   # 审查文件
/create a test function for read  # 创建测试函数
/skip                          # 跳过当前操作
/undo                          # 撤销上一步操作
```

---

### 📁 文件操作

```powershell
# 只读模式 (安全)
.\target\debug\claw.exe --permission-mode read-only \
  "list all files in the project root"

# 写入工作区 (可修改文件)
.\target\debug\claw.exe --permission-mode workspace-write \
  "update README.md with a summary"

# 限制工具范围
.\target\debug\claw.exe --allowedTools read,glob \
  "find all .md files and list them"
```

---

### 💾 会话管理

```powershell
# 保存当前会话
/save my-analysis-session

# 恢复之前的会话
/resume latest

# 查看历史会话
/sessions
```

---

## ⚙️ 权限模式详解

| 权限模式 | 说明 | 适用场景 |
|---------|------|---------|
| `read-only` | 只允许读取文件 | 代码审查、分析、查询 |
| `workspace-write` | 可修改工作区内文件 | 自动重构、添加测试 |
| `danger-full-access` | 完全系统访问 | 谨慎使用！自动化脚本 |

---

## 🛠️ 高级功能

### 1. 模型别名

```powershell
# 如果支持多种模型
--model "qwen3.5:35b"      # 阿里云 Qwen
--model "openai/gpt-4"     # OpenAI (需配置 OPENAI_API_KEY)
--model "anthropic/claude" # Anthropic (需配置 ANTHROPIC_API_KEY)
```

### 2. Docker 容器化部署

```bash
# 查看容器文档
cat ./docs/container.md

# 使用 Containerfile 构建
docker build -t claw-code .
```

---

## 🔧 故障排查

### 问题 1: API Key 错误

```powershell
$env:OPENAI_API_KEY = "ollama"  # Ollama 不需要真实密钥
```

### 问题 2: 模型名称不存在

确保在远程 Ollama 服务器上已下载该模型:
```bash
# 在 Ollama 服务器执行
ollama pull qwen3.5:35b
```

### 问题 3: 网络连接超时

检查防火墙和端口:
```powershell
Test-NetConnection -ComputerName 172.16.164.200 -Port 11434
```

---

## 📚 参考资料

- [USAGE.md](https://github.com/ultraworkers/claw-code/blob/main/USAGE.md) - 官方使用指南
- [rust/README.md](https://github.com/ultraworkers/claw-code/blob/main/rust/README.md) - Rust workspace 说明
- [PARITY.md](https://github.com/ultraworkers/claw-code/blob/main/PARITY.md) - Rust 移植状态

---

## 🎓 最佳实践

1. **始终先使用 `--permission-mode read-only`** 查看代码，再决定是否需要写入权限
2. **保存重要会话**: `/save session-name` 用于后续参考
3. **分批操作**: 复杂任务拆分为多个小 prompt
4. **验证结果**: 对自动修改的文件进行人工审查

---

*最后更新：2026-04-13*
