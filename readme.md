# FastAPI Demo

一个基于 FastAPI 的轻量示例项目，包含完整的用户认证基础流程：

- 用户注册
- 用户登录并签发 JWT
- 获取当前登录用户信息
- 用户退出登录
- Redis 连通性测试

这个项目适合作为 FastAPI 入门、认证模块演示，或者小型后端服务的基础模板。

如果你更关注容器化部署，可以直接查看 [DEPLOY_DOCKER.md](DEPLOY_DOCKER.md)。

## 项目特点

- 使用 `FastAPI` 提供接口与自动文档
- 使用 `SQLAlchemy` 管理数据库模型和会话
- 默认使用 `SQLite`，开箱即用，便于本地开发
- 使用 `JWT` 做登录认证
- 使用 `Redis` 保存当前有效 token，实现退出登录后的 token 失效控制
- Redis 不可用时，认证逻辑会自动降级为仅校验 JWT，保证接口仍可访问

## 功能说明

### 1. 用户注册

通过用户名、密码、昵称创建新用户。

- 注册前会检查用户名是否已存在
- 密码不会明文存储，而是经过哈希后保存到数据库

### 2. 用户登录

用户登录成功后会返回一个 JWT 访问令牌。

- Token 中包含用户 `id` 和 `username`
- Token 有效期默认 `120` 分钟
- 如果 Redis 可用，系统会把当前用户最新登录的 token 保存到 Redis

### 3. 获取当前用户信息

受保护接口，需要在请求头中携带：

```text
Authorization: Bearer <access_token>
```

接口会完成以下校验：

- 校验 JWT 签名是否合法
- 校验 token 是否过期
- 校验用户是否真实存在
- 校验用户是否仍处于启用状态
- 如果 Redis 可用，再校验当前 token 是否仍然是该用户的有效 token

### 4. 退出登录

退出登录时会删除 Redis 中保存的当前用户 token。

- Redis 正常时，退出后旧 token 会立即失效
- Redis 不可用时，接口仍会返回成功，但无法执行 token 失效控制

### 5. Redis 测试接口

提供一个简单的读写测试接口，用于快速确认 Redis 是否可连接、可读写。

## 技术栈

- `FastAPI`
- `SQLAlchemy`
- `Pydantic`
- `Pydantic Settings`
- `SQLite`
- `Redis`
- `PyJWT`
- `Passlib`
- `Uvicorn`

## 项目结构

```text
fastApi-demo/
├── app/
│   ├── api/
│   │   └── auth.py             # 认证相关接口
│   ├── core/
│   │   ├── config.py           # 应用配置
│   │   └── security.py         # 密码哈希与 JWT 工具
│   ├── db/
│   │   ├── base.py             # SQLAlchemy Base
│   │   ├── redis_client.py     # Redis 异步客户端
│   │   └── session.py          # 数据库连接与会话
│   ├── models/
│   │   ├── user.py             # Pydantic 请求/响应模型
│   │   └── user_table.py       # 用户 ORM 表结构
│   └── main.py                 # 应用入口
├── Dockerfile
├── docker-compose.yml
├── DEPLOY_DOCKER.md
├── requirements.txt
└── app.db                      # 本地 SQLite 数据库文件
```

## 运行原理

### 认证流程

1. 用户通过 `/auth/login` 提交用户名和密码
2. 服务端校验密码后生成 JWT
3. 如果 Redis 可用，把 token 保存到 `user:token:{user_id}`
4. 后续访问受保护接口时，先校验 JWT，再尝试校验 Redis 中记录的 token
5. 调用 `/auth/logout` 时删除 Redis 中的 token 记录

这意味着当前实现更偏向“单用户只保留一个最新登录 token”的思路：

- 同一用户再次登录后，旧 token 会因为 Redis 中的记录被覆盖而失效

## 本地开发

### 1. 安装依赖

建议使用 Python `3.12`。

```bash
pip install -r requirements.txt
```

### 2. 启动 Redis

如果你本地安装了 Redis，可以直接启动本地 Redis 服务。

默认配置使用：

```text
redis://127.0.0.1:6379/0
```

如果暂时不启动 Redis，项目也可以运行，只是：

- `/auth/logout` 无法真正让 token 失效
- `/auth/redis-test` 会返回错误信息
- `/auth/me` 会退化为仅依赖 JWT 校验

### 3. 启动服务

```bash
uvicorn app.main:app --reload
```

默认访问地址：

```text
http://127.0.0.1:8000
```

Swagger 文档：

```text
http://127.0.0.1:8000/docs
```

ReDoc 文档：

```text
http://127.0.0.1:8000/redoc
```

## 环境变量

项目通过 `pydantic-settings` 读取配置，支持从 `.env` 文件加载。

默认配置定义在 `app/core/config.py`：

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `APP_NAME` | `fastapi-demo` | 应用名称 |
| `APP_HOST` | `127.0.0.1` | 服务监听地址 |
| `APP_PORT` | `8000` | 服务端口 |
| `DATABASE_URL` | `sqlite:///./app.db` | 数据库连接地址 |
| `REDIS_URL` | `redis://127.0.0.1:6379/0` | Redis 连接地址 |
| `JWT_SECRET_KEY` | `change-me` | JWT 密钥 |
| `JWT_ALGORITHM` | `HS256` | JWT 签名算法 |
| `JWT_EXPIRE_MINUTES` | `120` | JWT 有效期，单位分钟 |

