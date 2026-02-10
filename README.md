# 命理机器人

命理机器人是一个基于 Python 的智能问答系统，结合RAG、AI Agent和现代 Web 前端，能够为用户提供命理相关的自动化问答服务。

## 目录结构

```
命理机器人/
├── local_qdrand/         # 本地知识库及相关数据
├── mytools.py            # 工具函数
├── requirements.txt      # Python 依赖包列表
├── server.py             # 主服务端代码
├── static/               # 前端静态资源（CSS/JS/图片）
├── templates/            # 前端模板（HTML）
└── README.md             # 项目说明文档
```

## 快速开始

### 1. 安装依赖

建议使用虚拟环境：

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. 启动服务

```bash
python server.py
```

默认会在本地 http://127.0.0.1:8000/ 启动 Web 服务。

### 3. 访问前端

浏览器打开 [http://127.0.0.1:8000/index](http://127.0.0.1:8000/index) 即可体验命理机器人。

## 主要功能

- 命理相关知识问答
- 本地知识库检索
- 现代 Web 前端界面
- 可扩展的工具函数（mytools.py）

## 文件说明

- `server.py`：主服务端程序，负责 API 路由、前后端交互等。
- `mytools.py`：自定义工具函数，供主程序调用。
- `local_qdrand/`：本地知识库及其存储文件。
- `static/`：前端静态资源（如 CSS、JS、图片）。
- `templates/`：HTML 模板文件。
- `requirements.txt`：依赖包列表。

## 依赖环境

- Python 3.7+
- 依赖包见 `requirements.txt`