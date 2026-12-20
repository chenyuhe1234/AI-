# JVM的面试题

#### 问题1:JVM的内存模型的核心区域

```java
// 1.栈
  // 1.1 核心用途：存储局部变量和方法调用信息。
  // 特点
    // 1.1.1 线程私有：每个线程都有自己独立的栈，线程之间互不干扰。
    // 1.1.2 生命周期短：随着方法的调用而创建，随着方法的结束而自动销毁（出栈）。
    // 1.1.3 速度快：内存分配和回收遵循“后进先出”（LIFO）原则，由 CPU 指令直接支持，效率极高。
    // 1.1.4 大小固定：栈的大小通常在启动时设定，如果递归过深或局部变量过多，会抛出 StackOverflowError。
// 2.堆
  //  2.1 存储对象实例和数组。
  // 特点
    // 2.1.1 线程共享：所有线程共享同一个堆内存，因此访问堆中的数据需要考虑线程安全问题。
    // 2.1.2 生命周期长：对象的生命周期由垃圾回收器（GC）管理。只要对象被引用，它就会一直存在；当没有引用指向它时，GC 会在适当的时候回收它
    // 2.1.3 速度较慢：内存分配和回收逻辑复杂，需要 GC 算法参与。
    // 2.1.4 大小灵活：可以通过 -Xms 和 -Xmx 参数调整，空间不足时会抛出 OutOfMemoryError。
// 3.方法区(元信息)
    // 3.1 用途 存储类信息、常量和静态变量。 运行时常量池
    // 3.1.1 
// 4.本地方法栈
// 5.程序计数器
```
---

#### 问题2:如何判断对象是否可以被回收

```java
// 引用计数法（Java 未采用）
  // 有循环引用问题。

// 可达性分析算法 (GC Roots)：
  // 从一组名为 GC Roots 的对象向下搜索，搜索过的路径称为引用链。
```
---

#### 问题3:常见的垃圾收集器 (Collectors) 及特点？

```java
// 1.Serial / Serial Old：单线程，简单高效，适合 Client 模式或嵌入式。
// 2.ParNew：Serial 的多线程版，配合 CMS 使用。
// 3.Parallel Scavenge / Parallel Old：关注吞吐量（CPU 运行代码时间/总时间），适合后台计算任务。
// 4.CMS (Concurrent Mark Sweep)
// 5.G1 (Garbage First) (JDK 9+ 默认)
```
---

#### 问题4: Minor GC, Major GC, Full GC 的区别？

```java
// 1.Minor GC (Young GC)：发生在新生代，频率高，速度快。
// 2.Major GC / Old GC：发生在老年代，速度较慢。
// 3.Full GC：清理整个堆（新生代 + 老年代 + 方法区）。速度最慢，应尽量避免。
```
---

#### 问题5:类加载的过程？

```java
// 1.加载 (Loading)：查找并加载类的二进制数据。
// 2.验证 (Verification)：确保字节码符合规范，安全。
// 3.准备 (Preparation)：为类变量分配内存并设置默认初始值（如 int=0, null），不是代码中赋的值。
// 4.解析 (Resolution)：将符号引用替换为直接引用。
// 5.初始化 (Initialization)：执行 <clinit>() 方法，给变量赋代码中的值，执行静态代码块。这是真正开始执行 Java 代码的阶段。
```
---

#### 问题6:双亲委派模型 (Parent Delegation Model)？

```java
// 当一个类加载器收到类加载请求时，它首先不会自己去尝试加载，而是把这个请求委派给父类加载器去完成。只有当父加载器反馈自己无法完成这个加载请求时，子加载器才会尝试自己去加载。

// Bootstrap (启动类加载器) -> Extension (扩展) -> Application (应用)。
```
---

#### 问题7:线上遇到OOM应该如何解决

```java
// 1.保留现场：确保启动参数加了 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp，自动生成 Dump 文件。

// 2.分析 Dump 文件：使用 MAT (Memory Analyzer Tool) 或 JVisualVM 打开 Dump 文件。

// 3.定位问题：

// 4.解决：修复代码逻辑，或调整堆大小 (-Xms, -Xmx)。
```
---