可以在项目根目录创建 `.env` 文件，例如：

```env
APP_NAME=fastapi-demo
APP_HOST=127.0.0.1
APP_PORT=8000
DATABASE_URL=sqlite:///./app.db
REDIS_URL=redis://127.0.0.1:6379/0
JWT_SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=120
```

## 接口说明

### `GET /`

服务健康检查。

返回示例：

```json
{
  "message": "service is running"
}
```

### `POST /auth/register`

注册新用户。

请求体：

```json
{
  "username": "alice",
  "password": "123456",
  "nickname": "Alice"
}
```

成功返回示例：

```json
{
  "message": "注册成功",
  "user": {
    "id": 1,
    "username": "alice",
    "nickname": "Alice",
    "is_active": true
  }
}
```

可能的失败情况：

- 用户名已存在

### `POST /auth/login`

用户登录，返回访问 token。

请求体：

```json
{
  "username": "alice",
  "password": "123456"
}
```

成功返回示例：

```json
{
  "access_token": "your-jwt-token",
  "token_type": "bearer"
}
```

可能的失败情况：

- 用户不存在
- 密码错误
- 用户已被禁用

### `GET /auth/me`

获取当前登录用户信息。

请求头：

```text
Authorization: Bearer <access_token>
```

成功返回示例：

```json
{
  "id": 1,
  "username": "alice",
  "nickname": "Alice",
  "is_active": true
}
```

可能的失败情况：

- Token 无效
- Token 已过期
- Token 已失效
- 用户不存在
- 用户已被禁用

### `POST /auth/logout`

退出当前登录状态。

请求头：

```text
Authorization: Bearer <access_token>
```

成功返回示例：

```json
{
  "message": "退出成功，token 已失效"
}
```

当 Redis 不可用时，返回可能类似：

```json
{
  "message": "退出成功（当前 Redis 不可用，未执行 token 失效控制）"
}
```

### `GET /auth/redis-test`

测试 Redis 连通性。

成功返回示例：

```json
{
  "redis": "world"
}
```

失败返回示例：

```json
{
  "redis_error": "..."
}
```

## 数据存储

### SQLite

默认使用 SQLite，本地数据库文件为：

```text
app.db
```

应用启动时会自动执行表创建：

- 用户表：`users`

当前用户表字段如下：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | Integer | 主键 |
| `username` | String(50) | 用户名，唯一 |
| `nickname` | String(50) | 昵称 |
| `hashed_password` | String(255) | 密码哈希 |
| `is_active` | Boolean | 是否启用 |

### Redis

Redis 主要用于保存用户当前有效 token。

键格式：

```text
user:token:{user_id}
```

当前登录逻辑中，token 写入 Redis 时设置了 `7200` 秒过期时间。

这与默认配置中的 `JWT_EXPIRE_MINUTES=120` 是一致的，也就是 `2` 小时。

## Docker 部署

项目已提供：

- `Dockerfile`
- `docker-compose.yml`

直接启动：

```bash
docker compose up --build
```

启动后会包含两个服务：

- `api`
- `redis`

默认端口映射：

```text
8000:8000
```

容器内 API 服务会使用：

- `DATABASE_URL=sqlite:///./data/app.db`
- `REDIS_URL=redis://redis:6379/0`

如果需要更完整的部署说明，可查看 [DEPLOY_DOCKER.md](DEPLOY_DOCKER.md)。

## 注意事项

### 1. JWT 密钥不要使用默认值

开发环境可以使用默认配置，但只要对外提供服务，就应该立刻修改：

```env
JWT_SECRET_KEY=your-strong-secret-key
```

### 2. 当前 token 失效控制依赖 Redis

如果 Redis 不可用：

- JWT 仍可正常签发和校验
- 但退出登录后，旧 token 在过期前仍然可能继续使用

### 3. 当前实现适合演示和轻量项目

默认数据库是 SQLite，适合：

- 本地学习
- 小型项目
- 单机部署

如果后续要进入更正式的生产环境，通常建议升级：

- SQLite -> MySQL / PostgreSQL
- 增加反向代理，如 Nginx 或 Caddy
- 完善日志、监控和异常告警

## 后续可扩展方向

- 增加用户列表、详情、更新和删除接口
- 增加管理员角色与权限控制
- 增加刷新 token 机制
- 支持多设备登录策略
- 替换 SQLite 为 MySQL 或 PostgreSQL
- 增加单元测试和集成测试
- 增加 Alembic 数据库迁移

## 总结

这是一个结构清晰、依赖简单的 FastAPI 认证示例项目，已经具备一个典型后端服务的基础能力：

- API 路由
- 用户模型
- 数据库存储
- 密码哈希
- JWT 认证
- Redis token 状态控制
- Docker 部署支持

如果你接下来愿意，我还可以继续基于当前代码，帮你再补一版更偏“对外展示/交付”的文档，比如：

- 更简洁的项目介绍版 README
- 面向团队开发的接口文档版 README
- 带请求示例 `curl` 命令的使用手册版 README
