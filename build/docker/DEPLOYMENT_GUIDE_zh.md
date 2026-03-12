# Osmedeus Full Stack 版本部署使用指南

## 1. 概述

Osmedeus Full Stack 是生产级别的安全扫描解决方案，内置了所有依赖的第三方安全工具和运行环境，开箱即用，无需用户额外安装任何依赖。支持长时间安全扫描和分布式扩展，适用于企业级安全团队使用。

### 1.1 包含组件
- **PostgreSQL 16**：持久化存储扫描结果、资产数据、任务信息
- **Redis 7**：分布式任务队列、缓存、节点通信
- **Server节点**：调度中心、API服务、Web管理界面
- **Worker节点**：扫描执行节点，支持横向扩展
- **全量安全工具**：内置上百个安全工具，覆盖侦察、端口扫描、Web扫描、SAST、漏洞检测等所有场景

### 1.2 版本优势
- 开箱即用，无需安装任何额外依赖
- 支持超长时间扫描（默认配置最长7天）
- 分布式架构，支持横向扩展Worker节点
- 数据持久化，扫描结果不会丢失
- 内置所有安全工具，版本统一管理
- 支持API调用和自动化集成

## 2. 环境准备

### 2.1 系统要求
- 操作系统：Linux（推荐Ubuntu 22.04+/CentOS 8+）、macOS 12+
- CPU：最低4核，推荐8核以上
- 内存：最低8GB，推荐16GB以上
- 磁盘：最低100GB可用空间，推荐500GB以上SSD
- 网络：公网访问权限，用于下载工具和扫描目标

### 2.2 依赖安装
需要先安装Docker和docker-compose：

#### Linux系统安装
```bash
# 安装Docker
curl -fsSL https://get.docker.com | bash

# 安装docker-compose
curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# 验证安装
docker --version
docker-compose --version
```

#### macOS系统安装
直接下载Docker Desktop安装即可：https://www.docker.com/products/docker-desktop/

## 3. 快速部署

### 3.1 单命令启动
```bash
# 下载部署配置文件
wget https://raw.githubusercontent.com/YouChenJun/osmedeus/osm-v5/build/docker/docker-compose.fullstack.yaml
wget https://raw.githubusercontent.com/YouChenJun/osmedeus/osm-v5/build/docker/osm-settings.fullstack.yaml

# 启动服务
docker-compose -f docker-compose.fullstack.yaml up -d
```

### 3.2 部署验证
```bash
# 查看服务状态
docker-compose -f docker-compose.fullstack.yaml ps

# 所有服务状态应为Up状态
# 访问Web界面：http://localhost:8002
# 默认账号：admin / osmedeus
```

### 3.3 分步部署说明
1. **创建工作目录**
```bash
mkdir -p /opt/osmedeus
cd /opt/osmedeus
```

2. **下载配置文件**
```bash
# 下载docker-compose配置
wget https://raw.githubusercontent.com/YouChenJun/osmedeus/osm-v5/build/docker/docker-compose.fullstack.yaml

# 下载osmedeus配置文件
wget https://raw.githubusercontent.com/YouChenJun/osmedeus/osm-v5/build/docker/osm-settings.fullstack.yaml
```

3. **修改配置（可选）**
根据需要修改`osm-settings.fullstack.yaml`中的配置，比如数据库密码、资源限制等。

4. **启动服务**
```bash
docker-compose -f docker-compose.fullstack.yaml up -d
```

5. **初始化系统**
首次启动需要等待1-2分钟完成系统初始化，包括安装基础工作流和工具。

## 4. 配置说明

### 4.1 环境变量配置
可以在`docker-compose.fullstack.yaml`中修改以下环境变量：

| 变量名 | 说明 | 默认值 |
|--------|------|--------|
| POSTGRES_PASSWORD | PostgreSQL数据库密码 | osmedeus@2024 |
| REDIS_PASSWORD | Redis密码 | osmedeus_redis |
| OSM_ADMIN_PASSWORD | 系统管理员密码 | osmedeus |
| OSM_MAX_SCAN_DURATION | 最长扫描时间，单位秒 | 604800（7天） |
| OSM_MAX_CONCURRENT_SCANS | 最大并发扫描任务数 | 10 |

