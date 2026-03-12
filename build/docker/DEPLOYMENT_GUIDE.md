# Osmedeus Docker 部署指南

本目录包含所有Osmedeus官方提供的Docker部署配置，覆盖开发、测试、生产等多种场景。

## 📋 部署配置总览

### Docker镜像构建文件

| 文件名 | 用途 | 适用场景 | 镜像大小 |
|--------|------|----------|----------|
| `Dockerfile` | 基础生产镜像 | 最小运行时环境，仅包含核心功能 | ~500MB |
| `Dockerfile.dev` | 开发环境镜像 | 包含Go编译器、调试工具，用于开发调试 | ~2GB |
| `Dockerfile.canary` | 金丝雀测试镜像 | 内置常用扫描工具，用于自动化测试 | ~8GB |
| `Dockerfile.toolbox` | 工具盒镜像 | 包含官方预安装的所有安全工具 | ~12GB |
| `Dockerfile.fullstack` | **全栈生产镜像** | 包含全量工具 + 生产级优化，企业级部署首选 | ~15GB |
| `Dockerfile.toolbox-nix` | Nix版工具盒镜像 | 基于Nix包管理器构建，工具版本更稳定 | ~12GB |
| `ssh-test/Dockerfile` | SSH测试镜像 | 用于测试SSH远程执行功能 | ~200MB |

### docker-compose编排文件

| 文件名 | 用途 | 核心组件 |
|--------|------|----------|
| `docker-compose.yml` | 默认开发环境 | 仅osmedeus基础服务 |
| `docker-compose.test.yaml` | 集成测试环境 | 测试隔离环境，用于CI/CD测试 |
| `docker-compose.production.yaml` | 标准生产环境 | PostgreSQL + Redis + Server + Worker |
| `docker-compose.fullstack.yaml` | **全栈生产环境** | PostgreSQL + Redis + Server + 多Worker + 全量工具内置 |
| `docker-compose.toolbox.yaml` | 工具盒部署 | 全量工具的基础服务 |
| `docker-compose.canary.yaml` | 金丝雀测试环境 | 自动化扫描测试专用 |
| `docker-compose.postgres-test.yaml` | PostgreSQL测试环境 | 验证PostgreSQL存储后端功能 |
| `docker-compose.distributed-test.yaml` | 分布式测试环境 | 测试主从分布式架构 |
| `docker-compose.nix-test.yaml` | Nix环境测试 | 验证Nix安装模式 |
| `ssh-test/docker-compose.yaml` | SSH功能测试 | 测试SSH Runner功能 |

---

## ⭐ Full Stack 全栈生产部署（推荐）

### 🎯 核心特性
**开箱即用，零额外配置**：
- ✅ 内置上百个安全工具，无需手动安装任何依赖
- ✅ 自动配置PostgreSQL持久化存储和Redis分布式队列
- ✅ 支持分布式扫描，可无限横向扩展Worker节点
- ✅ 生产级健康检查、日志轮转、资源限制
- ✅ 支持最长7天的超长时间扫描任务
- ✅ 数据全持久化，重启服务不丢失任何扫描结果
- ✅ 预配置性能优化，适合大规模批量扫描

### 📋 前置要求
- Docker 20.10+
- Docker Compose v2+
- 最低配置：8核CPU / 16GB内存 / 100GB磁盘（建议1TB+用于存储扫描结果）
- 推荐配置：16核CPU / 32GB内存 / 2TB SSD磁盘

### 🚀 部署步骤

#### 1. 环境准备
```bash
# 克隆仓库
git clone https://github.com/j3ssie/osmedeus.git
cd osmedeus

# 复制环境变量配置
cp build/docker/.env.example .env
```

#### 2. 修改敏感配置
编辑`.env`文件，修改以下配置：
```env
# 数据库密码（必填）
POSTGRES_PASSWORD=your-strong-postgres-password
# Redis密码（必填）
REDIS_PASSWORD=your-strong-redis-password
# JWT密钥（生产环境必须修改为随机字符串）
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
# 管理员密码（默认admin/osmedeus）
ADMIN_PASSWORD=your-admin-password
# 时区
TZ=Asia/Shanghai
# Worker节点数量（默认3个，根据服务器配置调整）
WORKER_REPLICAS=3
```

#### 3. 启动服务
```bash
# 第一步：先启动数据库和缓存服务
docker-compose -f build/docker/docker-compose.fullstack.yaml up -d postgres redis

# 等待健康检查通过（约10-20秒）
docker-compose -f build/docker/docker-compose.fullstack.yaml ps

# 第二步：启动完整服务
docker-compose -f build/docker/docker-compose.fullstack.yaml up -d
```

