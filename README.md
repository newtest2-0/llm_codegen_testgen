# CodeForge

CodeForge 是基于 FastAPI 和原生 JavaScript 构建的多模型代码生成、测试合成与静态质量评估平台。输入一份需求，即可并发调用云端或本地模型，横向比较候选实现。对于 Python 代码，平台还能结合 AST 分析生成 `pytest` 用例，并给出静态评分和改进建议。

## 核心功能

- **多模型并发生成**：`ProviderManager` 统一管理 OpenAI 兼容接口、Anthropic、Google 和 Ollama。生成接口通过 `asyncio.gather` 并发请求各模型，单路调用失败时保留错误信息和其他模型的结果。
- **AST 驱动的测试合成**：使用 Python `ast` 提取函数签名、参数和复杂度信息，结合需求与角色提示词，生成针对功能、边界条件或性能的 `pytest` 用例。
- **静态质量评估**：检查语法、可维护性、代码规范、安全性、文档覆盖和复杂度，展示各候选实现的综合得分，标出最高分方案并给出改进建议。
- **需求与结果管理**：支持需求优化、按服务商配置密钥、查看本地历史记录和对比生成结果。代码与测试可导出为 Python 或纯文本文件，需求文档可保存为 Markdown。当前“ZIP”选项会将所选内容合并为 `codeforge_package.txt`。

## 技术栈

| 模块 | 技术选型 |
| --- | --- |
| 后端 | Python（建议 3.10 或 3.11）、FastAPI、Uvicorn、Pydantic、`asyncio` |
| 前端 | HTML5、原生 JavaScript、Tailwind CSS |
| 代码分析与测试合成 | Python AST、`pytest` |
| 模型接入 | HTTPX、OpenAI 兼容接口、Anthropic API、Google API、Ollama |

## 项目结构

```text
llm_codegen_testgen/
├── backend/
│   ├── api/
│   │   ├── routes/                # 生成、测试、评估、需求与设置接口
│   │   └── middleware.py          # 请求中间件与异常处理
│   ├── core/
│   │   ├── config.py              # 配置加载
│   │   ├── providers/             # 模型适配器与 ProviderManager
│   │   └── evaluators/
│   │       ├── code_quality.py    # 静态分析与综合评分
│   │       └── test_generator.py  # AST 解析与测试合成
│   ├── models/                    # Pydantic 数据模型
│   └── app.py                     # FastAPI 应用入口
├── web/
│   ├── templates/index.html       # 主页面
│   ├── static/js/main.js          # 生成、对比与导出
│   ├── static/js/requirements.js  # 需求管理
│   └── start_server.py            # 前端静态文件服务
├── config.json                    # 模型与服务商配置
├── .env.example                   # 环境变量模板
├── requirements.txt               # Python 依赖
├── start.py                       # 跨平台启动入口
└── start.bat                      # Windows 启动入口
```

## 快速开始

### 1. 准备环境

以下步骤对应包含需求管理功能的 `vertin1` 分支。

```bash
git clone --branch vertin1 https://github.com/newtest2-0/llm_codegen_testgen.git
cd llm_codegen_testgen
python -m venv .venv
```

在 macOS 或 Linux 上激活虚拟环境并复制配置模板。若系统仅提供 `python3`，请用 `python3 -m venv .venv` 创建环境。

```bash
source .venv/bin/activate
cp .env.example .env
```

在 Windows PowerShell 中执行以下命令。

```powershell
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
```

激活环境后安装依赖。

```bash
python -m pip install -r requirements.txt
```

### 2. 配置模型服务

