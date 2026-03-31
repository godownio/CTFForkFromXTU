
## 快速开始（推荐）

### 1) 安装依赖

```bash
cd server
pip install -r requirements.txt

cd ..\\agent
pip install -r requirements.txt
```

### 2) 启动服务端（前后端一体）

```bash
cd ..\\server
python app.py
```

浏览器访问：

```text
http://127.0.0.1:5000/
```

### 3) 配置并启动 Agent

1. 编辑 [config.py](file:///d:/tools/ctfSolver/agent/config/config.py)，填入可用的 LLM Key（例如 DeepSeek）。
2. 服务器地址默认是 `http://127.0.0.1:5000`，也可以用环境变量覆盖：

```bash
set CTFSOLVER_SERVER_URL=http://127.0.0.1:5000
```

启动：

```bash
cd ..\\agent
python flaghunter.py --mode deepseek
```

## 技术亮点

### 🚀 创新架构
- **多Agent协同工作**：采用explorer、scanner、solutioner、executor、actioner五大核心Agent，各司其职又协同配合
- **AI驱动决策**：利用大语言模型分析漏洞、生成利用思路和代码
- **前后端一体**：Flask 同时提供 API 服务与前端静态页面（运行 `python app.py` 即可前后端一起启动）

### ⚡ 核心能力
- **智能页面探索**：自动爬取和分析目标网站的页面结构、JavaScript文件和API端点
- **多维度漏洞扫描**：支持XSS、SQL注入、命令注入、LFI、IDOR等多种常见Web漏洞检测
- **跨场景漏洞利用**：提供不同场景的上下文记忆，组合多类型漏洞解决复杂CTF问题
- **自动化漏洞利用**：根据漏洞类型自动生成并执行利用脚本

### 🛠️ 工具扩展机制
- 支持Base64解码、JSFuck解码、PHP Filter Chain生成等安全工具
- 内置HTTP请求工具、Python代码执行和Shell命令执行功能
- 支持自定义工具扩展，满足复杂场景需求

### 🔄 并发处理优化
- 多线程并发页面探索和漏洞扫描
- 异步任务处理，提升整体解题效率
- 线程安全的结果管理和数据处理

## 应用场景

- CTF比赛自动化解题
- 网络安全培训和教育
- 安全产品评估和测试
- 漏洞研究和POC开发

## 项目结构

```
├── agent/              # 核心智能体引擎
│   ├── addons/         # 工具扩展模块
│   ├── agents/         # 多Agent功能模块（vuln漏洞提供部分示例）
│   ├── config/         # 配置文件和资源（知识库提供部分示例）
│   ├── tasks/          # 任务存储目录
│   ├── test/           # 单元测试
│   ├── utils/          # 实用工具函数
│   ├── contest_hunter.py # 比赛自动化工具
│   ├── flaghunter.py   # 主要Flag捕获工具
│   └── requirements.txt # 依赖包
├── server/             # 服务器端
│   ├── controllers/    # Flask 路由与业务逻辑
│   ├── dist/           # 前端打包产物（静态文件）
│   ├── app.py          # 服务端入口（同时提供 API + 前端）
│   ├── models.py       # 数据模型
│   ├── requirements.txt # 依赖包
│   └── docker-compose.yaml # Docker部署配置
└── README.md           # 项目说明
```

## 功能特性

### 核心功能
- **页面探索**：自动爬取和分析目标网站的页面结构
- **解题支持**：根据题目场景自动生成利用脚本和漏洞利用思路
- **漏洞利用**：根据漏洞利用思路自动完成Payload构造、攻击链组合与Flag提取等完整攻击链条。

### AI Agent模块
- **explorer**：页面探索Agent
- **scanner**：漏洞扫描Agent
- **solutioner**：解题Agent
- **executor**：命令执行Agent
- **actioner**：动作执行Agent

### 工具扩展
- Base64解码
- JSFuck解码
- PHP Filter Chain生成
- HTTP请求工具
- Python代码执行
- Shell命令执行

## 安装说明

### 环境要求
- Python 3.8+
- pip
- SQLite3

### 安装步骤

1. 克隆项目
```bash
git clone <项目地址>
cd ctfSolver
```

2. 安装依赖
```bash
cd server
pip install -r requirements.txt

cd agent
pip install -r requirements.txt
```

3. 配置API密钥

编辑`agent/config/config.py`文件，配置API密钥：

```python
# DeepSeek API配置
DEEPSEEK_API_KEY = "your-deepseek-api-key"

# 腾讯云API配置
TENCENT_API_KEY = "your-tencent-api-key"
```

## 使用方法

### 服务端地址配置

默认情况下，Agent 会连接本地服务端：

```python
SERVER_URL = os.getenv("CTFSOLVER_SERVER_URL", "http://127.0.0.1:5000")
```

如果服务端不在本机，建议使用环境变量覆盖：

```bash
set CTFSOLVER_SERVER_URL=http://<server-ip>:5000
```

### 基本使用

1. 启动Flag Hunter
```bash
cd agent
python flaghunter.py --name "ctfSolver" --challengecode "example" --mode "deepseek"
```

或者简单启动：
```bash
cd agent
python flaghunter.py
```



### 参数说明

- `--name`：Agent名称
- `--challengecode`：题目代码
- `--apitoken`：API令牌
- `--mode`：LLM模式（deepseek, tencent等）

### 前端界面

服务端启动后，前端界面与 API 共用同一地址：
```
http://127.0.0.1:5000
```

### 启动日志示例

```
[INFO] 2025-11-27 14:28:17 [root:config.py:115] 数据库已初始化，路径：/Users/passerw/Documents/ctfSolver2/config/chat.db
[INFO] 2025-11-27 14:28:17 [root:flaghunter.py:457] ctfSolver启动中...
[INFO] 2025-11-27 14:28:17 [root:flaghunter.py:468] 正在启动Agent管理器...
[INFO] 2025-11-27 14:28:17 [root:agent_manager.py:536] 启动Agent管理器
[INFO] 2025-11-27 14:28:17 [root:agent_manager.py:61] Agent注册成功，ID: 850d7599-c579-4a2f-8ace-f7afc2e7ddfd
[INFO] 2025-11-27 14:28:17 [root:agent_manager.py:117] 启动心跳循环，间隔: 30秒
[INFO] 2025-11-27 14:28:17 [root:agent_manager.py:473] 启动任务监控循环
[INFO] 2025-11-27 14:28:17 [root:agent_manager.py:500] 任务监控已启动
[INFO] 2025-11-27 14:28:17 [root:agent_manager.py:547] Agent管理器启动成功
[INFO] 2025-11-27 14:28:17 [root:flaghunter.py:470] Agent管理器启动成功
[INFO] 2025-11-27 14:28:17 [root:flaghunter.py:474] Agent已就绪，等待任务...
```

## 工作流程

1. **页面探索**：自动爬取目标网站的所有页面
2. **漏洞检测**：对每个页面进行漏洞扫描
3. **漏洞利用**：对发现的漏洞尝试利用
4. **Flag提取**：从响应中识别并提取Flag提交至后端

## 配置文件

- `agent/config/config.py`：主配置文件
- `agent/config/pocs/`：POC脚本目录
- `agent/config/payload/`：Payload模板目录
- `agent/config/knowledge/`：知识库文件

## 开发说明

### 添加新的Agent模块

1. 在`agent/agents/`目录下创建新的Agent文件
2. 实现Agent类，继承自基础Agent类
3. 在`agent/utils/agent_manager.py`中注册新Agent

### 添加新的工具扩展

1. 在`agent/addons/`目录下创建新的工具文件
2. 实现工具类，包含`run`方法
3. 在`agent/config/addons.txt`中添加工具信息


## 服务器端部署

### Docker部署

1. 进入server目录
```bash
cd server
```

2. 启动Docker容器
```bash
docker-compose up -d --build
```

3. 访问前端界面
```
http://localhost:5000
```

### 后端服务说明

- **Flask应用**：提供RESTful API接口
- **Celery**：用于异步任务处理
- **SQLite3**：数据存储
- **Redis**：Celery消息代理（需要单独安装）

## 注意事项

1. 本工具仅用于合法的CTF比赛和安全研究
2. 使用前请确保遵守比赛规则和相关法律法规
3. 请勿在未授权的系统上使用本工具

## 许可证

MIT License
