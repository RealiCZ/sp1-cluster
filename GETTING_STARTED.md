# SP1 Cluster 快速启动指南

## 一、单 GPU 启动

### 1. 启动集群

```bash
cd /home/ubuntu/sp1-cluster/infra
docker compose -f docker-compose.test.yml up -d
```

### 2. 检查状态

```bash
# 查看所有服务
docker compose -f docker-compose.test.yml ps

# 查看集群统计
./monitor-cluster.sh stats
```

### 3. 停止集群

```bash
docker compose -f docker-compose.test.yml down
```

## 二、配置说明

### 当前配置（单 GPU）

```yaml
# infra/docker-compose.test.yml
gpu0:
  environment:
    - WORKER_MAX_WEIGHT_OVERRIDE=64  # GPU 并发能力 (24-72 推荐)
  deploy:
    resources:
      limits:
        memory: 70G                   # Docker 内存限制
      reservations:
        memory: 64G                   # 保证分配的内存
```

**WORKER_MAX_WEIGHT 说明：**
- **Weight = 任务所需的 RAM (GB)**
- ProveShard 任务: 4GB
- RecursionReduce 任务: 3GB
- 64GB 配置 = 最多 16 个并发任务

**推荐值（根据 GPU 内存）：**
- 40GB GPU → WORKER_MAX_WEIGHT=24
- 80GB GPU → WORKER_MAX_WEIGHT=48-64 (推荐)
- 80GB GPU → WORKER_MAX_WEIGHT=72 (激进，需监控)

## 三、多 GPU 配置

### 方式 1：添加更多 GPU Worker（推荐）

编辑 `infra/docker-compose.test.yml`，在文件末尾添加：

```yaml
  # GPU 1
  gpu1:
    image: ghcr.io/succinctlabs/sp1-cluster:node-gpu-v1.0.4
    environment:
      - NODE_COORDINATOR_RPC=http://coordinator:50051
      - WORKER_MAX_WEIGHT_OVERRIDE=64
      - NODE_ARTIFACT_STORE=redis
      - NODE_REDIS_NODES=redis://:redispassword@redis:6379/0
      - WORKER_TYPE=GPU
      - RUST_LOG=info,moongate_core=off
      - CUDA_VISIBLE_DEVICES=1           # 指定 GPU 1
    volumes:
      - ${HOME}/.sp1/circuits:/root/.sp1/circuits
    deploy:
      resources:
        limits:
          cpus: '8'
          memory: 70G
        reservations:
          cpus: '4'
          memory: 64G
    depends_on:
      - coordinator
      - redis
      - cpu-node
    runtime: nvidia

  # GPU 2
  gpu2:
    image: ghcr.io/succinctlabs/sp1-cluster:node-gpu-v1.0.4
    environment:
      - NODE_COORDINATOR_RPC=http://coordinator:50051
      - WORKER_MAX_WEIGHT_OVERRIDE=64
      - NODE_ARTIFACT_STORE=redis
      - NODE_REDIS_NODES=redis://:redispassword@redis:6379/0
      - WORKER_TYPE=GPU
      - RUST_LOG=info,moongate_core=off
      - CUDA_VISIBLE_DEVICES=2           # 指定 GPU 2
    volumes:
      - ${HOME}/.sp1/circuits:/root/.sp1/circuits
    deploy:
      resources:
        limits:
          cpus: '8'
          memory: 70G
        reservations:
          cpus: '4'
          memory: 64G
    depends_on:
      - coordinator
      - redis
      - cpu-node
    runtime: nvidia
```

**关键配置项：**
- `CUDA_VISIBLE_DEVICES`: 指定使用哪个 GPU (0, 1, 2, ...)
- `WORKER_MAX_WEIGHT_OVERRIDE`: 每个 GPU 的并发能力
- `memory`: 根据任务需求调整

### 方式 2：单 Worker 使用多 GPU

如果想让一个 worker 使用多个 GPU：

```yaml
gpu0:
  environment:
    - CUDA_VISIBLE_DEVICES=0,1,2  # 使用 GPU 0、1、2
    - WORKER_MAX_WEIGHT_OVERRIDE=192  # 3个GPU * 64GB
  deploy:
    resources:
      limits:
        memory: 210G  # 3个GPU的总内存
```

⚠️ **不推荐此方式**，因为：
- 单点故障风险
- 负载均衡不够灵活
- 推荐使用方式 1（多个独立 Worker）

### 启动多 GPU 配置

```bash
# 启动所有服务（包括新增的 GPU）
docker compose -f docker-compose.test.yml up -d

# 验证 GPU 配置
nvidia-smi

# 查看集群状态（应该显示多个 GPU Worker）
./monitor-cluster.sh stats
```

### 验证多 GPU 工作

```bash
# 查看 Worker 数量
./monitor-cluster.sh stats | grep "gpu_workers"
# 应该显示: gpu_workers: 3  (如果有 3 个 GPU)

# 查看 GPU 利用率
nvidia-smi dmon -s u -c 1
# 应该看到多个 GPU 都在工作
```

## 四、客户端调用