### 4.2 数据库配置
默认使用内置的PostgreSQL服务，数据存储在本地卷`postgres-data`中。如果需要使用外部数据库，可以修改`osm-settings.fullstack.yaml`中的`database`配置：
```yaml
database:
  type: postgres
  host: your-postgres-host
  port: 5432
  user: osmedeus
  password: your-password
  dbname: osmedeus
```

### 4.3 Redis配置
默认使用内置的Redis服务，数据存储在本地卷`redis-data`中。如果需要使用外部Redis，可以修改`osm-settings.fullstack.yaml`中的`redis`配置：
```yaml
redis:
  host: your-redis-host
  port: 6379
  password: your-redis-password
  db: 0
```

### 4.4 LLM模型配置
如果需要使用Agent功能和LLM相关的工作流，需要在`osm-settings.fullstack.yaml`中配置LLM API：
```yaml
llm:
  provider: openai # 支持 openai, anthropic, gemini, deepseek, qwen
  api_key: your-api-key
  base_url: https://api.openai.com/v1 # 可选，自定义API地址
  model: gpt-4o # 模型名称
  max_tokens: 4096
  temperature: 0.7
```

### 4.5 工作流配置
自定义工作流可以挂载到容器的`/root/osmedeus-base/workflows/`目录：
在`docker-compose.fullstack.yaml`的server和worker服务中添加卷挂载：
```yaml
volumes:
  - ./your-workflows:/root/osmedeus-base/workflows/custom
```

### 4.6 资源限制配置
可以根据服务器配置调整容器的资源限制：
```yaml
services:
  server:
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
        reservations:
          cpus: '2'
          memory: 4G
  worker:
    deploy:
      resources:
        limits:
          cpus: '8'
          memory: 16G
        reservations:
          cpus: '4'
          memory: 8G
```

## 5. 使用指南

### 5.1 基础命令使用
```bash
# 查看服务状态
docker-compose -f docker-compose.fullstack.yaml ps

# 查看日志
docker-compose -f docker-compose.fullstack.yaml logs -f server
docker-compose -f docker-compose.fullstack.yaml logs -f worker

# 进入容器内部
docker-compose -f docker-compose.fullstack.yaml exec server bash

# 停止服务
docker-compose -f docker-compose.fullstack.yaml stop

# 启动服务
docker-compose -f docker-compose.fullstack.yaml start

# 重启服务
docker-compose -f docker-compose.fullstack.yaml restart

# 停止并删除服务（数据保留）
docker-compose -f docker-compose.fullstack.yaml down

# 完全删除服务（包括数据卷，谨慎使用）
docker-compose -f docker-compose.fullstack.yaml down -v
```

### 5.2 运行扫描任务
#### 方式1：Web界面操作
1. 访问 http://localhost:8002
2. 登录系统（默认账号admin/osmedeus）
3. 进入"任务管理"页面
4. 点击"新建任务"
5. 选择工作流，输入目标，提交任务

#### 方式2：命令行操作
```bash
# 进入server容器
docker-compose -f docker-compose.fullstack.yaml exec server bash

# 运行单目标扫描
osmedeus run -f full-recon -t example.com

# 运行多目标扫描
osmedeus run -f full-recon -T targets.txt -c 5

# 运行指定模块扫描
osmedeus run -m subdomain -t example.com

# 查看任务列表
osmedeus runs list

# 查看任务详情
osmedeus runs show <任务ID>
```

#### 方式3：API调用
```bash
# 获取API Token
curl -X POST http://localhost:8002/osm/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"osmedeus"}'

# 创建扫描任务
curl -X POST http://localhost:8002/osm/api/runs \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "flow": "full-recon",
    "target": "example.com",
    "params": {}
  }'
```

