# SP1 Cluster 项目指南

## 📁 项目结构

```
sp1-cluster/
├── infra/                          # 基础设施配置
│   ├── docker-compose.test.yml     # 测试/生产环境配置（推荐使用）
│   ├── docker-compose.yml          # 原始配置（参考）
│   └── monitor-cluster.sh          # 集群监控脚本
│
├── examples/                       # 示例代码
│   └── simple_cluster_prover_http_fixed.rs  # 客户端适配器（HTTP API）
│
├── bin/                            # 服务二进制
│   ├── api/                        # API 服务
│   ├── coordinator/                # 协调器服务
│   ├── node/                       # Worker 节点
│   └── cli/                        # 命令行工具
│
├── crates/                         # 共享库
│   ├── common/                     # 通用代码
│   ├── artifact/                   # Artifact 存储
│   └── worker/                     # Worker 逻辑
│
└── docs/                           # 文档（下面列出）
```

## 📚 重要文档

### 快速入门

| 文档 | 说明 | 用途 |
|------|------|------|
| **README_QUICKSTART.md** | 项目概览 | 快速了解项目和核心特性 |
| **GETTING_STARTED.md** | 详细启动指南 | ⭐ 启动集群、配置多 GPU |
| **CLIENT_FIXED.md** | 客户端集成 | ⭐ 从代码调用集群 |

### 深入理解

| 文档 | 说明 | 适用场景 |
|------|------|----------|
| **TASK_ALLOCATION_GUIDE.md** | 任务分配规则 | 了解 CPU/GPU 如何分配任务 |
| **GPU_OPTIMIZATION.md** | GPU 性能优化 | 提升 GPU 利用率和吞吐量 |
| **WHY_CPU_IDLE.md** | CPU 空闲原因 | 理解为什么 CPU 利用率低是正常的 |
| **FINAL_FIX.md** | 客户端修复说明 | 了解序列化问题的修复过程 |

### 开发参考

| 文档 | 说明 |
|------|------|
| **README.md** | 原始项目文档（上游） |

## 🛠️ 重要脚本

### 集群管理

```bash
# 监控脚本
infra/monitor-cluster.sh stats      # 查看集群统计
infra/monitor-cluster.sh watch      # 实时监控任务
infra/monitor-cluster.sh full       # 完整仪表板

# GPU 管理
./add-gpu-worker.sh                 # 快速添加 GPU Worker
```

### Docker Compose

```bash
# 使用测试配置（推荐）
docker compose -f infra/docker-compose.test.yml up -d
docker compose -f infra/docker-compose.test.yml down
docker compose -f infra/docker-compose.test.yml restart
```

## 🎯 快速场景指南

### 场景 1: 首次启动集群

```bash
# 1. 阅读文档
cat GETTING_STARTED.md

# 2. 启动集群
cd infra
docker compose -f docker-compose.test.yml up -d

# 3. 验证状态
./monitor-cluster.sh stats
nvidia-smi
```

### 场景 2: 从代码调用集群

```bash
# 1. 阅读客户端集成文档
cat CLIENT_FIXED.md

# 2. 复制客户端适配器
cp examples/simple_cluster_prover_http_fixed.rs your-project/

# 3. 在代码中使用
# 参考 CLIENT_FIXED.md 中的示例
```

### 场景 3: 添加多个 GPU

```bash
# 方式 1: 使用自动化脚本
./add-gpu-worker.sh

# 方式 2: 手动编辑
# 参考 GETTING_STARTED.md 第三节
nano infra/docker-compose.test.yml
```

### 场景 4: 优化 GPU 性能

```bash
# 1. 阅读优化指南
cat GPU_OPTIMIZATION.md

# 2. 调整配置
nano infra/docker-compose.test.yml
# 修改 WORKER_MAX_WEIGHT_OVERRIDE

# 3. 重启服务
cd infra
docker compose -f docker-compose.test.yml restart gpu0
```

### 场景 5: 调试问题

```bash
# 1. 查看日志
docker compose -f infra/docker-compose.test.yml logs -f

# 2. 查看特定服务
docker compose -f infra/docker-compose.test.yml logs gpu0
docker compose -f infra/docker-compose.test.yml logs api

# 3. 检查集群状态
cd infra
./monitor-cluster.sh stats

# 4. 检查 GPU
nvidia-smi
```

## 🔧 核心配置文件

### docker-compose.test.yml

**位置**: `infra/docker-compose.test.yml`

**关键配置项**:

```yaml
# GPU Worker
gpu0:
  environment:
    - WORKER_MAX_WEIGHT_OVERRIDE=64    # GPU 并发能力
    - CUDA_VISIBLE_DEVICES=0           # GPU ID
  deploy:
    resources:
      limits:
        memory: 70G                     # 内存限制
```

**常见修改**:
- 调整 `WORKER_MAX_WEIGHT_OVERRIDE`: 控制并发任务数
- 添加更多 `gpu1`, `gpu2` 节点: 扩展 GPU 数量
- 修改 `memory`: 根据任务需求调整

### simple_cluster_prover_http_fixed.rs

**位置**: `examples/simple_cluster_prover_http_fixed.rs`

**用途**: 客户端适配器，提供简单的 API 调用集群

**核心方法**:
```rust
// 连接集群
SimpleClusterProver::new("http://server-ip".to_string())

// Setup (本地)
prover.setup(elf_bytes)

// 生成 proof (集群)
prover.prove_compressed(&pk, &stdin)
```