在项目根目录的 `.env` 中填写所需服务的密钥和接口地址，变量名见[支持的模型服务](#支持的模型服务)。使用本地 Ollama 时，请先启动 Ollama 并确保已安装所选模型。

也可以启动后在 Web 界面的“设置”中按服务商保存密钥。已保存的密钥优先于环境变量。部分适配器在缺少密钥时会返回演示代码。

> 建议使用 `.env` 管理密钥。Web 设置可能将密钥写入浏览器本地存储和后端的 `.api_keys.json`。提交代码前请检查变更，避免将真实密钥提交到仓库。

### 3. 启动服务

在项目根目录运行以下命令，Windows 用户也可以直接运行 `start.bat`。

```bash
python start.py
```

如需分别启动前后端，请打开两个终端，均从项目根目录进入并激活虚拟环境。

**终端 1 · 后端 API**

```bash
cd backend
python -m uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

**终端 2 · 前端静态服务**

```bash
python web/start_server.py
```

### 4. 访问服务

| 服务 | 默认地址 | 用途 |
| --- | --- | --- |
| Web 界面 | [localhost:8080](http://localhost:8080/) | 输入需求，选择模型，查看和对比结果 |
| API 文档 | [localhost:8000/docs](http://localhost:8000/docs) | 查看接口定义并调试请求 |
| 健康检查 | [localhost:8000/health](http://localhost:8000/health) | 确认后端服务是否启动 |

## 支持的模型服务

下表列出 [config.json](config.json) 中的模型示例。实际可用的模型取决于服务商、账号权限和本地安装情况。

| 服务商 | 示例模型 | 密钥与地址配置 |
| --- | --- | --- |
| OpenAI | `gpt-4o-mini` | `OPENAI_API_KEY`、`OPENAI_BASE_URL` |
| DeepSeek | `deepseek-chat` | `DEEPSEEK_API_KEY`、`DEEPSEEK_BASE_URL` |
| Anthropic | `claude-3-5-sonnet-20241022` | `ANTHROPIC_API_KEY` |
| Google | `gemini-1.5-flash` | `GOOGLE_API_KEY` |
| 通义千问 | `qwen-plus` | `QWEN_API_KEY`、`QWEN_BASE_URL` |
| 百川智能 | `Baichuan4` | `BAICHUAN_API_KEY`、`BAICHUAN_BASE_URL` |
| 智谱 AI | `glm-4-plus` | `CHATGLM_API_KEY`、`CHATGLM_BASE_URL` |
| Ollama（原生接口） | `codellama:7b-code` | `config.json` 中的 `base_url`，默认 `http://localhost:11434` |
| Ollama（OpenAI 兼容接口） | `llama3.1:8b` | `OLLAMA_BASE_URL`、`LLAMA_API_KEY` |

兼容接口的 `llama` 配置在 `config.json` 中声明了 `OLLAMA_API_KEY`，当前密钥读取逻辑按服务名查找 `LLAMA_API_KEY`。仅使用本地 Ollama 时，可直接选择原生接口。

## 静态评估维度

[静态评估器](backend/core/evaluators/code_quality.py) 在 `_calculate_overall_score` 中对六项分数加权求和。修改 `config.json` 中的 `scoring.weights` 不会改变这套评分权重。

| 评估维度 | 权重 | 检查重点 |
| --- | ---: | --- |
| 语法正确性 | 30% | Python 源码能否解析为 AST |
| 可维护性 | 25% | 综合语法、风格、安全、文档和复杂度计算维护指数 |
| 代码规范 | 15% | 行长、缩进、命名、导入和空白字符 |
| 安全性 | 15% | 高风险函数调用、潜在注入模式和硬编码密钥 |
| 文档覆盖 | 10% | 文档字符串覆盖率和注释比例 |
| 复杂度 | 5% | 根据圈复杂度计算得分，另提供嵌套深度和函数长度等信息 |

### 如何解读评估结果

[评估接口](backend/api/routes/evaluation.py) `POST /api/v1/evaluation/evaluate` 返回的 `bleu` 固定为 `0.8`，仅作占位。接口根据静态综合分是否严格大于 `0.7` 推算 `passed`、`failed` 和 `exit_code`，没有实际运行 `pytest`。

静态得分可用于筛选候选代码。要确认功能正确性、测试通过率或性能，请先审查生成的代码与用例，再在隔离环境中执行测试或压测，并以实际运行记录为准。

## 许可证

本项目采用 [MIT License](LICENSE)。
