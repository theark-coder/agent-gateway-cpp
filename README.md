# Agent Gateway C++

**面向长耗时 AI Agent 任务的 C++17 异步 HTTP 网关。** 提交请求不必等待任务执行结束：服务先返回 `202 Accepted` 和任务 ID，客户端随后查询状态或发起取消。后台通过固定线程池和有界队列执行任务，队列无法接收任务时返回 `503`，避免积压无限增长。

**技术栈：** C++17 · Linux / WSL2 · CMake / CTest · MySQL · Redis · Python · Docker · GitHub Actions

[v1.0.0 发布记录](https://github.com/theark-coder/agent-gateway-cpp/releases/tag/v1.0.0) · [CI 工作流](.github/workflows/ci.yml) · [快速演示](#快速演示)

## 设计与取舍

| 遇到的问题 | 怎么解决 |
| --- | --- |
| 长任务占住 HTTP 请求，提交高峰容易堆积 | HTTP 层接受任务后立即返回任务 ID；4 个工作线程和 64 个等待槽位限制并发与排队。 |
| 任务超过时限，或取消与执行完成发生竞争 | 用任务状态机约束状态转换；取消和截止时间采用协作式控制，不强制终止工作线程。 |
| 客户端重试可能重复提交，进程重启可能丢失状态 | 支持幂等键；启用 MySQL 后，通过 Repository 持久化任务并在启动时处理未完成记录。默认演示使用内存存储。 |
| 高频查询和突发提交可能压垮后端 | 可选 Redis 缓存任务读取并限制提交速率；缓存不替代 MySQL 持久化。 |

```text
HTTP 客户端 → 提交 / 查询 / 取消
                  │
                  ▼
             HTTP 网关 → TaskService → 内存或 MySQL Repository
                  │                        └─ 可选 Redis 读缓存
                  ▼
             有界队列 → 固定线程池 → 执行并更新状态
```

仓库也包含独立的有界 Agent Loop、工具调用和 Python JSONL 适配器。下面的 HTTP 示例用模拟工作验证任务调度，不需要模型密钥，也不发起模型请求。

## 快速演示

建议在 Ubuntu 或 WSL2 中运行。需要支持 C++17 的编译器、CMake 3.16+、Git、Python 3 和 `curl`。首次配置会拉取固定版本的 `cpp-httplib` 和 `nlohmann/json`；演示不需要启动 MySQL 或 Redis。

**终端 1：** 在仓库根目录构建并启动本地 HTTP 服务。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
env -u MYSQL_HOST -u REDIS_HOST -u AGENT_API_KEY ./build/agent_http_server 8080
```

**终端 2：** 检查服务、提交任务，再查询提交响应里的 `status_url`。

```bash
BASE=http://127.0.0.1:8080
curl -fsS "$BASE/health"
curl -i -X POST "$BASE/api/v1/tasks" \
  -H 'Content-Type: application/json' \
  -d '{"title":"demo task","work_ms":300,"deadline_ms":5000}'
# 将下方路径替换为提交响应里的 status_url；全新进程的首个任务通常为 1。
curl -fsS "$BASE/api/v1/tasks/1"
```

提交应返回 `202 Accepted`。查询时，状态随执行进度变化；正常完成后为 `completed`。运行中的任务可用 `POST /api/v1/tasks/{id}/cancel` 请求取消。示例仅绑定本机回环地址。

## 测试与复现

[v1.0.0 发布记录](https://github.com/theark-coder/agent-gateway-cpp/releases/tag/v1.0.0)记载了 **42/42 项本地 CTest 通过**，以及 MySQL、Redis 集成测试通过。这是发布时的结果，不是吞吐量或生产容量指标。

```bash
env -u MYSQL_HOST -u REDIS_HOST -u AGENT_API_KEY ctest --test-dir build --output-on-failure
```

GitHub Actions 运行不依赖已启动数据库的 CTest、Redis 集成测试，以及容器健康检查和鉴权冒烟测试。需要在 Ubuntu 上编译 MySQL 和 Redis 相关目标时，先安装 `pkg-config`、`libmariadb-dev`、`libhiredis-dev`，再重新配置 CMake。

## 其他构建方式与阶段实验

<details>
<summary>Windows 原生多配置构建（Visual Studio）</summary>

```powershell
cmake -S . -B build
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
.\build\Debug\agent_gateway.exe
```

`agent_gateway` 是基础命令行入口；HTTP 演示使用的是 `agent_http_server`。Linux 专用实验建议在 Ubuntu 或 WSL2 下运行。

</details>

- **Day 16 并发演示：** [正常执行](scripts/day16/demo_normal.sh)、[异常隔离](scripts/day16/demo_exception.sh)、[队列满](scripts/day16/demo_queue_full.sh)、[协作取消](scripts/day16/demo_cancellation.sh)、[优雅退出](scripts/day16/demo_shutdown.sh)。例如构建后执行 `bash scripts/day16/demo_queue_full.sh`。
- **独立网络实验：** [Day 18：epoll LT Echo](README_Day18.md)、[Day 19：长度前缀与背压](README_Day19.md)。
