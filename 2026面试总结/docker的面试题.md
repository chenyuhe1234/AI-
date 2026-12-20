# docker的面试题

#### 问题1:什么是 Docker？它和虚拟机（VM）有什么区别？

> **虚拟机(VM)**

```java
// 每个虚拟机都包含完整的客户操作系统（Guest OS）、必要的二进制文件和库。这意味着即使你只想运行一个简单的 Python 脚本，你也得为它启动一个几 GB 大小的 Windows 或 Linux 系统。这就像为了喝一杯水，专门盖了一座带自来水厂的房子。
```
---
> **Docker容器**

```java
// 容器直接运行在宿主机的内核上，它们之间共享内核资源。容器内只包含应用运行所需的最小化库文件。这就像你住在公寓里，大家共享电梯、水管和地基，但你依然有自己独立的房间。
```
---

#### 问题2:解释一下 Docker 的三个核心概念：镜像（Image）、容器（Container）、仓库（Repository）。

```java
// 镜像：只读的模板，包含运行应用所需的代码、库、环境变量和配置文件（类似类的定义）。
  // 分层存储：UnionFS，多层叠加。

// 容器：镜像的运行实例，是可读写的（类似类的实例）。容器被删除后，其读写层数据通常也会丢失（除非挂载卷）。


// 仓库：存放镜像的地方（如 Docker Hub, 阿里云镜像仓库）。分为公开和私有。
```
---

#### 问题3:如何优化 Docker 镜像的大小？

```java
// 1.选择轻量级基础镜像（如 alpine, distroless）。
// 2.多阶段构建（Multi-stage builds）：编译环境和运行环境分离，只拷贝最终产物。
// 3.合并 RUN 指令：减少镜像层数（Layer），并清理缓存（如 apt-get clean, rm -rf /var/cache/apk/*）。
// 4.使用 .dockerignore 排除不必要的文件。
```
---

#### 问题4:. 容器退出了，怎么查看日志？容器还在运行但无法访问，怎么调试？

```java
// 1.查看日志：docker logs <container_id> (支持 -f, --tail)。
// 2.调试运行中容器：docker exec -it <container_id> /bin/bash (或 /bin/sh) 进入容器内部排查。
```
---

#### 问题5:Docker 和 Kubernetes (K8s) 的关系？

```java
// 1.Docker 是容器运行时（Runtime）的一种（虽然现在 K8s 逐渐转向 containerd/CRI-O，但 Docker 构建的镜像依然通用）。
// 2.Docker 负责单机容器的生命周期；K8s 负责集群级别的容器编排、调度、自愈、扩缩容。
```
---

#### 问题6:`**docker run**` 命令背后发生了什么？

```java
// 检查本地是否有镜像 -> 没有则拉取 -> 分配文件系统（挂载可写层） -> 配置网络（分配 IP、端口映射） -> 设置 Cgroups 限制 -> 设置 Namespace 隔离 -> 执行指定命令 -> 返回 PID。
```
---

#### 问题7:docker的核心技术原理

```java
// Namespace（命名空间）：实现资源隔离。
 // PID（进程隔离）、NET（网络隔离）、IPC（进程间通信）、MNT（挂载点）、UTS（主机名）、USER（用户隔离）。

// Cgroups（控制组）：实现资源限制。
  // 限制 CPU 使用率、内存上限、磁盘 I/O 等，防止某个容器拖垮宿主机。

// UnionFS（联合文件系统）：实现分层存储。
  // 镜像分层构建，容器启动时在最上层添加一个可写层（Copy-on-Write 机制）。
```
---

#### 问题8:docker常用的命令

> **启动容器**

```java
docker run [选项] 镜像名 [命令]
```
---
> **查看容器状态**

```java
docker ps
// docker ps -a：查看所有容器（包括已停止的）
// docker ps -q：只输出容器 ID（常用于脚本批量操作，如 docker stop $(docker ps -q)）。
// docker ps --filter "status=exited"：筛选特定状态的容器。
```
---
> **停止删除**

```java
// docker stop <容器ID/名称>   # 优雅停止（发送 SIGTERM）
// docker kill <容器ID/名称>   # 强制杀死（发送 SIGKILL）
// docker rm <容器ID/名称>     # 删除已停止的容器
// docker rm -f <容器ID/名称>  # 强制删除运行中的容器
```
---
> **查看容器日志**

```java
docker logs [选项] <容器ID/名称>

// 常用参数
   // -f (follow)：实时跟踪日志输出（类似 tail -f）。
   // --tail 100：只看最后 100 行。
   // --since 2026-03-16T10:00:00：查看特定时间之后的日志。
  // -t：显示时间戳。

// 场景题：线上服务报错，怎么快速看最近 500 行日志并实时监控？
   // docker logs -f --tail 500 my-app
  
```
---
> **进入容器的命令**

```java
docker exec -it <容器ID/名称> /bin/bash
# 如果镜像没有 bash (如 alpine)，则用 sh
docker exec -it <容器ID/名称> /bin/sh
```
---
> **查看容器详情**

```java
docker inspect <容器ID/名称>


// 作用：返回 JSON 格式的详细配置（IP 地址、挂载点、环境变量、启动命令等）。

  // 技巧：配合 jq 或 grep 提取特定信息，例如获取 IP：
  
  // docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <容器ID>
  
```
---
> **构建镜像 - dockerFile文件**

```java
// docker build -t <镜像名:标签> .
```
---
> **查看与清理镜像**

```java
docker images             # 列出本地镜像
docker rmi <镜像ID/名称>   # 删除镜像
docker image prune -a     # 清理所有悬空（dangling）和未使用的镜像（慎用）
```
---
> **导入导出与保存**

```java
docker save -o my-app.tar <镜像名>   # 导出镜像为 tar 包（离线传输用）
docker load -i my-app.tar            # 从 tar 包加载镜像
docker export <容器ID> > container.tar # 导出容器文件系统（不含镜像历史）
docker import container.tar          # 导入为镜像
```
---