### 5.3 分布式扫描配置
#### 扩展Worker节点
修改`docker-compose.fullstack.yaml`中的worker副本数：
```yaml
worker:
  deploy:
    replicas: 5 # 启动5个Worker节点
```

重启服务生效：
```bash
docker-compose -f docker-compose.fullstack.yaml up -d --scale worker=5
```

#### 添加外部Worker节点
在其他服务器上运行以下命令加入集群：
```bash
docker run -d --name osmedeus-worker \
  --network host \
  osmedeus:fullstack \
  worker join --master-url http://<master-ip>:8002 --api-key <your-api-key>
```

### 5.4 工作流使用
#### 内置工作流列表
```bash
# 查看所有可用工作流
osmedeus workflow list
```

常用工作流：
- `full-recon`：完整域名侦察
- `web-scan`：Web漏洞扫描
- `port-scan`：端口扫描
- `sast-scan`：源代码SAST扫描
- `cloud-scan`：云资产扫描

#### 自定义工作流
将自定义的YAML工作流文件放到`./workflows`目录下，重启服务即可自动加载。

## 6. 运维管理

### 6.1 日志管理
```bash
# 查看所有服务日志
docker-compose -f docker-compose.fullstack.yaml logs -f

# 查看指定服务日志
docker-compose -f docker-compose.fullstack.yaml logs -f postgres
docker-compose -f docker-compose.fullstack.yaml logs -f redis
```

日志默认保留30天，可以通过修改docker日志配置调整保留时间。

### 6.2 数据备份
#### 备份PostgreSQL数据
```bash
docker-compose -f docker-compose.fullstack.yaml exec postgres pg_dump -U osmedeus osmedeus > backup.sql
```

#### 备份Redis数据
```bash
docker-compose -f docker-compose.fullstack.yaml exec redis redis-cli BGSAVE
docker cp $(docker-compose -f docker-compose.fullstack.yaml ps -q redis):/data/dump.rdb ./redis-backup.rdb
```

#### 恢复数据
```bash
# 恢复PostgreSQL
cat backup.sql | docker-compose -f docker-compose.fullstack.yaml exec -T postgres psql -U osmedeus osmedeus

# 恢复Redis
docker cp ./redis-backup.rdb $(docker-compose -f docker-compose.fullstack.yaml ps -q redis):/data/
docker-compose -f docker-compose.fullstack.yaml restart redis
```

### 6.3 版本升级
```bash
# 拉取最新镜像
docker pull docker.cnb.cool/xscan/hscan:latest

# 重启服务
docker-compose -f docker-compose.fullstack.yaml up -d
```

### 6.4 性能调优
1. 增加Worker节点副本数，提高并发扫描能力
2. 调整PostgreSQL和Redis的内存配置
3. 使用SSD磁盘提升IO性能
4. 根据扫描目标数量调整最大并发任务数

## 7. 常见问题

### 7.1 服务启动失败
1. 检查端口8002、5432、6379是否被占用
2. 查看服务日志定位具体错误：`docker-compose logs -f`
3. 确保Docker有足够的内存和CPU资源

### 7.2 扫描任务失败
1. 检查目标是否可以正常访问
2. 查看任务日志：`osmedeus runs logs <任务ID>`
3. 确认相关安全工具是否正常安装

### 7.3 扫描速度慢
1. 增加Worker节点数量
2. 调整最大并发任务数
3. 检查网络带宽是否足够
4. 调整扫描参数，减少不必要的扫描模块

### 7.4 数据丢失
1. 确认数据卷是否正确挂载
2. 定期备份数据库和Redis数据
3. 不要使用`docker-compose down -v`命令，会删除所有数据

### 7.5 自定义工具安装
```bash
# 进入容器
docker-compose -f docker-compose.fullstack.yaml exec server bash

# 安装自定义工具
osmedeus install binary --name <工具名>

# 提交镜像（可选）
# docker commit <容器ID> osmedeus-custom:latest
```