#### 4. 验证部署
```bash
# 查看服务状态，确保所有服务都是healthy状态
docker-compose -f build/docker/docker-compose.fullstack.yaml ps

# 查看服务日志
docker-compose -f build/docker/docker-compose.fullstack.yaml logs -f server

# 访问Web界面：http://<服务器IP>:8002
# 默认账号：admin / 你配置的ADMIN_PASSWORD
```

### 🔧 常用运维命令
```bash
# 查看所有服务状态
docker-compose -f build/docker/docker-compose.fullstack.yaml ps

# 查看服务日志
docker-compose -f build/docker/docker-compose.fullstack.yaml logs -f server  # 查看主服务日志
docker-compose -f build/docker/docker-compose.fullstack.yaml logs -f worker  # 查看Worker日志
docker-compose -f build/docker/docker-compose.fullstack.yaml logs -f --tail 100  # 查看最近100行日志

# 扩展Worker节点（比如扩展到10个Worker）
docker-compose -f build/docker/docker-compose.fullstack.yaml up -d --scale worker=10

# 停止服务
docker-compose -f build/docker/docker-compose.fullstack.yaml stop

# 重启服务
docker-compose -f build/docker/docker-compose.fullstack.yaml restart

# 升级版本
docker-compose -f build/docker/docker-compose.fullstack.yaml down
git pull
docker-compose -f build/docker/docker-compose.fullstack.yaml build --pull
docker-compose -f build/docker/docker-compose.fullstack.yaml up -d

# 完全卸载（数据会保留在持久化卷中）
docker-compose -f build/docker/docker-compose.fullstack.yaml down -v
```

### 💪 Full Stack 对比其他部署方案的优势

| 特性 | 基础部署 | 工具盒部署 | Full Stack部署 |
|------|----------|------------|----------------|
| 内置安全工具 | ❌ 仅核心 | ✅ 全量工具 | ✅ 全量工具 + 额外优化 |
| PostgreSQL持久化 | ❌ 默认SQLite | ❌ 默认SQLite | ✅ 生产级PostgreSQL |
| Redis分布式队列 | ❌ 无 | ❌ 无 | ✅ 支持分布式扫描 |
| 多Worker扩展 | ❌ 单节点 | ❌ 单节点 | ✅ 可无限横向扩展 |
| 长时间扫描支持 | ⚠️ 无资源限制 | ⚠️ 无资源限制 | ✅ 内置超时和资源保护 |
| 健康检查 | ❌ 无 | ❌ 无 | ✅ 全组件健康检查 + 自动恢复 |
| 日志轮转 | ❌ 无 | ❌ 无 | ✅ 生产级日志轮转，避免磁盘爆满 |
| 开箱即用 | ⚠️ 需要手动装工具 | ✅ 开箱即用 | ✅ 完全开箱即用，零配置 |
| 适用场景 | 测试/小型扫描 | 个人使用 | 企业级/大规模/长时间扫描 |

---

## 📝 配置调整说明

### 修改默认端口
编辑`.env`文件，修改`OSM_SERVER_PORT`配置：
```env
OSM_SERVER_PORT=8080  # 修改为你想要的端口
```

### 调整Worker资源限制
编辑`docker-compose.fullstack.yaml`中worker服务的resources配置：
```yaml
resources:
  limits:
    cpus: '8'  # 每个Worker最多使用8核
    memory: 16G  # 每个Worker最多使用16GB内存
  reservations:
    cpus: '2'
    memory: 4G
```

### 启用HTTPS
编辑`osm-settings.fullstack.yaml`中的server.tls配置：
```yaml
tls:
  enabled: true
  cert_file: "/path/to/your/cert.pem"
  key_file: "/path/to/your/key.pem"
```
然后在docker-compose中挂载证书文件到容器内。

---

## ❓ 常见问题

### Q: 镜像构建时间太长？
A: Full Stack镜像包含大量工具，首次构建需要30-60分钟，可以使用官方预构建镜像加速。

### Q: 扫描任务执行慢？
A: 可以通过增加Worker节点数量和调整Worker资源配额来提升扫描速度。

### Q: 数据备份怎么做？
```bash
# 备份PostgreSQL数据
docker exec osmedeus-postgres pg_dump -U osmedeus osmedeus > backup.sql

# 备份工作空间数据
docker run --rm -v osmedeus-workspaces:/workspaces -v $(pwd):/backup alpine tar zcvf /backup/workspaces-backup.tar.gz /workspaces
```

### Q: 如何升级到最新版本？
```bash
# 停止服务
docker-compose -f build/docker/docker-compose.fullstack.yaml down

# 拉取最新代码
git pull

# 重新构建镜像
docker-compose -f build/docker/docker-compose.fullstack.yaml build --pull

# 重新启动服务
docker-compose -f build/docker/docker-compose.fullstack.yaml up -d
```
