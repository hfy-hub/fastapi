# 新闻聚合平台 (News Aggregator)

全栈移动端新闻聚合应用，支持新闻浏览、用户体系、收藏/历史、AI 聊天、中英文双语及暗黑模式。

## 技术栈

### 后端
- **框架**: FastAPI (异步) + Uvicorn
- **ORM**: SQLAlchemy 2.0 (异步引擎)
- **数据库**: MySQL + aiomysql (异步驱动)
- **缓存**: Redis + redis-py (异步)
- **认证**: JWT + bcrypt (passlib)
- **校验**: Pydantic v2

### 前端
- **框架**: Vue 3 (Composition API) + Vite
- **状态管理**: Pinia + 持久化插件
- **路由**: Vue Router 4 (路由守卫)
- **UI 组件**: Vant 4
- **国际化**: vue-i18n
- **HTTP**: Axios

## 项目结构

```
├── toutiao_backend/          # 后端服务
│   ├── main.py               # FastAPI 入口 + CORS + 路由注册
│   ├── requirements.txt      # Python 依赖
│   ├── config/
│   │   ├── db_conf.py        # MySQL 连接配置 + 异步引擎
│   │   └── cache_conf.py     # Redis 连接配置
│   ├── models/               # SQLAlchemy ORM 模型
│   │   ├── users.py          # User, UserToken
│   │   ├── news.py           # Category, News
│   │   ├── favorite.py       # Favorite
│   │   └── history.py        # History
│   ├── schemas/              # Pydantic 请求/响应模型
│   ├── crud/                 # 数据访问层
│   │   ├── users.py          # 用户注册/登录/更新
│   │   ├── news.py           # 新闻查询 (基础)
│   │   ├── news_cache.py     # 新闻查询 (Cache-Aside)
│   │   ├── favorite.py       # 收藏操作
│   │   └── history.py        # 历史操作
│   ├── cache/
│   │   └── news_cache.py     # Redis 缓存读写
│   ├── routers/              # API 路由
│   │   ├── users.py          # /api/user/*
│   │   ├── news.py           # /api/news/*
│   │   ├── favorite.py       # /api/favorite/*
│   │   └── history.py        # /api/history/*
│   └── utils/                # 工具模块
│       ├── auth.py           # JWT 认证中间件
│       ├── security.py       # bcrypt 密码加密
│       ├── response.py       # 统一 JSON 响应
│       ├── exception.py      # 异常处理器
│       └── exception_handlers.py  # 全局异常注册
│
└── xwzx-news/                # 前端应用
    ├── src/
    │   ├── views/            # 页面组件
    │   ├── components/       # 公共组件
    │   ├── store/            # Pinia 状态管理
    │   ├── router/           # 路由配置
    │   ├── i18n/             # 国际化文案
    │   └── config/api.js     # API 地址配置
    └── vite.config.js
```

## 快速启动

### 前置条件

- Python 3.10+
- Node.js 18+
- MySQL 8.0+
- Redis 7.0+

### 1. 数据库

```sql
CREATE DATABASE db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. 后端

```bash
cd toutiao_backend

# 创建虚拟环境
python -m venv venv
source venv/bin/activate   # Linux/Mac
# venv\Scripts\activate    # Windows

# 安装依赖
pip install -r requirements.txt

# 修改 config/db_conf.py 中的数据库密码
# 修改 config/cache_conf.py 中的 Redis 配置（如需）

# 启动服务 (默认 8000 端口)
uvicorn main:app --reload
```

访问 http://127.0.0.1:8000/docs 查看 Swagger API 文档。

### 3. 前端

```bash
cd xwzx-news

# 安装依赖
npm install

# 启动开发服务器 (默认 5173 端口)
npm run dev
```

### 4. Redis（缓存）

```bash
# Linux/Mac
redis-server

# Windows (Docker)
docker run -d --name redis -p 6379:6379 redis
```

## 设计亮点

- **异步非阻塞**: FastAPI + SQLAlchemy 2.0 异步引擎，连接池配置 `pool_size=10, max_overflow=20`
- **缓存策略**: Cache-Aside 模式，新闻分类/列表/详情/相关新闻四类数据分级缓存，Redis 降级不影响主流程
- **全局异常处理**: 三层拦截链 (HTTPException → IntegrityError → SQLAlchemyError → Exception)，数据库约束冲突自动中文提示
- **统一响应格式**: `{ code, message, data }` 规范输出
- **安全措施**: JWT 令牌 + bcrypt 密码哈希，Header 拦截鉴权

