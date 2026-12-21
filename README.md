# Ticket Agent

Ticket Agent 是一个铁路票务模拟智能体。用自然语言查询模拟班次和票务政策，在本地演练业务操作，并在工作台回放工具调用与检索证据。

![Ticket Agent 的 Mock 政策问答，显示政策来源与工具执行状态](docs/media/mock-workbench.png)

*本地离线演示使用模拟票务数据。*

## 架构

```mermaid
flowchart LR
    A["Streamlit · 用户、开发与测试工作台"] --> B["Agent · Mock 或显式配置的模型"]
    B --> C["受控票务与政策工具"]
    C --> D[("SQLite · 班次、库存与模拟订单")]
    C --> E["票务政策知识库"]
    B --> F["运行记录与工具事件"]
    F --> A
```

## 快速启动

需要 Python 3.12。先运行无需第三方依赖的 Mock CLI 演示。

```powershell
python run_demo.py
```

启动 Web 工作台。在 PowerShell 中从仓库根目录执行以下命令，再打开 <http://127.0.0.1:8501>。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-v35-lock.txt
$env:AGENT_PROVIDER = "mock"
$env:AGENT_USE_HTTP = "0"
$env:AGENT_VECTOR_RAG = "0"
$env:AGENT_DB_PATH = "$PWD\artifacts\runtime\manual\tickets.db"
$env:AGENT_TRACE_DIR = "$PWD\artifacts\runtime\manual\traces"
.\.venv\Scripts\python.exe data/seed.py
.\.venv\Scripts\python.exe -m streamlit run web/app.py --server.address 127.0.0.1
```

可以试问「帮我查明天上海到杭州的高铁」或「锁座后多久必须完成支付？」。离线演示使用本地模拟票务数据，无需模型 API Key。

[接口契约](docs/contract.md) · [RAG 评测手册](docs/architecture/RAG千题评测手册.md) · [阶段验收与开发记录](docs/CHANGELOG.md)
