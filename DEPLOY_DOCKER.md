# Docker 部署说明

这个项目现在最适合用 `FastAPI + SQLite + Redis` 的组合直接部署到 Linux 服务器。

## 1. 服务器准备

确保服务器已安装：

- Docker
- Docker Compose Plugin（命令是 `docker compose`）

## 2. 上传项目

把整个项目目录上传到服务器，例如：

```bash
/opt/fastapi-demo
```

## 3. 配置环境变量

在项目根目录执行：

```bash
cp .env.example .env
```

至少修改下面这项：

```env
JWT_SECRET_KEY=换成你自己的高强度随机字符串
```

如果你想改端口，也可以修改：

```env
HOST_PORT=8000
```

## 4. 启动容器

在项目根目录执行：

```bash
docker compose up -d --build
```

启动后会创建两个容器：

- `fastapi-demo-api`
- `fastapi-demo-redis`

同时会自动创建两个持久化卷：

- `app_data`：保存 SQLite 数据库
- `redis_data`：保存 Redis 数据

## 5. 检查运行状态

查看容器：

```bash
docker compose ps
```

查看应用日志：

```bash
docker compose logs -f api
```

查看 Redis 日志：

```bash
docker compose logs -f redis
```

健康检查：

```bash
curl http://127.0.0.1:8000/
```

如果服务器放行了端口，也可以直接访问：

```text
http://服务器IP:8000/docs
```

## 6. 更新发布

代码更新后，在项目根目录执行：

```bash
docker compose up -d --build
```

## 7. 停止服务

```bash
docker compose down
```

如果你想保留数据，不要删除卷。

## 8. 重要说明

- 当前数据库默认还是 SQLite，适合小项目和轻量部署。
- Redis 在这个项目里主要用于 token 状态控制，建议和应用一起部署。
- 如果后面你准备上正式生产流量，建议再加一层 Nginx 或 Caddy 做反向代理和 HTTPS。
