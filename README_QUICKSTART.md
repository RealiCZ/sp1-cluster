# SP1 Cluster - 分布式证明生成集群

基于 [Succinct SP1](https://github.com/succinctlabs/sp1) 的高性能分布式 zkVM 证明生成集群。

## 🚀 快速启动

### 单 GPU 启动

```bash
# 1. 启动集群
cd infra
docker compose -f docker-compose.test.yml up -d

# 2. 查看状态
./monitor-cluster.sh stats

# 3. 查看 GPU
nvidia-smi
```

### 从代码调用

```rust
use simple_cluster_prover::SimpleClusterProver;

// 连接到集群（只需要 API URL）
let prover = SimpleClusterProver::new("http://your-server-ip".to_string()).await?;

// Setup (本地执行)
let (pk, vk) = prover.setup(elf_bytes);

// 生成 proof (集群执行)
let proof = prover.prove_compressed(&pk, &stdin).await?;
```

## 📚 文档

- **[GETTING_STARTED.md](GETTING_STARTED.md)** - 完整启动指南，包含多 GPU 配置
- **[CLIENT_FIXED.md](CLIENT_FIXED.md)** - 客户端集成指南（HTTP API，无需 Redis）
- **[GPU_OPTIMIZATION.md](GPU_OPTIMIZATION.md)** - GPU 性能优化指南
- **[TASK_ALLOCATION_GUIDE.md](TASK_ALLOCATION_GUIDE.md)** - 任务分配规则详解
- **[WHY_CPU_IDLE.md](WHY_CPU_IDLE.md)** - CPU 利用率低的原因分析

## ✨ 特性

- ✅ **单一 API 入口**：客户端只需要 API URL，无需 Redis 配置
- ✅ **GPU 加速**：支持多 GPU 并行处理
- ✅ **自动调度**：智能分配 CPU/GPU 任务
- ✅ **水平扩展**：轻松添加更多 GPU Worker
- ✅ **实时监控**：内置集群状态监控工具

## 🏗️ 架构

```
Client (HTTP/gRPC)
    ↓
API Service (Port 3000/3001)
    ↓
Coordinator
    ↓
Workers (CPU + GPU)
    ↓
Redis (Artifact Store)
```

## 📊 性能

**单 H100 GPU (80GB)：**
- 并发任务数：16 个 (WORKER_MAX_WEIGHT=64)
- 内存利用率：60-80%
- 处理速度：比默认配置快 2.67 倍

**4 x H100 GPU：**
- 并发任务数：64 个
- 线性扩展
- 4 倍吞吐量

## 🔧 系统要求

**最小配置：**
- CPU: 8 核
- RAM: 64GB
- GPU: 1 x NVIDIA GPU (40GB+ VRAM)
- 存储: 100GB SSD

**推荐配置：**
- CPU: 16 核+
- RAM: 128GB+
- GPU: 1-4 x NVIDIA H100/A100 (80GB VRAM)
- 存储: 500GB+ NVMe SSD

**软件要求：**
- Docker 20.10+
- Docker Compose 2.0+
- NVIDIA Driver 525+
- NVIDIA Container Toolkit

## 📦 服务组件

| 服务 | 端口 | 说明 |
|------|------|------|
| API HTTP | 3000 | Artifact 上传/下载 |
| API gRPC | 3001 | Proof 请求管理 |
| Redis | 6379 | Artifact 存储 |
| PostgreSQL | 5432 | 任务状态数据库 |
| Coordinator | 50052 | Worker 协调 |

## 🛠️ 常用命令

```bash
# 启动集群
docker compose -f infra/docker-compose.test.yml up -d

# 查看状态
cd infra && ./monitor-cluster.sh stats

# 实时监控
cd infra && ./monitor-cluster.sh watch

# 查看日志
docker compose -f infra/docker-compose.test.yml logs -f

# 重启服务
docker compose -f infra/docker-compose.test.yml restart

# 停止集群
docker compose -f infra/docker-compose.test.yml down
```

## 🎯 性能优化

### GPU 并发优化

根据 GPU 内存调整并发能力：

```yaml
# infra/docker-compose.test.yml
gpu0:
  environment:
    - WORKER_MAX_WEIGHT_OVERRIDE=64  # 调整此值
  deploy:
    resources:
      limits:
        memory: 70G  # 相应调整内存
```

**推荐值：**
- 40GB GPU → 24 (6 个并发任务)
- 80GB GPU → 48-64 (12-16 个并发任务)

### 添加更多 GPU

```yaml
# 在 docker-compose.test.yml 中添加
gpu1:
  # ... (复制 gpu0 配置)
  environment:
    - CUDA_VISIBLE_DEVICES=1  # 指定 GPU ID
```

详细说明见 [GETTING_STARTED.md](GETTING_STARTED.md)

## 📈 监控工具

### 集群监控

```bash
cd infra

# 查看统计信息
./monitor-cluster.sh stats

# 实时监控任务
./monitor-cluster.sh watch

# 完整仪表板
./monitor-cluster.sh full
```

### GPU 监控

```bash
# 查看 GPU 状态
nvidia-smi

# 实时监控
watch -n 1 nvidia-smi

# 查看利用率
nvidia-smi dmon -s u
```

## 🔍 故障排查

### 查看日志

```bash
# 所有服务
docker compose -f infra/docker-compose.test.yml logs -f

# 特定服务
docker compose -f infra/docker-compose.test.yml logs -f gpu0
docker compose -f infra/docker-compose.test.yml logs -f api
docker compose -f infra/docker-compose.test.yml logs -f coordinator
```

### 重启服务

```bash
# 重启所有服务
docker compose -f infra/docker-compose.test.yml restart

# 重启特定服务
docker compose -f infra/docker-compose.test.yml restart gpu0
```

### 完全重置

```bash
# 停止并删除所有容器、网络
docker compose -f infra/docker-compose.test.yml down

# 清理数据（可选）
docker compose -f infra/docker-compose.test.yml down -v

# 重新启动
docker compose -f infra/docker-compose.test.yml up -d
```

## 🤝 贡献

基于 [SP1 Cluster](https://github.com/succinctlabs/sp1-cluster) 进行优化改进。

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