### monitor-cluster.sh

**位置**: `infra/monitor-cluster.sh`

**命令**:
```bash
./monitor-cluster.sh stats    # 查看统计
./monitor-cluster.sh watch    # 实时监控
./monitor-cluster.sh full     # 完整仪表板
```

## 📊 关键概念

### WORKER_MAX_WEIGHT

- **定义**: Worker 可以同时处理的任务总 Weight
- **单位**: GB (任务所需的 RAM)
- **任务 Weight**:
  - ProveShard: 4GB
  - RecursionReduce: 3GB
  - RecursionDeferred: 3GB

**计算公式**:
```
并发任务数 ≈ WORKER_MAX_WEIGHT / 4
```

**示例**:
- WORKER_MAX_WEIGHT=24 → 6 个并发任务
- WORKER_MAX_WEIGHT=64 → 16 个并发任务

### 任务类型

| 任务类型 | Worker 类型 | Weight | 说明 |
|---------|------------|--------|------|
| Controller | CPU | 4GB | 主控任务，协调证明生成 |
| ProveShard | GPU | 4GB | Shard 证明，并行执行 |
| RecursionReduce | GPU | 3GB | 递归合并 |
| RecursionDeferred | GPU | 3GB | 延迟递归 |
| ShrinkWrap | GPU | 4GB | 压缩包装 |
| PlonkWrap | CPU | 32GB | PLONK 包装 |
| Groth16Wrap | CPU | 14GB | Groth16 包装 |

### 端口说明

| 端口 | 服务 | 协议 | 说明 |
|------|------|------|------|
| 3000 | API | HTTP | Artifact 上传/下载 |
| 3001 | API | gRPC | Proof 请求管理 |
| 6379 | Redis | TCP | Artifact 存储 |
| 5432 | PostgreSQL | TCP | 任务状态数据库 |
| 50052 | Coordinator | gRPC | Worker 协调 |

## 🔍 常见问题速查

| 问题 | 查看文档 | 快速解决 |
|------|---------|---------|
| 如何启动集群？ | GETTING_STARTED.md | `docker compose -f infra/docker-compose.test.yml up -d` |
| 如何从代码调用？ | CLIENT_FIXED.md | 复制 `simple_cluster_prover_http_fixed.rs` |
| 如何添加 GPU？ | GETTING_STARTED.md 第三节 | 运行 `./add-gpu-worker.sh` |
| GPU 利用率低？ | GPU_OPTIMIZATION.md | 增加 `WORKER_MAX_WEIGHT_OVERRIDE` |
| CPU 利用率低？ | WHY_CPU_IDLE.md | 这是正常的（Compressed 模式特性） |
| 任务一直失败？ | FINAL_FIX.md | 检查客户端序列化是否正确 |
| 服务启动失败？ | - | 查看日志: `docker compose logs` |

## 📖 推荐阅读顺序

### 初次使用者

1. **README_QUICKSTART.md** - 快速了解项目
2. **GETTING_STARTED.md** - 启动集群
3. **CLIENT_FIXED.md** - 集成到代码

### 运维人员

1. **GETTING_STARTED.md** - 部署集群
2. **GPU_OPTIMIZATION.md** - 性能优化
3. **monitor-cluster.sh** - 日常监控

### 开发者

1. **TASK_ALLOCATION_GUIDE.md** - 理解任务分配
2. **CLIENT_FIXED.md** - 客户端集成
3. **FINAL_FIX.md** - 了解技术细节

## 💡 最佳实践

### 性能优化

1. **GPU Worker 配置**:
   - 80GB GPU: WORKER_MAX_WEIGHT=48-64
   - 40GB GPU: WORKER_MAX_WEIGHT=24-32
   - 预留 10-20% 内存作为缓冲

2. **多 GPU 扩展**:
   - 使用独立 Worker (gpu0, gpu1, gpu2...)
   - 每个 Worker 绑定单个 GPU
   - 避免单 Worker 使用多 GPU

3. **监控**:
   - 定期运行 `monitor-cluster.sh stats`
   - 使用 `nvidia-smi` 监控 GPU 内存
   - 查看日志及时发现问题

### 故障排查

1. **日志优先**: 先查看 Docker logs
2. **隔离问题**: 单独重启有问题的服务
3. **完全重置**: 必要时使用 `docker compose down` + `up -d`

### 开发建议

1. **测试环境**: 使用 docker-compose.test.yml
2. **生产环境**: 调整资源限制和副本数
3. **客户端**: 使用 simple_cluster_prover_http_fixed.rs 模板

## 🎓 学习路径

```
第 1 天: 启动集群
  └─ GETTING_STARTED.md → 启动单 GPU 集群

第 2 天: 客户端集成
  └─ CLIENT_FIXED.md → 从代码调用集群

第 3 天: 性能优化
  └─ GPU_OPTIMIZATION.md → 提升吞吐量

第 4 天: 深入理解
  └─ TASK_ALLOCATION_GUIDE.md → 理解任务调度

第 5 天: 扩展集群
  └─ add-gpu-worker.sh → 添加多 GPU
```

---

**快速链接**:
- 启动: [GETTING_STARTED.md](GETTING_STARTED.md)
- 客户端: [CLIENT_FIXED.md](CLIENT_FIXED.md)
- 优化: [GPU_OPTIMIZATION.md](GPU_OPTIMIZATION.md)
- 监控: `infra/monitor-cluster.sh`