#### 问题8:内存溢出OOM的细分

| 错误类型 | 关键报错信息 | 核心区域 | 常见原因 | 关键参数 |
| --- | --- | --- | --- | --- |
| 堆溢出 | `Java heap space` | 堆 (Heap) | 内存泄漏、数据量过大 | `-Xmx`, `-XX:+HeapDump...` |
| 元空间溢出 | `Metaspace` | 元空间 | 动态代理多、类加载泄漏 | `-XX:MaxMetaspaceSize` |
| 栈溢出 | `StackOverflowError` | 虚拟机栈 | 死递归、调用链过长 | `-Xss` |
| 直接内存溢出 | `Direct buffer memory` | 堆外内存 | NIO 直接缓冲区未释放 | `-XX:MaxDirectMemorySize` |
| 线程创建失败 | `unable to create new native thread` | 本地内存/OS | 线程数过多、OS 限制 | `-Xss`, `ulimit` |
| GC 开销过大 | `GC overhead limit exceeded` | 堆 (Heap) | 频繁 GC 且回收极少 (濒死状态) | `-XX:-UseGCOverheadLimit` (慎用) |

---

#### 问题9:常见的OOM的特征与场景

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/meonarb5zjK6QqXx/img/647998ba-123e-4826-8c57-91e788b0b260.png)

---

#### 问题10:内存溢出常用的分析工具

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/meonarb5zjK6QqXx/img/1568a72d-c86a-4166-a183-d310670698c2.png)

---

#### 问题11:分析 OOM 的核心口诀

```java
// 1.一看报告 (Leak Suspects)
// 2.二看直方 (Histogram 按 Retained 排序)
// 3.三查引用 (Path to GC Roots)，定位静态集合或长生命周期对象。
// 4....
```
---

#### 问题12:jstack命令是干嘛 - 生成当前线程的快照

```java
// 作用
  // 它的核心作用是生成 Java 虚拟机当前时刻的线程快照（Thread Dump）。

// jstack 生成的线程快照主要用于解决以下问题：
  // 定位死锁 (Deadlock)：这是 jstack 最常用的场景。它可以自动检测并报告线程之间的死锁情况（例如：线程 A 等线程 B 的锁，线程 B 等线程 A 的锁）。
  // 排查程序卡顿/无响应：当 CPU 占用率 100% 或系统突然不响应时，通过 jstack 查看哪些线程处于 RUNNABLE 状态且正在执行耗时操作，或者哪些线程处于 BLOCKED/WAITING 状态在等待资源。
  // 分析线程状态分布：查看有多少线程在运行、多少在等待、多少在休眠，判断线程池是否已满或是否存在线程泄漏。
  // 定位异常堆栈：虽然不如日志直接，但在某些未捕获异常导致线程退出的场景下，可以看到线程退出前的堆栈。

```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/meonarb5zjK6QqXx/img/5daaf9c7-6803-4a94-a71a-7cf83afa5ba1.png)

---

#### 问题13:jmap命令的作用-生成堆的快照

```java
 // 作用
  // 它的主要作用是生成 Java 堆内存的快照（Heap Dump）或查看堆内存的详细统计信息。这个工具通常用于分析 Java 应用程序的内存使用情况，特别是排查内存泄漏（Memory Leak）和内存溢出（OutOfMemoryError, OOM）问题。

// 步骤
  // 1.生成堆转储文件 (Heap Dump)
     // 1.1 # 将进程 ID 为 12345 的 Java 程序的堆内存导出到 heap.hprof 文件
        jmap -dump:format=b,file=heap.hprof 12345
 // 2.查看堆内存直方图 (Histogram)
    // 2.1 它可以列出堆内存中所有类的实例数量、占用内存大小以及类名。
          // 2.2 # 查看进程 12345 的堆内存直方图
                  jmap -histo 12345
                # 仅显示存活对象（经过 Full GC 后的）
                  jmap -histo:live 12345

  // 3.查看堆配置信息 (Heap Configuration)
          // 3.1 jmap -heap 12345

  // 4.查看 Finalizer 队列
          // 4.1 jmap -finalizerinfo 12345
          
```
---