### 从代码调用集群

将 `examples/simple_cluster_prover_http_fixed.rs` 复制到您的项目：

```rust
mod simple_cluster_prover;
use simple_cluster_prover::SimpleClusterProver;

#[tokio::main]
async fn main() -> Result<()> {
    // 连接集群（只需要 API URL，不需要 Redis 地址）
    let prover = SimpleClusterProver::new(
        "http://your-server-ip".to_string()
    ).await?;
    
    // 本地 setup
    let (pk, vk) = prover.setup(elf_bytes);
    
    // 提交到集群生成 proof
    let proof = prover.prove_compressed(&pk, &stdin).await?;
    
    Ok(())
}
```

**端口说明：**
- `3000`: HTTP API (artifact 上传/下载)
- `3001`: gRPC API (proof 请求管理)

详细集成说明见 `CLIENT_FIXED.md`

## 五、监控与调试

### 实时监控

```bash
# 查看集群统计
./monitor-cluster.sh stats

# 实时监控任务分配
./monitor-cluster.sh watch

# 完整仪表板（每 5 秒刷新）
./monitor-cluster.sh full
```

### GPU 监控

```bash
# 查看 GPU 使用率
nvidia-smi

# 实时监控 GPU
watch -n 1 nvidia-smi

# 查看 GPU 计算利用率
nvidia-smi dmon -s u
```

### 查看日志

```bash
# 查看所有服务日志
docker compose -f docker-compose.test.yml logs -f

# 查看特定服务日志
docker compose -f docker-compose.test.yml logs -f gpu0
docker compose -f docker-compose.test.yml logs -f coordinator
docker compose -f docker-compose.test.yml logs -f api
```

## 六、性能优化

### GPU Worker 并发优化

根据 GPU 内存调整 `WORKER_MAX_WEIGHT_OVERRIDE`：

```bash
# 计算公式
并发任务数 = WORKER_MAX_WEIGHT / 4
# (ProveShard 任务需要 4GB)

# 示例
WORKER_MAX_WEIGHT=24  → 6 个并发任务
WORKER_MAX_WEIGHT=48  → 12 个并发任务
WORKER_MAX_WEIGHT=64  → 16 个并发任务
```

### CPU Worker 优化

如果需要处理 PLONK 或 Groth16 模式：

```yaml
cpu-node:
  environment:
    - WORKER_MAX_WEIGHT_OVERRIDE=32  # 根据 CPU 核心数调整
  deploy:
    resources:
      limits:
        cpus: '16'  # 增加 CPU 核心
```

### Redis 连接池优化

处理大量并发任务时：

```yaml
api:
  environment:
    - API_REDIS_POOL_SIZE=32  # 从 16 增加到 32
```

## 七、常见问题

### Q1: GPU 内存不足 (OOM)

**解决方案：**
```yaml
# 降低 WORKER_MAX_WEIGHT
WORKER_MAX_WEIGHT_OVERRIDE=48  # 从 64 降到 48
```

### Q2: 任务处理很慢

**检查：**
1. GPU 是否满载：`nvidia-smi`
2. 队列长度：`./monitor-cluster.sh stats | grep queue`
3. Worker 数量：是否可以添加更多 GPU

### Q3: 服务启动失败

**检查：**
```bash
# 查看错误日志
docker compose -f docker-compose.test.yml logs

# 检查端口占用
netstat -tlnp | grep -E "3000|3001|6379|5432"

# 重启服务
docker compose -f docker-compose.test.yml restart
```

### Q4: Worker 未注册

**解决方案：**
```bash
# 1. 检查 Coordinator 是否运行
docker compose -f docker-compose.test.yml ps coordinator

# 2. 检查 Worker 日志
docker compose -f docker-compose.test.yml logs gpu0 | grep -i error

# 3. 重启 Worker
docker compose -f docker-compose.test.yml restart gpu0
```

## 八、系统要求

### 硬件要求

**最小配置：**
- CPU: 8 核
- 内存: 64GB
- GPU: 1 x NVIDIA GPU (40GB+ VRAM)
- 存储: 100GB SSD

**推荐配置：**
- CPU: 16 核+
- 内存: 128GB+
- GPU: 1-4 x NVIDIA H100/A100 (80GB VRAM)
- 存储: 500GB+ NVMe SSD

### 软件要求

- Docker 20.10+
- Docker Compose 2.0+
- NVIDIA Driver 525+
- NVIDIA Container Toolkit
- Linux Kernel 5.15+

## 九、快速参考

```bash
# 启动集群
docker compose -f docker-compose.test.yml up -d

# 查看状态
./monitor-cluster.sh stats

# 查看 GPU
nvidia-smi

# 查看日志
docker compose -f docker-compose.test.yml logs -f

# 重启服务
docker compose -f docker-compose.test.yml restart

# 停止集群
docker compose -f docker-compose.test.yml down
```

---

更多详细信息：
- 客户端集成: `CLIENT_FIXED.md`
- 任务分配规则: `TASK_ALLOCATION_GUIDE.md`
- GPU 优化: `GPU_OPTIMIZATION.md`

