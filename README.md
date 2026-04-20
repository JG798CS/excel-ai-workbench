# HR Excel Assistant

一个面向 HR 场景的本地化 Excel 助手原型。它通过自然语言理解用户意图，对工作簿进行分析、预览和结构化编辑，并坚持“先生成计划，确认后写入”的交互方式。

## Features

- 本地模型优先：支持 `Ollama` 和其他 OpenAI 兼容接口
- 安全编辑流程：先生成结构化计划，再确认写入
- 连续对话上下文：支持围绕同一份工作簿持续追问
- 高保真工作表预览：保留合并单元格、样式、行列尺寸和高亮
- 公式助手：支持自然语言生成 Excel 公式并预览写入结果
- 跨表处理：支持查值、映射、批量更新等场景
- OnlyOffice 扩展位：可接入专业文档组件
- 轻量后端：提供文件访问、版本备份和保存回调

## Project Structure

```text
.
├── app.py                     # Streamlit 主应用
├── backend.py                 # 轻量后端服务
├── backend_storage/           # 运行时工作目录（仓库中仅保留占位）
├── tests/                     # 单元测试与 E2E 冒烟脚本
├── wps-plugin/                # WPS 加载项骨架
├── PRODUCT_SPEC.md            # 产品说明
├── DEMO.md                    # 演示脚本
└── cs.xlsx                    # 示例工作簿
```

## Quick Start

### 1. Install dependencies

建议使用 Python 3.11+：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Start a local model

例如使用 `Ollama`：

```bash
ollama run qwen2.5:1.5b
```

### 3. Run the app

```bash
streamlit run app.py
```

如需启用轻量后端：

```bash
python backend.py --host 127.0.0.1 --port 9000
```

## Environment Variables

可以复制 `.env.example` 作为本地配置参考。项目当前支持的关键变量如下：

```bash
OPENAI_BASE_URL=http://127.0.0.1:11434/v1
OPENAI_API_KEY=ollama
OPENAI_MODEL=qwen2.5:1.5b
SPREADSHEET_AGENT_STORAGE_DIR=./backend_storage
ONLYOFFICE_DOCS_URL=http://127.0.0.1:8080
ONLYOFFICE_FILE_URL=http://127.0.0.1:9000/files/current.xlsx
ONLYOFFICE_CALLBACK_URL=http://127.0.0.1:9000/onlyoffice/callback
```

说明：

- `SPREADSHEET_AGENT_STORAGE_DIR` 控制前后端共用的工作簿存储目录
- `ONLYOFFICE_*` 变量用于接入 OnlyOffice Document Server

## Supported Operations

AI 会把自然语言请求转成受控的白名单操作：

- `update_cells`
- `add_column`
- `fill_nulls`
- `delete_rows`
- `sort_rows`
- `conditional_update`
- `batch_map`
- `formula_fill`
- `lookup_fill`

适用场景示例：

- `conditional_update`：满足条件时写入 A，否则写入 B
- `batch_map`：将编码、职级、收入段映射成人类可读标签
- `formula_fill`：根据列名生成标准 Excel 公式
- `lookup_fill`：跨 sheet 按键值补字段

## Formula Workflow

项目支持把自然语言转换为可写回 Excel 的标准公式模板，例如：

```text
=IF({年收入总额}>200000,"高收入","普通")
```

系统会在写入前完成：

- 列名占位符到单元格坐标的转换
- 前几行公式样例预览
- 函数、引用列和潜在影响的解释

## Testing

运行单元测试：

```bash
python -m unittest discover -s tests -p "test_*.py"
```

运行浏览器级 E2E 冒烟测试：

```bash
streamlit run app.py --server.headless true --server.address 127.0.0.1 --server.port 8501
python tests/e2e_streamlit_smoke.py
```

## OnlyOffice Integration

启用 OnlyOffice 预览模式前，请确保浏览器和 Document Server 都可以访问当前工作簿文件地址：

```bash
export ONLYOFFICE_DOCS_URL="http://127.0.0.1:8080"
export ONLYOFFICE_FILE_URL="http://127.0.0.1:9000/files/current.xlsx"
export ONLYOFFICE_CALLBACK_URL="http://127.0.0.1:9000/onlyoffice/callback"
```

轻量后端提供的接口包括：

- `GET /health`
- `GET /api/status`
- `GET /files/current.xlsx`
- `GET /files/original.xlsx`
- `POST /api/save-current`
- `POST /onlyoffice/callback`

`/onlyoffice/callback` 会在保存时把旧版本备份到 `backend_storage/versions/`。

## Demo And Docs

- [DEMO.md](./DEMO.md): 5 到 10 分钟演示脚本
- [PRODUCT_SPEC.md](./PRODUCT_SPEC.md): 产品目标与规划说明
- [wps-plugin/README.md](./wps-plugin/README.md): WPS 插件方向的骨架说明

## Roadmap

- 扩展更多结构化 Excel 编辑动作
- 增加审计、版本比对和权限控制
- 强化 WPS / OnlyOffice 一体化办公集成
