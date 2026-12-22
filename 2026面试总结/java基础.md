# java基础

#### 问题1:[面向对象](https://zhida.zhihu.com/search?content_id=804894&content_type=Article&match_order=1&q=%E9%9D%A2%E5%90%91%E5%AF%B9%E8%B1%A1&zhida_source=entity)的特征有哪些方面？

```java
// 封装
  // 将对象的属性（数据）和方法（行为）结合在一起，并隐藏对象的内部实现细节，只对外提供公开的访问接口。
// 继承
  // 子类可以继承父类的属性和方法，从而实现代码复用。子类还可以扩展新的功能或重写父类的方法。

// 多态
    // 同一个行为（方法），在不同的对象上表现出不同的形态。即“父类引用指向子类对象”。
```
---

#### 问题2:[访问修饰符](https://zhida.zhihu.com/search?content_id=804894&content_type=Article&match_order=1&q=%E8%AE%BF%E9%97%AE%E4%BF%AE%E9%A5%B0%E7%AC%A6&zhida_source=entity)public,private,protected,以及不写（默认）时的区别？

```java
// 不同的修饰符主要定义了对方法的【访问权限】


```

| 修饰符 | 同类 (Class) | 同包 (Package) | 子类 (Subclass) | 不同包且非子类 (Other) | 记忆口诀 |
| --- | --- | --- | --- | --- | --- |
| `public` | ✅ | ✅ | ✅ | ✅ | 全世界都能访问 |
| `protected` | ✅ | ✅ | ✅ | ❌ | 包内 + 子类（哪怕跨包） |
| `default` (不写) | ✅ | ✅ | ❌ | ❌ | 仅限同包（包私有） |
| `private` | ✅ | ❌ | ❌ | ❌ | 仅限本类（最严格） |

---

#### 问题3:String是基本的数据类型嘛

```java
 // 不是
```
> 基本数据类型

| 类型 | 关键字 | 位数 | 说明 |
| --- | --- | --- | --- |
| 整数型 | `byte` | 8-bit | 字节 |
|  | `short` | 16-bit | 短整型 |
|  | `int` | 32-bit | 整型（最常用） |
|  | `long` | 64-bit | 长整型 |
| 浮点型 | `float` | 32-bit | 单精度浮点数 |
|  | `double` | 64-bit | 双精度浮点数（最常用） |
| 字符型 | `char` | 16-bit | 单个字符 (Unicode) |
| 布尔型 | `boolean` | 1-bit (逻辑上) | true / false |

---

#### 问题4:float f=3.4;是否正确？

```java
// float f=3.4;是否正确？
// 在 Java 中，带有小数点的数字字面量（如 3.4）默认被视为 double 类型（双精度浮点数，64位）

// 这段代码在 Java 中会报编译错误（Type mismatch: cannot convert from double to float）。


```
---

#### 问题5:在Java中，如何跳出当前的多重嵌套循环？

```java
// 使用布尔标志位（通用做法）
  // 1.定义一个 boolean 变量（如 shouldBreak），初始为 false。
  // 2.在内层循环满足条件时，将该变量设为 true，并 break 当前内层循环。
  // 3.在外层循环的末尾检查该变量，如果为 true，则再次 break
```
---

#### 问题6:容易混淆的概念：重载 (Overload) vs 重写 (Override)

| 特性 | 重写 (Override) | 重载 (Overload) |
| --- | --- | --- |
| 发生位置 | 父子类之间 | 同一个类中 |
| 方法名 | 必须相同 | 必须相同 |
| 参数列表 | 必须相同 | 必须不同 (个数、类型或顺序) |
| 构造器支持吗？ | ❌ 不支持 | ✅ 支持 |

---

#### 问题7:String和StringBuilder、StringBuffer的区别？

```java
// 字符串拼接/修改（99% 的情况）：用 StringBuilder。
// 多线程共享修改（极少数情况）：用 StringBuffer（或者更好的并发方案）。
```

| 特性 | String | StringBuilder | StringBuffer |
| --- | --- | --- | --- |
| 可变性 | 不可变 (Immutable) | 可变 (Mutable) | 可变 (Mutable) |
| 线程安全 | 安全 (天然不可变) | 不安全 (非同步) | 安全 (方法带 `synchronized`) |
| 性能 | 少量拼接快，大量拼接极慢 | 最快 (无锁开销) | 较慢 (有锁开销，比 StringBuilder 慢约 10-15%) |
| 底层存储 | `byte[]` (JDK9+) 或 `char[]` | `byte[]` / `char[]` (容量可扩容) | `byte[]` / `char[]` (容量可扩容) |
| 适用场景 | 字符串常量、不频繁修改 | 单线程下的大量字符串拼接 | 多线程环境下共享的字符串拼接 |
| 支持 Java 版本 | JDK 1.0 | JDK 1.5 (新增) | JDK 1.0 |

---

#### 问题8:什么是线程安全 什么非线程安全

```java
// 线程安全 与 非线程安全
  // 当多个线程同时访问同一个资源（变量、对象、方法）时，程序是否还能保证数据的正确性和一致性。
```
---

#### 问题9:Java 虚拟机（JVM）加载

```java
// 加载 (Loading) → 验证 (Verification) → 准备 (Preparation) → 解析 (Resolution) → 初始化 (Initialization)

```
---
> **加载 (Loading)**

```java
// 1.查找字节码：通过类的全限定名（如 com.example.User），在文件系统、网络或 JAR 包中查找对应的 .class 文件。
// 2.读取字节流：将文件的二进制字节流读入内存。
// 3.生成对象：在堆内存中创建一个 java.lang.Class 对象，作为该类的访问入口（方法区中存储类的结构信息，堆中存储 Class 对象）。
```
---
> **验证 (Verification)**

```java
// 为了确保字节码文件是安全的、符合 JVM 规范的，防止恶意代码破坏虚拟机，必须进行严格的验证。
```
---
> **准备 (Preparation)**

```java
// 为类的静态变量（static variables）分配内存并设置默认初始值。
```
---
>  **解析 (Resolution)**

```java
// 将常量池内的符号引用 (Symbolic References) 替换为直接引用 (Direct References)。
```
---
> **初始化 (Initialization)**

```java
// 这是类加载的最后一步，也是执行 Java 代码的开始。
```
---

#### 问题10:异常细分

```java
java.lang.Object
  └── java.lang.Throwable
       ├── java.lang.Error (系统级错误，别管它)
       │    ├── VirtualMachineError
       │    ├── OutOfMemoryError
       │    └── StackOverflowError
       │
       └── java.lang.Exception (程序级异常，要处理)
            ├── java.lang.RuntimeException (非受检，编译器不管)
            │    ├── NullPointerException
            │    ├── IndexOutOfBoundsException
            │    └── IllegalArgumentException
            │
            └── (其他 Exception) (受检，编译器强制管)
                 ├── IOException
                 ├── SQLException
                 └── ClassNotFoundException
```
---

#### 问题11:try{}里有一个return语句，那么紧跟在这个try后的finally{}里的代码会不会被执行，什么时候被执行，在return前还是后

```java
public static int testBasic() {
    int a = 10;
    try {
        System.out.println("Try: 准备返回 " + a);
        return a; // 1. 暂存 a 的值 (10)
    } finally {
        a = 99;   // 2. 修改 a 的变量值为 99
        System.out.println("Finally: 将 a 修改为 " + a);
    }
    // 3. 返回暂存的值 (10)，而不是当前的 a (99)
}

// 输出结果：
// Try: 准备返回 10
// Finally: 将 a 修改为 99
// 方法返回值：10
```
---

#### 问题12:常见的运行时异常

```java
// 1.NullPointerException
// 2.ClassCastException 类型转换异常
// 3.IllegalArgumentException 方法接收到了非法或不合适的参数。
// 4.ArrayIndexOutOfBoundsException 数组下标越界
// 5.IndexOutOfBoundsException List下标越界 等等
```
---

#### 问题13:List、Set、Map是否继承自Collection接口？

```java
Iterable
  └── Collection
        ├── List (ArrayList, LinkedList, Vector...)
        └── Set (HashSet, TreeSet, LinkedHashSet...)
```
---

| 接口/类 | 是否继承自 `Collection` 接口？ | 说明 |
| --- | --- | --- |
| `List` | ✅ 是 | `List` 是 `Collection` 的子接口。 |
| `Set` | ✅ 是 | `Set` 是 `Collection` 的子接口。 |
| `Map` | ❌ 否 | `Map` 不是 `Collection` 的子接口，它是独立的顶级接口。 |

---
```java
Iterable
  └── Collection ... (List, Set)

Map (独立接口)
  ├── HashMap
  ├── TreeMap
  └── LinkedHashMap
```
---

#### 问题14:Collection和Collections的区别？

| 特性 | `java.util.Collection` | `java.util.Collections` |
| --- | --- | --- |
| 类型 | 接口 (Interface) | 类 (Class) |
| 继承关系 | 是 `List`, `Set`, `Queue` 的父接口 | 继承自 `Object`，不实现任何集合接口 |
| 实例化 | 不能直接实例化 (`new Collection()` 报错) | 不能实例化 (`new Collections()` 报错)，构造函数是 `private` 的 |
| 主要作用 | 定义集合的基本行为规范 (如 add, remove, size) | 提供操作集合的静态算法 (如 sort, reverse, synchronizedList) |
| 包含内容 | 抽象方法 (add, remove, iterator, contains...) | 静态方法 (sort, max, min, binarySearch...) |
| 记忆口诀 | 单数 s -> 标准 (Standard Interface) | 复数 s -> 工具集 (Collection of Tools) |

---

#### 问题15:阐述ArrayList、Vector、LinkedList的存储性能和特性

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/7ba60653-786c-4e9f-8dc8-8c600ac31d0f.png)

> **读多写少 用**`**CopyOnWriteArrayList**` **线程安全 ReentrantLock来保证线程安全**

```java
// CopyOnWriteArrayList
  // 原理：写时复制 (Copy-On-Write)。每次修改（add/set/remove）时，都会复制一个新的数组，修改新数组，最后将引用指向新数组。读操作无锁，直接读取旧数组。

// 特点:
 // 读多写少场景性能极高（读完全无锁）。
// 写操作开销大（复制数组 + GC 压力）。
// 保证最终一致性，不保证实时性（可能读到旧数据）。
// 迭代器是弱一致性的，不会抛出 ConcurrentModificationException。

// 适用场景：监听器列表、配置项列表等极少修改的场景。
```
---

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/86c7738b-d0dc-4e8f-91bf-53805c52fa5e.png)

---
>  迭代器遍历时，哪些会抛 `**ConcurrentModificationException**`？

```java
// 会抛异常：ArrayList, HashMap, HashSet 等非线程安全集合，以及 Collections.synchronizedXXX 包装的集合（如果在遍历期间其他线程修改了集合，且没有手动同步）。

// 不会抛异常：CopyOnWriteArrayList, ConcurrentHashMap, ConcurrentLinkedQueue 等 JUC 包下的并发集合。它们的迭代器是弱一致性的，允许在遍历过程中集合被修改，但可能遍历不到最新的数据。
```
---
> **HashMap的扩容机制**

```java
数据结构：Node<K,V>[] table 数组。每个节点是链表，当链表长度超过阈值（8）且数组长度超过 64 时，链表转为红黑树，以提高查询效率（从 O(n) 提升到 O(log n)）。
Hash 算法：(h = key.hashCode()) ^ (h >>> 16)。高位参与运算，减少哈希冲突。
索引计算：(n - 1) & hash。要求数组长度必须是 2 的幂次方，这样等价于取模运算但效率更高。
扩容机制：
默认初始容量 16，加载因子 0.75。
当 size > capacity * loadFactor 时扩容为原来的 2 倍。
JDK 1.8 优化：扩容时不需要重新计算 hash，根据高位 bit 是 0 还是 1，将元素分到“原索引”或“原索引 + 旧容量”位置。
为什么线程不安全？
JDK 1.7：扩容时链表头插法可能导致死循环（环形链表）。
JDK 1.8：改为尾插法，解决了死循环，但依然存在数据覆盖问题（多线程 put 同一位置）。
```
---
> **如果通过不同的场景 选择不同的集合类**

```java
// List：查多用 ArrayList，改多用 LinkedList，线程安全用 CopyOnWrite。
// Set：去重用 HashSet，有序用 TreeSet，保序用 LinkedHashSet。
// Map：通用 HashMap，并发 ConcurrentHashMap，排序 TreeMap，保序 LinkedHashMap。
// Queue：阻塞队列搞并发，优先队列排任务。
// 避坑：别用 Vector 和 Hashtable，遍历小心 ConcurrentModificationException。
```
---
> **ArrayList 和 LinkedList 的区别？**

```java
// 结构：数组 vs 双向链表。
// 性能：ArrayList 查快改慢；LinkedList 查慢改快（前提是已知节点位置）。
// 内存：ArrayList 紧凑；LinkedList 每个节点多两个指针。
// 功能：LinkedList 可作栈/队列。
```
---
> **ArrayList 的扩容机制？**

```java
// 初始 10，扩容 1.5 倍。涉及数组拷贝 (System.arraycopy)，成本较高。建议在已知数据量大时，使用 new ArrayList<>(initialCapacity) 预设容量，避免多次扩容。
```
---
> **在 for 循环中遍历删除元素，哪个会报错？**

```java
使用 for (int i=0; i<list.size(); i++) 配合 list.remove(i)：
ArrayList：不会报错，但会漏删元素（因为删除后后续元素前移，索引 i 却自增了）。
LinkedList：不会报错，但性能极差（每次 remove(i) 都要重新遍历链表找节点，总复杂度 O(n²)）。
正确做法：使用 Iterator 的 remove() 方法，或 Java 8 的 removeIf()，这两个类都能正确处理且不会抛 ConcurrentModificationException（在单线程迭代器模式下）。
```
---

#### 问题16:线程池的4种拒绝

> **什么情况下 会触发线程池的拒绝策略**

```java
// 在 Java 的 java.util.concurrent.ThreadPoolExecutor 中，当线程池处于饱和状态（即：核心线程数已满 + 阻塞队列已满 + 最大线程数已满）时，新提交的任务会被拒绝。此时会触发 RejectedExecutionHandler 接口定义的拒绝策略。
```
---
> **核心:是否抛异常 是否丢任务**

| 策略名称 | 是否抛异常 | 是否丢任务 | 谁执行任务 | 核心作用 | 推荐场景 |
| --- | --- | --- | --- | --- | --- |
| AbortPolicy (默认) | ✅ 是 | ❌ 否 | \- | 快速失败，通知上层 | 关键业务，必须人工介入或重试 |
| CallerRunsPolicy | ❌ 否 | ❌ 否 | 提交者线程 | 削峰填谷，背压 | 允许延迟，不能丢数据，需流控 |
| DiscardPolicy | ❌ 否 | ✅ 是 | \- | 静默丢弃 | 非核心业务，日志，监控 |
| DiscardOldestPolicy | ❌ 否\* | ✅ 是(旧任务) | 线程池 | 保新弃旧 | 实时性强的数据，新数据价值更高 |

> `**AbortPolicy**` (默认策略)

```java
// 1.行为：直接抛出 RejectedExecutionException 异常，阻止系统正常运行。
// 2.特点：这是 ThreadPoolExecutor 的默认策略。
// 3.适用场景：适用于不允许任务丢失，且希望上层调用者能感知到错误并进行特殊处理（如重试、降级或记录报警）的场景。

// 代码示例:
  new ThreadPoolExecutor(..., new ThreadPoolExecutor.AbortPolicy());
```
---
> `**CallerRunsPolicy**` (调用者运行策略)

```java
// 1.行为：不抛出异常，也不丢弃任务。而是将任务回退给调用者线程（即提交任务的线程）去执行。
// 特点：
  // 如果调用者线程本身就在忙，它会降低提交新任务的速度，从而起到背压（Backpressure）的作用，减缓系统流量。
  // 不会丢失任务，但会增加调用者的响应时间。

// 适用场景：适用于允许任务延迟执行，但绝对不能丢失任务，且希望利用反馈机制降低提交速率的场景。

// 代码示例:
  // new ThreadPoolExecutor(..., new ThreadPoolExecutor.CallerRunsPolicy());

```
---
> `**DiscardPolicy**` (丢弃策略)

```java
// 行为：直接丢弃当前新提交的任务，不抛出任何异常，也不做任何通知。
// 特点：静默失败
// 适用场景：适用于任务不重要，丢了也无所谓的场景（例如：非核心的日志采集、实时性要求不高的监控数据上报）。
// new ThreadPoolExecutor(..., new ThreadPoolExecutor.DiscardPolicy());
```
---
> `**DiscardOldestPolicy**` (丢弃最旧策略)

```java
// 行为：丢弃队列中等待时间最长（最旧）的那个任务，然后尝试重新提交当前新任务。如果再次失败（极端情况），则抛出异常。
// 特点：为了保证新任务能被执行，牺牲掉旧的排队任务。
// 适用场景：适用于新任务比旧任务更有价值，且允许丢失部分旧数据的场景（例如：实时行情推送，最新的股价比5秒前的股价更重要）
// 代码示例：
// new ThreadPoolExecutor(..., new ThreadPoolExecutor.DiscardOldestPolicy());
```
---

#### 问题17:Integer值的比较

> **\== 比较的**

```java
// 如果是两个 new Integer() 对象：比较的是内存地址（永远为 false，除非是同一个对象引用）。
// 如果是两个自动装箱的 Integer（如 Integer a = 127）：
  // 值在 [-128, 127] 范围内：比较的是缓存池中的同一对象地址（结果为 true）。
  // 值 超出 该范围：会 new 出新对象，比较的是不同地址（结果为 false）。

// 如果是 Integer 和 int 比较：发生自动拆箱，比较的是数值（结果为 true）。
```
> **Integer的缓存机制**

```java
 /**
     * Cache to support the object identity semantics of autoboxing for values between
     * -128 and 127 (inclusive) as required by JLS.
     *
     * The cache is initialized on first usage.  The size of the cache
     * may be controlled by the {@code -XX:AutoBoxCacheMax=<size>} option.
     * During VM initialization, java.lang.Integer.IntegerCache.high property
     * may be set and saved in the private system properties in the
     * sun.misc.VM class.
     */

    private static class IntegerCache {
        static final int low = -128;
        static final int high;
        static final Integer cache[];

        static {
            // high value may be configured by property
            int h = 127;
            String integerCacheHighPropValue =
                sun.misc.VM.getSavedProperty("java.lang.Integer.IntegerCache.high");
            if (integerCacheHighPropValue != null) {
                try {
                    int i = parseInt(integerCacheHighPropValue);
                    i = Math.max(i, 127);
                    // Maximum array size is Integer.MAX_VALUE
                    h = Math.min(i, Integer.MAX_VALUE - (-low) -1);
                } catch( NumberFormatException nfe) {
                    // If the property cannot be parsed into an int, ignore it.
                }
            }
            high = h;

            cache = new Integer[(high - low) + 1];
            int j = low;
            for(int k = 0; k < cache.length; k++)
                cache[k] = new Integer(j++);

            // range [-128, 127] must be interned (JLS7 5.1.7)
            assert IntegerCache.high >= 127;
        }

        private IntegerCache() {}
    }
```
---
> **equals 比较 内容**

```java
// 比较的是数值内容，与是否缓存无关。只要数值相等，结果就是 true。
```
---

#### 问题18:Thread面试点

> **什么是ThreadLocal**

```java
// ThreadLocal 提供了线程【局部变量机制】。它为每个使用该变量的线程提供独立的变量副本，使得每一个线程都可以独立地改变自己的副【副本】，而不会影响其它线程所对应的副本。

// 目的：实现线程隔离，避免同步锁（synchronized/Lock）带来的性能开销。
```
---
> **如何存取- 数据是存储到线程中(Thread)中 而非ThreadLocal中**

```java
// 1.每个 Thread 对象内部维护了一个 ThreadLocalMap（成员变量 threadLocals）。
// 2.ThreadLocalMap 是一个定制的哈希表（类似 HashMap，但更简单，没有链表/红黑树，只有开放寻址法解决冲突）。
// 3.Key：当前的 ThreadLocal 对象本身（弱引用）。
// 4.Value：用户设置的变量值（强引用）。


// 存取流程
  // 1.set(T value)：获取当前线程 -> 拿到该线程的 ThreadLocalMap -> 以当前 ThreadLocal 为 Key 存入 Value。
  // 2.get()：获取当前线程 -> 拿到 ThreadLocalMap -> 以当前 ThreadLocal 为 Key 查找 Value。
```
---

#### 结论:数据是存在线程里的，而不是存在 ThreadLocal 实例里的。所以不同线程调用同一个 ThreadLocal 实例，拿到的数据互不干扰。

---
> 为什么 Key 要设计成弱引用（WeakReference）？（内存泄漏考点）-存在内存泄露的风险

```java
原因：为了防止 内存泄漏。
场景分析：
如果 Key 是强引用：只要 ThreadLocal 对象被外部置为 null（比如业务代码执行完），但线程（Thread）还在运行（如线程池中的核心线程），那么 Thread -> ThreadLocalMap -> Key (ThreadLocal) 这条链路依然可达，导致 ThreadLocal 对象无法被 GC 回收。
如果 Key 是弱引用：当外部没有强引用指向 ThreadLocal 时，GC 发生时，Key 会被回收（变为 null）。
遗留问题：即使 Key 被回收了，Value 依然是强引用，且 Thread -> ThreadLocalMap -> Entry -> Value 链路依然可达。如果线程长期存活（如线程池），Value 依然无法回收，导致内存泄漏。
解决方案：JDK 在 get()、set()、remove() 方法中增加了探测式清理逻辑：当发现 Key 为 null 的 Entry 时，会尝试清理其 Value。
最佳实践：使用完 ThreadLocal 后，必须手动调用 remove() 方法！ 尤其是在线程池场景下。
```
---
> **使用场景-场景1-****用户上下文信息传递（最常见）**

```java
场景：Web 请求中，需要在 Service 层、Dao 层、工具类中获取当前登录用户的 ID、租户 ID、权限信息，但不想在每个方法参数中透传。
做法：
在拦截器（Interceptor/Filter）中解析 Token，将用户信息 set 到 ThreadLocal。
业务层任意位置 get 获取。
关键：在拦截器的 finally 块或请求结束后的过滤器中调用 remove() 清理，防止线程池复用导致的数据串号（A 用户的请求拿到了 B 用户的信息）。 
```
---
> **数据库连接管理 / 事务控制**

```java
场景：保证同一个线程内的多个 Dao 操作使用同一个数据库连接（Connection），从而保证事务的一致性。
做法：Spring 的 DataSourceTransactionManager 和 MyBatis 的 SqlSession 管理底层大量使用了 ThreadLocal 来绑定当前线程的 Connection。
```
---
> **线程安全的 SimpleDateFormat**

```java
// 场景：SimpleDateFormat 是线程不安全的，多线程共用会报错。
private static final ThreadLocal<SimpleDateFormat> sdf = 
    ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
// 使用时 sdf.get().format(date);
```
---

#### 问题19:synchronized 与 ReentrantLock的区别

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/30e92d5a-fb75-4ce9-8233-e2043c4f05fa.png)

---
> **ReentrantLock用法非常的灵活**

```java
Lock lock = new ReentrantLock();
lock.lock();
try {
    // 业务逻辑
} finally {
    lock.unlock(); // 必须放在 finally 中
}
```
---
> **ReentrantLock 为什么叫“可重入”？**

```java
// 同一个线程可以多次获取同一把锁而不会死锁。内部维护了一个计数器 state 和持有锁的线程 ID。每次获取锁 state++，释放锁 state--，当 state 归零时才真正释放锁。synchronized 也是可重入的。
```
---
> **如果在 synchronized 代码块中 return 了，锁会释放吗？**

```java
// 答：会。JVM 会自动处理异常和 return 情况，确保执行 monitorexit 释放锁。这也是为什么它比 Lock 更安全的原因（Lock 如果忘记在 finally unlock 就会死锁）。
```
---

#### 问题20:什么时候选 ReentrantLock？

| 你的需求 | 推荐选择 | 理由 |
| --- | --- | --- |
| 简单同步，无特殊要求 | `synchronized` | 代码简洁，JVM 自动优化，不易出错（自动释放）。 |
| 必须公平，防止饥饿 | `ReentrantLock` | 唯一支持公平锁的方案。 |
| 需要超时/中断/试锁 | `ReentrantLock` | 提供 `tryLock`, `lockInterruptibly` 等灵活控制。 |
| 多条件精准唤醒 | `ReentrantLock` | 支持多个 `Condition`，解决生产者-消费者复杂模型。 |
| 需要监控锁状态 | `ReentrantLock` | 提供丰富的 API 查询队列、持有者等信息。 |
| 高性能高竞争 | `ReentrantLock` | 在极端高竞争下，AQS 的表现通常略优于 synchronized（但差距不大）。 |

---
> **需要【公平锁】的场景**

```java
 // 还有队列 需要等待 先进先出
// 场景描述:
  // 在高并发且竞争激烈的场景下，如果使用非公平锁（默认），某些线程可能会因为一直抢不到锁而出现“饥饿”（Starvation）现象，导致长时间无法执行。如果业务要求必须严格按照“先来后到”的顺序处理请求（如排队系统、订单处理），则需要公平锁。
// synchronized 的局限：只支持非公平锁，无法配置。
// ReentrantLock 的优势：构造函数支持 new ReentrantLock(true) 开启公平模式。

// true 表示公平锁，严格按 FIFO 顺序获取
private static final Lock fairLock = new ReentrantLock(true);

public void processOrder() {
    fairLock.lock();
    try {
        // 处理订单，保证绝对公平
    } finally {
        fairLock.unlock();
    }
}
```
> **需要 【响应】中断**

```java
// synchronized 的局限：一旦进入阻塞等待，无法响应中断，也无法设置超时，只能傻等。
// ReentrantLock 的优势：
  // lockInterruptibly()：等待过程中可被中断。
  // tryLock(long time, TimeUnit unit)：等待指定时间，拿不到锁就返回 false，执行降级逻辑或报错。

// 典型应用
  // 防止死锁：两个线程互相等待对方锁时，设置超时时间可以自动打破僵局。
  // 任务取消：Web 请求超时关闭时，能够立即中断正在等待锁的后端线程，释放资源。
```
---

#### 问题21:使用什么集合 不会报ConcurrentModificationException

> **方案1-****要避免** `**ConcurrentModificationException**` **(CME)，你需要选择 Fail-Safe（故障安全） 机制的集合，或者使用支持并发修改的 JUC (java.util.concurrent) 包下的集合。**

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/79635cdf-f126-44a5-b476-8d1055d2f3c5.png)

---
> **方案2-依赖于迭代器的技巧-****使用 Iterator 的 remove() 方法-单线程环境**

```java
// 如果你是在单线程环境下遍历并删除元素，不想换集合类型，可以使用迭代器自带的 remove() 方法。
List<String> list = new ArrayList<>();
list.add("A"); list.add("B"); list.add("C");

Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if ("B".equals(s)) {
        it.remove(); // ✅ 安全，不会报 CME
    }
}

```
---

#### 问题22:分布式事务

> **什么是分布式事务 为什么会有分布式事务**

```java
// 在分布式系统环境下，一个业务操作跨越了多个微服务或数据库节点，需要保证这些操作要么全部成功，要么全部失败。


// 背景:单体应用拆分为微服务后，本地事务（@Transactional）失效，因为数据库连接无法跨 JVM/跨库共享。

```
---
> **什么是CAP理论**

```java
// 什么是CAP
  // 1.C (Consistency)：强一致性（所有节点同一时刻看到的数据一样）。
  // 2.A (Availability)：高可用性（每次请求都能得到响应，不保证是最新数据）。
  // 3.P (Partition tolerance)：分区容错性（网络分区时系统仍能运行）。

// 结论：三者不可兼得，通常只能在 CP 和 AP 之间权衡。分布式系统必须保证 P，所以是在 C 和 A 之间做取舍。
```
---
> **方案1-2阶段提交(2PC)**

```java
// 目的:保证强一致
// 流程：
  // 准备阶段 (Prepare)：协调者询问所有参与者“能否提交？”。参与者执行 SQL 但不提交，锁定资源，返回 Yes/No。
  // 提交阶段 (Commit/Rollback)：
    // 若全为 Yes -> 发送 Commit 指令 -> 参与者正式提交 -> 释放锁。
    // 若有 No 或超时 -> 发送 Rollback 指令 -> 参与者回滚 -> 释放锁。

// 缺点
  // 1.性能差：同步阻塞，持有资源时间长。
  // 2.单点故障：协调者挂了，参与者一直锁着资源（需引入超时机制）。
  // 3.数据不一致风险：若 Commit 阶段部分节点成功，部分失败（网络问题），会导致数据不一致。
```
---
> **方案2-****本地消息表 / 事务消息（RocketMQ）的原理？（最终一致性首选）** 

```java
1.发送半消息 (Half Message)：
	生产者先向 RocketMQ 发送一条“半消息”。
	特点：这条消息会被 Broker 持久化，但不会投递给消费者（对下游不可见）。
2.执行本地事务：
	收到半消息发送成功的响应后，生产者执行本地业务逻辑（如创建订单）。
3.提交确认 (Commit/Rollback)：
	成功：向 Broker 发送 Commit 指令。Broker 将半消息标记为“正式消息”，投递给消费者。
	失败：向 Broker 发送 Rollback 指令。Broker 直接删除该半消息。
4.事务回查 (Transaction Check) —— 这是解决生产者宕机的关键：
场景：如果生产者在执行完本地事务后，还没来得及发送 Commit/Rollback 就宕机了（或者网络断了），Broker 会一直持有这条半消息。
机制：Broker 有一个定时任务，扫描超过一定时间（如 60 秒）未确认的半消息，主动向生产者发起回查请求。
响应：生产者接收到回查请求后，根据事务 ID 去本地数据库查询该事务的状态：
	若已提交 -> 返回 Commit。
	若未提交/不存在 -> 返回 Rollback。
消费端：
	只有收到 Commit 的消息才会被投递。
	消费端依然需要实现幂等性。
优点：
	无轮询：不需要像本地消息表那样扫表，由 MQ 主动回查，实时性更好，系统负载更低。
	解耦更彻底：业务代码只需实现监听接口，不需要维护消息表（消息存在 MQ 里）。
	高可靠：同样保证了本地事务和消息投递的最终一致性。
缺点：
	依赖特定 MQ：目前主要只有 RocketMQ 完美支持此特性（Kafka/RabbitMQ 原生不支持，需自行实现类似逻辑）。
	架构复杂度：需要部署和维护 RocketMQ 集群。
```

![tongyi-mermaid-2026-03-09-190846.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/c8656a68-6357-4483-9b53-01336a086d0c.png)

---

#### 问题23:mysql获取当前时间的几种方法

> **方式1-NOW()**

```java
// 功能：返回当前的日期和时间。
// 返回类型：DATETIME (格式：YYYY-MM-DD HH:MM:SS)。
// 特点：
  // 如果在事务或存储函数中使用，它在整个执行过程中保持不变（即语句开始时的时间），不会随执行过程变化。
  // 支持微秒（如果列定义允许），如 2023-10-27 10:00:00.123456。
SELECT NOW(); 
-- 结果: 2026-03-09 20:26:05

```
---
> 方式2-`**SYSDATE()**`

```java
// 功能：返回函数执行时的实际时间。
// 返回类型：DATETIME。
// 特点:
 // 动态变化：与 NOW() 不同，SYSDATE() 返回的是函数被执行那一刻的时间。如果在长查询或存储过程中多次调用，每次返回的值可能不同。

SELECT SYSDATE(), SLEEP(2), SYSDATE(); 
-- 结果: 第一个时间和第二个时间相差约 2 秒
```
---
> 方式3-`**CURRENT_TIMESTAMP**`

```java
// 功能：NOW() 的同义词。
// 返回类型：DATETIME。
// 特点：符合 SQL 标准写法。常用于建表时设置默认值。

CREATE TABLE users (
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```
---

#### 问题24:线程 进程 管程的区别

| **维度** | **进程 (Process)** | **线程 (Thread)** |
| --- | --- | --- |
| 根本区别 | 资源分配的最小单位 | CPU 调度的最小单位 |
| 内存空间 | 独立。拥有独立的地址空间（堆、栈、数据段），进程间互不干扰。 | 共享。共享所属进程的堆和方法区（静态变量），但拥有独立的栈内存（局部变量）和程序计数器。 |
| 通信方式 (IPC) | 复杂且慢。需要借助 IPC 机制（管道、消息队列、共享内存、信号量、Socket 等）。 | 简单且快。直接读写同一进程内的共享变量（但需注意同步/锁）。 |
| 创建/销毁开销 | 大。需要分配独立内存、加载资源，上下文切换成本高。 | 小。只需分配少量栈空间，上下文切换成本低。 |
| 健壮性 | 高。一个进程崩溃（如段错误），不会影响其他进程（操作系统会隔离）。 | 低。一个线程崩溃（如未捕获异常），可能导致整个进程挂掉，该进程下所有线程终止。 |
| 并发性 | 多进程并发，稳定性好，但资源消耗大。 | 多线程并发，效率高，但编程复杂（需处理死锁、竞态条件）。 |

---
> **什么是管程(****Monitor****)**

```java
// 什么是管程
  // 是一种同步机制 将共享数据和操作这些数据的方法封装在一起，并保证同一时刻只有一个线程能执行管程中的方法。

// 一个标准的管程包含三个部分：
  // 1.共享变量：被保护的数据。
  // 2.操作过程：对数据进行操作的一组方法（函数）。
  // 3.初始化代码：初始化共享变量
  // 4.隐含的锁（Mutex）：保证互斥访问。
  // 5.条件变量（Condition Variables）：用于线程间的等待和通知（wait() / notify()）。

// 管程在java中的体现
  // 在 Java 中，synchronized 关键字和 ReentrantLock + Condition 都是管程思想的实现。
  // 1.当你给一个方法加 synchronized，这个方法就变成了一个管程入口。
  // 2.JVM 保证了同一时刻只有一个线程能进入该方法。
  // 3.Object.wait() 和 Object.notify() 对应管程中的条件变量等待和唤醒。
```
---

#### 管程通过‘互斥锁’保证同一时刻只有一个线程能访问临界区代码，并通过‘条件变量’实现线程间的等待与协作。”

---

#### 问题25:为什么线程共享堆但不共享栈？

```java
// 堆用于存储对象实例，共享堆可以让线程间方便地交换数据；栈用于存储方法调用的局部变量和执行现场，如果共享栈，方法调用逻辑会混乱，无法区分是谁调用的方法，因此必须隔离。
```
---

#### 问题26:上下文切换是什么？进程和线程哪个切换代价大？

```java
//  上下文切换是指 CPU 从一个任务切换到另一个任务时，需要保存当前任务的状态（寄存器、程序计数器等）并加载新任务的状态。进程切换代价大，因为涉及虚拟内存映射（页表）的切换、TLB 刷新等；线程切换代价小，因为它们共享同一地址空间，只需切换栈和寄存器。
```
---

#### 问题27:守护线程（Daemon Thread）是什么？

```java
// 后台运行的线程，服务于用户线程。当进程中所有用户线程结束时，守护线程会自动销毁（如 Java 的 GC 线程）。
```
---

#### 问题28:Spring事务失效的场景

> **结论**

```java
先说核心原理（AOP 动态代理），然后列举最常见的 3 个场景（自调用、异常吞掉、非 public/异常类型），最后补充数据库引擎和多线程等边缘场景，这样显得既懂原理又有实战经验。
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/d643e2f2-f801-471f-a29d-9b8b8aae794f.png)

---
> **Spring事务的原理**

```java
// Spring 事务是基于 AOP（面向切面编程）实现的，而 AOP 依赖于动态代理。如果方法调用绕过了代理对象，或者不符合代理的规则，事务就会失效。
```
---
> **绕过动态代理 直接调用对象的方法**

```java
@Service
public class OrderService {
    
    public void createOrder() { // 无事务
        // ... 业务逻辑
        this.saveOrder(); // ❌ 失效！直接调用 target 对象，未经过代理
    }

    @Transactional
    public void saveOrder() { 
        // 数据库操作
    }
}

// 解决方案
1.注入自身：在类中注入自己（@Autowired private OrderService self;），然后调用 self.saveOrder()。
2.提取到另一个 Service：将 saveOrder 移到另一个 Service 类中。
3.使用 AopContext：((OrderService) AopContext.currentProxy()).saveOrder()（需开启 exposeProxy=true）。
```
---
> **方法修饰符不是** `**public**`

```java
// Spring 官方文档明确规定，@Transactional 只能应用于 public 方法。如果是非 public 方法，Spring 容器启动时甚至不会报错，但运行时会直接忽略该注解，静默失效。

@Transactional // ❌ 失效
protected void saveData() { ... }

```
---
> **异常被吞掉了 没有往外抛**

```java
// Spring 事务管理器只有在方法抛出 运行时异常（RuntimeException） 或 Error 时才会触发回滚。如果你在方法内 catch 了异常并“消化”了（没有 throw 出去），事务管理器会认为方法成功执行完毕，从而提交事务。

@Transactional
public void updateUser() {
    try {
        // 数据库操作
        int i = 1 / 0; 
    } catch (Exception e) {
        e.printStackTrace(); // ❌ 异常被吞掉，事务提交！
        // 没有 throw e;
    }
}


1.在 catch 块中手动抛出异常：throw new RuntimeException(e);。
2.或者使用 TransactionAspectSupport.currentTransactionStatus().setRollbackOnly(); 手动标记回滚。
```
---
> **抛出的异常类型不对**

```java
// Spring 默认只针对 RuntimeException 和 Error 进行回滚。对于受检异常，默认行为是提交事务。
@Transactional // ❌ 默认不 rollback IOException
public void readFile() throws IOException {
    // ...
    throw new IOException("文件错误"); 
}

// 解决方案
  // 1.显式指定回滚异常类型：@Transactional(rollbackFor = Exception.class) 或 @Transactional(rollbackFor = IOException.class)。
  // 2.最佳实践：永远加上 rollbackFor = Exception.class。
```
> **数据库引擎不支持**

```java
 // 存储引擎 用到的是 MyISAM 引擎 不支持事务
```
---
> **外层方法捕获了内层方法的异常 回滚不及预期**

```java
// 场景：外层方法捕获了内层方法的异常，且内层方法使用了 REQUIRES_NEW 或其他传播行为，导致回滚逻辑不符合预期。

// 原因
 // 如果内层方法是 REQUIRED（默认），外层捕获异常后不抛出，整体提交。
 // 如果内层方法是 REQUIRES_NEW，内层失败回滚，但外层捕获异常后继续执行并提交，会导致“部分成功”。

// 解决方案
 // 理解 7 种传播行为（REQUIRED, REQUIRES_NEW, NESTED 等）。
  // 确保异常能正确传递到最外层事务边界。
```
---

#### 问题29:为什么不能先删【缓存】 再更新【数据库】

```java
 // 结论:会导致长期都访问旧的数据
// 场景:假设缓存旧值 100，数据库要更新为 200。
// 1.写操作（线程 A）：先删除缓存。
  // 此时缓存空，数据库还是 100。
// 2.读操作（线程 B）：发现缓存为空，去查数据库。
  // 读到数据库的旧值 100。
  // 线程 B 将 100 回写到缓存。
// 3.写操作（线程 A）：更新数据库为 200。
  // 此时数据库是 200，缓存却是 100。s
```
---

#### 问题30:Servlet如何发展到SpingBoot的

> 原生 Servlet 时代 (J2EE 早期)-早期

```java
// 特点： 一切皆代码，极其繁琐。
// 开发模式： 开发者需要直接编写继承 HttpServlet 的类，重写 doGet/doPost 方法。
// 配置方式： 所有的 URL 映射、初始化参数、过滤器等都需要在 web.xml 文件中进行大量的 XML 配置。
// 痛点：
 // 耦合度高： 业务逻辑与 Servlet API 强耦合。
// 配置爆炸： 随着项目变大，web.xml 变得难以维护。
// 重复劳动： 每个请求都要手动处理参数解析、字符编码、异常捕获等样板代码。
// 部署重： 必须将应用打包成 WAR 包，部署到外部独立的 Web 容器（如 Tomcat, WebLogic）中。
```
---
> MVC 框架时代 (Struts -> Spring MVC)

> **繁琐配置  ------** **\>** **约定优于配置 > 微服务化**

```java
// 特点： 分层解耦，但配置依然复杂。
// 演进动力： 为了解决 Servlet 的耦合和重复代码问题，出现了 MVC 框架。
// Struts 1/2： 引入了 Action 概念，实现了请求与业务的初步分离，但配置依然依赖大量 XML，且存在线程安全等问题。
// Spring MVC： 凭借 Spring 生态的强大整合能力成为主流。它通过 DispatcherServlet 作为前端控制器，利用注解（如 @Controller, @RequestMapping）简化了映射配置。
// 痛点：
  // 配置地狱 (Configuration Hell)： 虽然有了注解，但 Spring 的核心容器（Bean 的管理、事务、AOP）仍需大量的 XML 或 Java Config 配置。
  // 依赖冲突 (JAR Hell)： 手动管理 Maven/Gradle 依赖版本极其痛苦，经常遇到类找不到或版本冲突
// 开发效率低： 搭建一个新项目需要复制粘贴大量的配置文件。
```
---
> Spring Boot 的诞生 (2014年)

```java
// 特点： 约定优于配置，内嵌容器，开箱即用。
// 背景： Pivotal 团队（Spring 的维护者）发现开发者花费在配置上的时间远多于写业务代码的时间。
// 核心变革：
// 自动配置 (Auto-configuration)： Spring Boot 会根据 classpath 下的依赖（例如发现了 spring-webmvc 和 tomcat），自动配置好 Bean 和组件。你不再需要写 web.xml 或大量的 @Configuration 类。

// 起步依赖 (Starters)： 提供了一组便捷的依赖描述符（如 spring-boot-starter-web），一键引入所有需要的库并解决版本兼容问题。

// 内嵌容器 (Embedded Container)： 彻底改变了部署模式。Tomcat、Jetty 或 Undertow 被直接打包在 JAR 文件中。应用不再是 WAR 包，而是一个可执行的 JAR 包 (java -jar app.jar)，无需外部安装 Web 服务器。

// 生产级特性： 内置了 Actuator，提供健康检查、指标监控等生产环境必备功能。

```
---
> 云原生与微服务时代 (当前)

```java
// 特点： 轻量、快速启动、容器化友好。
// 现状： Spring Boot 已经成为 Java 微服务的事实标准。
// 与 Servlet 的关系： Spring Boot 并没有抛弃 Servlet。
// 在 Spring Boot Web 应用中，底层依然运行着 Servlet 规范（通常是 Tomcat）。
// DispatcherServlet 依然存在，只是它现在由 Spring Boot 自动注册和配置，对用户透明。
// 开发者可以直接编写标准的 Servlet 组件（Filter, Listener, Servlet），Spring Boot 会自动识别并注册它们（通过 @WebServlet 等注解或 Bean 定义）。
```
---

| 特性 | 原生 Servlet / 早期 J2EE | Spring MVC (传统) | Spring Boot |
| --- | --- | --- | --- |
| 核心配置 | `web.xml` (大量 XML) | XML + 注解 | 零配置 / 极少配置 (自动配置) |
| 依赖管理 | 手动下载 JAR / 基础 Maven | 手动管理版本，易冲突 | Starters (聚合依赖，版本仲裁) |
| 部署方式 | 外部容器 (WAR 包) | 外部容器 (WAR 包) | 内嵌容器 (可执行 JAR 包) |
| 启动速度 | 慢 (需配置外部服务器) | 慢 | 快 (秒级启动) |
| 开发重心 | 基础设施搭建、配置 | 业务逻辑 + 复杂配置 | 纯粹的业务逻辑 |
| 微服务支持 | 困难 | 较困难 | 原生支持 (配合 Spring Cloud) |

---

**\>> 原生的Servlet的hello world**

```java
// 在web.xml进行映射配置
// Java 代码
public class HelloServlet extends HttpServlet {
    protected void doGet(...) { ... }
}
<!-- web.xml -->
<servlet>
    <servlet-name>hello</servlet-name>
    <servlet-class>com.example.HelloServlet</servlet-class>
</servlet>
<servlet-mapping>
    <servlet-name>hello</servlet-name>
    <url-pattern>/hello</url-pattern>
</servlet-mapping>
```
---

**\>> SpringBoot的helloWorld**

```java
// 只需一个类，一个注解，甚至不需要 web.xml
@SpringBootApplication // 开启自动配置
@RestController
public class Application {

    @GetMapping("/hello") // 直接定义映射
    public String hello() {
        return "Hello World";
    }

    public static void main(String[] args) {
        // 内嵌 Tomcat 启动
        SpringApplication.run(Application.class, args);
    }
}
```
---
> **结论**

```java
// 从 Servlet 到 Spring Boot，不是技术的替代，而是抽象层级的提升。
// Servlet 是基石，定义了 Java Web 的标准接口。
// Spring MVC 是基于 Servlet 的优秀架构模式，解决了代码组织问题。
// Spring Boot 是基于 Spring MVC 的工程化解决方案，解决了配置繁琐、依赖管理和部署运维的问题，让 Java 开发适应了敏捷开发和云原生的需求。
```
---

#### 问题31:java中lock锁住的是对象的什么 是对象的属性嘛

> 锁住的是对象的特殊标记**Monitor（监视器）**

```java
// 在 Java 中，synchronized 锁住（或者说监视）的不是对象的属性（字段），而是对象本身的一个特殊标记，这个标记在 JVM 层面被称为 Monitor（监视器）。

// Java 中的每个对象在内存中都有两部分主要数据：
  // 1.实例数据（Instance Data）： 即你定义的属性（如 int age, String name）。
  // 2.对象头（Object Header）： JVM 用于管理对象的元数据。

// 锁的信息就存储在对象头中。
  // 当你执行 synchronized(obj) 时，JVM 会尝试获取 obj 对象头中的 Monitor 锁。
  // 如果获取成功，当前线程就拥有了该对象的锁；如果失败，线程进入阻塞状态。
  // 关键点： 锁的状态（无锁、偏向锁、轻量级锁、重量级锁）和锁的持有者信息，是动态修改对象头中的特定字节位来实现的，而不是去锁定某个具体的属性值。


```
---
> **为什么不是锁住“属性”？**
```
┌─────────────────────────────────┐
│         对象头 (Object Header)   │
│  ┌───────────────────────────┐  │
│  │ Mark Word（8字节）          │  │ ← 锁信息就存在这里！
│  │  - 哈希码                    │  │
│  │  - GC 分代年龄               │  │
│  │  - 【锁状态标志 / 偏向线程ID /   │  │
│  │     指向 Monitor 的指针】     │  │
│  ├───────────────────────────┤  │
│  │ Klass Pointer（类型指针）     │  │
│  └───────────────────────────┘  │
├─────────────────────────────────┤
│         实例数据 (Instance Data)  │ ← 属性字段（balance 等）在这
├─────────────────────────────────┤
│         对齐填充 (Padding)        │
└─────────────────────────────────┘

```
```java
// 这是一个常见的误区。
// 错误理解： 认为 synchronized(obj) 会让 obj 里面的 age 或 name 变量变成不可修改。
// 事实：
  // 1.锁是一种机制，用来控制线程进入代码块的权限，而不是直接冻结数据。
  // 2.如果你锁住了对象 A，但另一个线程通过对象 B（即使 B 指向同一个实例，只要没走 synchronized 代码块）或者通过反射直接修改了属性，属性依然会被修改。
  // 3.锁的作用是互斥： 它保证同一时刻只有一个线程能执行被 synchronized(obj) 保护的代码块。只有当所有修改属性的代码都被这把锁保护起来时，属性才是线程安全的。
```
---
> **底层原理：对象头与 Mark Word**

```java
// 在 HotSpot 虚拟机中，对象头包含一个 Mark Word。
// 无锁状态： Mark Word 存储对象的哈希码、分代年龄等信息。
// 加锁状态： 当线程尝试锁住对象时，JVM 会根据竞争情况升级锁（偏向锁 -> 轻量级锁 -> 重量级锁）。
  // 轻量级锁： Mark Word 会指向栈帧中的锁记录（Lock Record）。
  // 重量级锁： Mark Word 会指向堆中的 ObjectMonitor 对象。这个 ObjectMonitor 内部维护了一个等待队列（EntryList），存放那些抢不到锁的线程。
// 结论： 锁住的是对象头中用于标识“谁拥有锁”以及“等待队列”的那部分内存结构。


```
---
> **示例代码**

```java
// 场景 A： 线程 T1 执行 add()，获取了 lockObj 的锁。
// 场景 B： 线程 T2 执行 unsafeAdd()。
  // T2 可以 直接执行 count++，因为它没有尝试获取 lockObj 的锁。
  // 这就是为什么常说“锁不住属性”，你必须确保所有访问该属性的路径都经过同一把锁的保护。
```
---

#### 问题32:java对象在内存中的结构

```java
// Java 对象在内存中 = 对象头 (Mark Word + 类型指针) + 实例数据 (你的属性) + 对齐填充 (补齐8字节)。

+-------------------------------------------------------+
|                  Java Object Memory                   |
+---------------------+-----------------+---------------+
|   对象头 (Header)   |  实例数据       |   对齐填充    |
|   (Object Header)   | (Instance Data) |   (Padding)   |
+---------------------+-----------------+---------------+
| - Mark Word         | - 定义的属性    | - 无意义字节  |
| - Klass Pointer     |   (int, ref...) |   (占位符)    |
| - (数组长度)*       |                 |               |
+---------------------+-----------------+---------------+
* 仅数组对象包含此项
```
---

#### 问题33:在一个主线程中调用子线程 会出现什么问题

> **思考的维度**

```java
// 主线程调用子线程本身没问题，核心挑战在于协调：
  // 1.时间协调：谁先谁后？（用 join 或 锁）
  // 2.数据协调：数据是否可见、是否原子？（用 volatile 或 synchronized）
  // 3.异常协调：子线程挂了主线程知道吗？（用 Future 或 全局异常处理器）
```
---

**\>>** **以下是主线程与子线程交互时最常出现的 5 大问题及其解决方案：**

>  主线程过早结束 (Main Thread Exits Early)

```java
// 现象：主线程启动了子线程，但主线程的代码执行完了，JVM 进程直接退出，导致子线程还没跑完就被强制终止。
// 原因：默认情况下，Java 线程是非守护线程（User Thread）。只要还有一个非守护线程在运行，JVM 就不会退出。但是，如果主线程是唯一的非守护线程，它执行完毕后，如果没有其他非守护线程被“正确持有”或逻辑上被忽略，JVM 可能会在某些特定场景下（如 daemon 设置错误）表现出异常行为。更常见的情况是：主线程没等子线程，直接打印“程序结束”，让人误以为子线程没执行。
// 后果：子任务未完成，数据未保存，资源未释放。

// 解决方案：
  // 使用 thread.join()：主线程调用子线程的 join() 方法，阻塞自己直到子线程执行完毕。
  // 使用 CountDownLatch 或 CyclicBarrier 等并发工具类等待。
```
---
```java
  // 主线程等待
Thread t = new Thread(() -> System.out.println("子线程执行..."));
t.start();
try {
    t.join(); // 主线程在这里等待，直到 t 执行完
} catch (InterruptedException e) {
    e.printStackTrace();
}
System.out.println("主线程结束（确保子线程已跑完）");
```
---
> 可见性问题 (Visibility)

```java
// 现象：主线程修改了一个共享变量，子线程读取不到最新的值；或者子线程修改了变量，主线程看到的还是旧值。
// 原因：CPU 缓存一致性。每个线程可能将变量缓存在自己的 CPU 核心缓存中，而不是直接读写主内存。没有同步机制时，一个线程的修改对其他线程不可见
// 后果：程序逻辑错误，出现“脏读”。
// 解决方案：
 // 使用 volatile 关键字修饰共享变量。
 // 使用 synchronized 锁或 Lock。
 // 使用原子类（如 AtomicInteger）。
```
---
> 顺序失控 (Ordering)

```java
// 现象：你希望子线程先初始化数据，主线程再使用数据。但实际上主线程可能先执行了使用数据的代码。
// 原因：线程调度的不确定性。操作系统决定哪个线程先运行，代码编写的顺序不代表执行顺序。
// 后果：空指针异常 (NullPointerException) 或使用未初始化的数据。
// 解决方案：
  // 显式控制顺序：使用 join() 确保子线程先跑完。
  // 使用并发工具：CountDownLatch (主线程 await，子线程 countDown)。
  // 使用 Future 获取异步结果。
```
---
> 异常丢失 (Exception Swallowing)

```java
// 现象：子线程内部抛出了异常（如 NullPointerException），但主线程毫无察觉，程序继续运行，直到后续逻辑出错。
// 原因：Thread.run() 中的异常默认只会打印到 stderr，不会抛出给调用 start() 的主线程。主线程无法通过 try-catch 捕获子线程的异常。
// 后果：故障难以排查，系统处于“假死”或不一致状态。
// 解决方案：
  // 1.在子线程的 run() 方法内部自行 try-catch 并记录日志。
  // 2.设置 Thread.setUncaughtExceptionHandler。
// 3.使用 FutureTask 或 ExecutorService，在主线程调用 future.get() 时可以重新抛出子线程的异常。
```
---

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/8abb4117-b2d6-4205-b3ad-0383b93d813d.png)

---

#### 问题34:CountDownLatch的用法 以及使用场景

> **是什么**

```java
 // 线程同步的工具类 
   // 让一个或多个线程等待，直到其他线程完成一组操作
// 形象地说，它就像一个倒计时器。初始化时设定一个计数值，每当有一个线程完成任务，计数值就减 1。当计数值归零时，所有正在等待的线程就会被唤醒，继续执行。

// 计数器  每当一个线程完成任务 计数器就减1

// 核心API
  // 1.CountDownLatch(int count): 构造函数。
   // 1.1 初始化计数器。count 代表需要等待的任务数量。

  // 2.await(): 等待方法。
    // 2.1 调用此方法的线程会阻塞（停止执行），直到计数器变为 0。
    // 2.2 如果计数器已经是 0，则直接通过，不阻塞。

  // 3.countDown(): 倒数方法。
    // 3.1 将计数器的值减 1。
    // 3.2 通常由执行任务的线程在任务完成后调用。
```
---
> **场景1-****主线程等待多个子线程完成 (1 对 N)**

```java
// 描述：主线程启动了很多子线程去并行处理任务（如加载数据、计算报表），主线程需要等所有子线程都做完后，才能汇总结果或关闭系统。
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class WaitForTasks {
    public static void main(String[] args) throws InterruptedException {
        int threadCount = 5;
        // 1. 创建计数器，数量为子线程个数
        CountDownLatch latch = new CountDownLatch(threadCount);
        
        ExecutorService executor = Executors.newFixedThreadPool(threadCount);

        for (int i = 0; i < threadCount; i++) {
            final int taskId = i;
            executor.submit(() -> {
                try {
                    System.out.println("线程 " + taskId + " 开始执行任务...");
                    Thread.sleep(1000); // 模拟耗时任务
                    System.out.println("线程 " + taskId + " 任务完成。");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } finally {
                    // 2. 任务完成后，计数器减 1 (非常重要，通常放在 finally 块中)
                    latch.countDown();
                }
            });
        }

        // 3. 主线程在这里阻塞等待，直到计数器变为 0
        System.out.println("主线程等待所有子线程完成...");
        latch.await(); 
        
        System.out.println("所有子线程已完成！主线程继续执行汇总逻辑。");
        executor.shutdown();
    }
}
```
---
> **场景2-****多个线程等待某个准备动作完成 (N 对 1)**

```java
// 描述：有多个线程（如并发测试线程、游戏玩家线程）需要同时开始执行，但它们必须等待一个“起跑信号”（如数据库连接建立完毕、服务器启动完毕、裁判发令）。
import java.util.concurrent.CountDownLatch;

public class ReadyStart {
    public static void main(String[] args) throws InterruptedException {
        int workerCount = 3;
        // 1. 计数器设为 1，代表只需要一个“发令枪”信号
        CountDownLatch startSignal = new CountDownLatch(1);

        for (int i = 0; i < workerCount; i++) {
            new Thread(() -> {
                System.out.println(Thread.currentThread().getName() + " 准备就绪，等待发令...");
                try {
                    // 2. 所有工作线程在这里阻塞，等待信号
                    startSignal.await(); 
                    System.out.println(Thread.currentThread().getName() + " 收到信号，开始狂奔！");
                    // 执行具体业务
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }).start();
        }

        // 模拟主线程做一些准备工作
        Thread.sleep(2000); 
        System.out.println("主线程：准备工作完成，发射信号！");
        
        // 3. 主线程调用 countDown，计数器变 0，所有等待的线程瞬间被唤醒
        startSignal.countDown(); 
    }
}

```
---

| 场景类型 | 角色关系 | 典型业务案例 |
| --- | --- | --- |
| 组装数据/并行计算 | 1 个主线程 等待 N 个子线程 | \- 微服务架构中，网关并行调用多个下游服务，汇总结果返回给用户。<br>\- 批量导入数据，多线程解析文件，全部解析完后再统一入库。<br>\- 性能测试中，等待所有压测线程运行结束再统计报告。 |
| 启动依赖/并发测试 | N 个子线程 等待 1 个信号 | \- 高并发压测：模拟 1000 个用户在同一毫秒内点击“秒杀”按钮（避免线程启动时间差导致的不公平）。<br>\- 应用启动：多个业务模块线程等待“数据库连接池”或“配置中心”初始化完成后才启动。<br>\- 游戏服务器：所有玩家加载完资源后，裁判（主线程）发出信号，游戏正式开始。 |

---

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/AJdl65A937zKBOke/img/9986cf86-53b1-4e42-8053-332d5ee543a1.png)

---
```java
// CountDownLatch 是解决“等待一组事件发生”这一需求的最简单、高效的工具。
// 想等大家做完？初始化 count = N，大家做完 countDown，主线程 await。
// 想大家一起开始？初始化 count = 1，大家 await，主线程准备好后 countDown。
```
---

#### 问题35:什么是AQS

```java
 // 是一种框架 一种机制
  // 如果被请求的共享资源空闲，则将当前请求资源的线程设置为有效工作线程，并将共享资源设置为锁定状态；如果被请求的共享资源被占用，则需要有一套线程等待和唤醒的机制。


// 【核心】
  // 【一个 volatile 整型变量 state：代表共享资源的状态】 + 一个 FIFO 线程等待队列 (CLH 变体)：当线程获取资源失败时，会被封装成节点放入这个队列中阻塞等待。

 // 简单的来说   【状态变量】 + CAS(抢锁) +  【等待队列】




```
---

#### 问题36: AQS 的原理是什么？

```java
// 1.核心是 volatile int state + FIFO 等待队列。
// 2.线程尝试获取资源，成功则执行，失败则入队阻塞。
// 3.资源释放时，唤醒队列中的后继线程。
// 4.基于模板方法模式，子类只需实现 tryAcquire/Release 等少量方法。


//  ReentrantLock 是如何基于 AQS 实现的？
  // ReentrantLock 内部有一个 Sync 类继承自 AQS。
  // state 表示重入次数：0 表示无锁，1 表示被当前线程持有，>1 表示重入。
  // tryAcquire 逻辑：
    // 如果 state == 0，CAS 修改 state 为 1，设置 exclusiveOwnerThread 为当前线程。
    // 如果 state > 0 且当前线程 == exclusiveOwnerThread，则 state++ (重入)。
    // 否则失败，进入 AQS 队列等待。

```
---

#### 问题37:fair lock (公平锁) 和 non-fair lock (非公平锁) 在 AQS 层面有什么区别？

```java
// 【非公平锁】：在 tryAcquire 时，不管队列里有没有人，直接尝试 CAS 抢锁。抢到了就直接执行，抢不到再排队。这会导致“插队”现象，吞吐量高但可能饿死。

// 【公平锁】：在 tryAcquire 时，先判断 hasQueuedPredecessors() (队列里是否有前驱节点)。如果有，直接返回失败去排队；如果没有，才尝试 CAS 抢锁。保证了先来后到。

```
---
```java
[线程 A] --> tryAcquire (失败) --> addWaiter (加入 tail) --> park (阻塞)
                                                      ^
                                                      |
[线程 B] --> 释放锁 --> tryRelease (成功) --> unparkSuccessor (唤醒 A)
                                                      |
[线程 A] <-------------------------------------------+
       --> 自旋尝试 tryAcquire (成功) --> 成为 head --> 执行业务
```
---

#### AQS 是通过维护一个 `state` 状态和一个 FIFO 队列，利用 CAS 和 LockSupport 来实现线程的阻塞与唤醒，从而构建出各种强大同步器的底层框架。

---

#### 问题38:`volatile` 解决什么问题 的？ 怎么用 什么场景用？

```java
 // "volatile 是 Java 关键字，主要保证两个特性
   // 1.可见性（修改后立即刷新到主内存，读取时强制从主内存加载）
   // 2.有序性（禁止指令重排序，通过内存屏障实现）。但它不保证原子性。
```
---
> **怎么理解【可见性】**

```java
// 在多线程环境下，每个线程都有自己的工作内存（CPU 缓存）。线程 A 修改了共享变量 x，只更新到了自己的工作内存中，如果没有同步机制，线程 B 可能永远读不到这个新值（一直读自己缓存里的旧值）。

// volatile 的作用：
 // 当线程 A 修改 volatile 变量时，JVM 会强制将该变量的新值立即刷新到主内存中。
// 当线程 B 读取 volatile 变量时，JVM 会强制它直接从主内存重新加载最新值，而不是使用缓存中的旧值。
// 底层原理：通过 Lock 前缀指令触发 CPU 缓存一致性协议（如 MESI 协议）。

```
---
> **具体使用场景-****状态标记量 (Status Flag)**

```java
// 场景：一个线程在后台循环处理任务，另一个线程（如 UI 线程或管理线程）需要通知它停止。


public class ShutdownTask implements Runnable {
    // 必须加 volatile，否则主线程修改 running = false，子线程可能永远看不到
    private volatile boolean running = true;

    @Override
    public void run() {
        while (running) {
            doWork();
        }
    }

    public void stop() {
        running = false; // 修改标志位
    }
}
```
---

#### 问题39:AQS与锁对象的Monitor有什么区别

> **结论**

```java
// 1.Object Monitor 是 JVM 内置的、基于 synchronized 关键字的底层原生锁机制，黑盒且固定。
// 2.AQS 是 JDK 层面（JUC 包）提供的同步框架，白盒且高度可定制，是 ReentrantLock、CountDownLatch 等高级锁的基石。（jdk api层面的）
```
---
> 1.实现原理与存储位置

**\>>** **Object Monitor:**

```java
// 每个 Java 对象头（Object Header）里都有一个 Mark Word。
// 当线程进入 synchronized 块时，JVM 会尝试将 Mark Word 中的锁标记修改为当前线程 ID（偏向锁/轻量级锁），如果失败则膨胀为重量级锁（指向堆中的 Monitor 对象）。
// 关键点：锁的状态与对象本身绑定。
```
---

**\>>** **AQS:**

```java
// 锁的状态不依赖对象头，而是依赖同步器内部的一个 volatile int state 变量。
// 等待线程被封装成 Node 对象，存入 AQS 维护的双向链表队列（CLH 变体）中。
// 关键点：锁的状态与同步器实例绑定，与业务对象解耦。
```
---
> 2.线程等待与唤醒机制 (最本质的区别)

```java
// Object Monitor (Wait Set):
维护一个 Wait Set（通常是一个单向链表或集合）。
调用 wait() 进入等待集，调用 notify() 时，JVM 随机 从 Wait Set 中选一个线程唤醒（不可控）。
如果需要实现“生产者 - 消费者”中区分“空”和“满”的条件，synchronized 必须配合 if/while 判断，且容易误唤醒（Spurious Wakeup），效率较低。
// AQS (Condition Queue):
AQS 内部可以创建多个 ConditionObject（条件队列）。
每个 Condition 维护一个独立的单向等待队列。
调用 condition.await() 将线程放入特定条件队列；调用 condition.signal() 可以精准唤醒该队列中的第一个线程。
优势：实现了多路通知，避免了无效唤醒，逻辑更清晰。
```
---
> 3.响应中断与超时

```java
// Object Monitor:
synchronized 阻塞在 enter 时（即获取锁时），无法响应中断。线程会一直傻等，直到拿到锁。
不支持“尝试获取锁 N 秒，拿不到就放弃”的功能。
// AQS:
提供了 lockInterruptibly()：在等待获取锁的过程中，如果线程被中断，会立即抛出 InterruptedException 并放弃获取锁。
提供了 tryLock(time, unit)：支持超时等待，避免死等。
优势：在构建高可用、可取消的任务系统时至关重要。
```
---
> 4.公平与非公平锁的判断

```java
// Object Monitor:
在 JDK 1.6 之前是非公平的。
在较新的 JDK 中，synchronized 的锁升级过程（偏向->轻量->重量）中，重量级锁的排队机制通常是非公平的（为了吞吐量），开发者无法通过参数强制改为公平锁。
// AQS:
完全由代码控制。构造函数传入 true 即为公平锁（检查队列中是否有前驱节点），传入 false 为非公平锁。
优势：可以根据业务场景灵活选择（要顺序还是要速度）。
```
---


#### 本地消息表
> 解决什么问题
```
典型场景：跨服务/跨库的数据一致性

比如「下单扣库存」：

订单服务写订单库

需要通知库存服务扣库存

但两个库不在一个事务里，没法用数据库本地事务保证


【订单服务A】 -------- > 【库存服务B】
```
> 设计一张消息表
```sql
CREATE TABLE local_message (
    id           BIGINT PRIMARY KEY AUTO_INCREMENT,
    biz_id       VARCHAR(64),      -- 业务唯一ID，用于幂等
    topic        VARCHAR(64),      -- 消息主题
    payload      TEXT,             -- 消息内容
    status       TINYINT,          -- 0=待发送 1=已发送 2=消费成功
    retry_count  INT DEFAULT 0,    -- 重试次数
    create_time  DATETIME,
    update_time  DATETIME
);
```
> 执行流程
```
┌──────────────── 订单服务（生产者）────────────────┐
│                                                    │
│  ① 开启本地事务                                     │
│     ├─ INSERT 订单表                               │
│     └─ INSERT 本地消息表 (status=待发送)            │
│  ② 提交事务  ← 这两步在同一个 DB 事务里，原子！      │
│                                                    │
│  ③ 异步任务/定时任务扫描 status=待发送 的消息        │
│  ④ 发送消息到 MQ / 直接调库存服务                    │
│  ⑤ 发送成功 → 更新 status=已发送                    │
│     发送失败 → 保持待发送，下次重试                  │
└────────────────────────────────────────────────────┘
                    ↓
┌──────────────── 库存服务（消费者）─────────────────┐
│  ⑥ 消费消息 → 扣库存                                │
│  ⑦ 消费成功 → 回执（或更新消息状态=消费成功）        │
│  ⑧ 消费失败 → MQ 重投 / 生产者重试                  │
└────────────────────────────────────────────────────┘

```
> 关键时序图
```
生产者                      MQ/网络                 消费方
  │                                                    │
  ├─ 本地事务: 订单 + 消息(待发送)                       │
  ├─ 定时任务扫描待发送                                  │
  ├─ 投递消息(message_id) ──────────────→              │
  ├─ 投递成功 → status=已发送  ← 到这里生产者的事基本完了  │
  │                                                    ├─ 收到消息
  │                                                    ├─ 幂等校验
  │                                                    ├─ 处理业务(扣库存)
  │                                                    ├─ 业务成功
  │  ←────────── 回执(message_id已消费) ────────────────┤
  ├─ 收到回执 → status=消费成功 ✅                       │
  │  ← 这才是「消费成功」更新的唯一正确时机               │

```

#### ThreadLocal解决了什么问题 用在什么场景
> 解决了什么问题
```
ThreadLocal 解决的是「多线程共享同一个对象时，如何让每个线程拥有自己的独立副本」的问题。 它把数据绑定到当前线程上，各线程读写互不影响，从而避免了共享变量的线程安全问题，也省去了加锁的开销。
```
> ThreadLocal底层
```
每个 Thread 对象内部有一个成员变量：
    ThreadLocal.ThreadLocalMap threadLocals;

ThreadLocalMap 的 key = ThreadLocal 对象（弱引用）
                 value = 你 set 进去的值

所以：ThreadA.get() 拿的是 ThreadA 的 map 里存的值
     ThreadB.get() 拿的是 ThreadB 的 map 里存的值 → 天然隔离

数据存在 Thread 里，不是存在 ThreadLocal 里。ThreadLocal 只是个「访问入口/钥匙」
Thread ──→ ThreadLocalMap ──→ Entry(key=ThreadLocal弱引用, value=数据)
   ↑
每个线程各有一份，互不可见
·
```
#### 责任链模式
```
责任链模式（Chain of Responsibility）
	把多个处理者串成一条链，请求沿着链依次传递，每个处理者决定是否处理、处理后是否继续往下传。
请求 ──→ 处理器A ──→ 处理器B ──→ 处理器C ──→ 结束
           │            │            │
        校验A         校验B        校验C
        （任一环节失败 → 中断，返回错误）
核心特征：

请求方不需要知道具体有哪些处理者

处理者之间解耦，可动态增删、调整顺序

天然适合**"多个校验/过滤依次执行"**的场景

HandlerChain.buildForUserPrivilege()
        │
        ▼
   ┌─────────────────────────────────────────┐
   │  [角色校验 Handler]                       │
   │        ↓                                 │
   │  [SOD规则校验 Handler]                    │
   │        ↓                                 │
   │  [账号合法性 Handler]                     │
   │        ↓                                 │
   │  [维度成员有效性 Handler]                 │
   └─────────────────────────────────────────┘
        │
   全部通过 → completed 日志
   任一失败 → 抛异常，中断

```
#### 限流为什么用信号量不用令牌桶？
```
因为它们解决的是两个不同维度的问题：

信号量（Semaphore）控制的是「并发数」——同一时刻最多有几个线程/请求在处理

令牌桶（Token Bucket）控制的是「速率」——单位时间内最多放行多少个请求

你项目里的限流场景（比如保护下游账号系统、授权接口），要防的是"同时太多请求压垮下游"，而不是"单位时间内请求总量过大"，所以用信号量更对症。这不是"信号量比令牌桶好"，而是"需求不同，选型不同"
信号量：同一时刻最多 N 个在跑（N 个许可证，用完就等/拒）
        ┌─────┬─────┬─────┐
        │ 线程1│线程2│线程3│   ← 最多3个并行
        └─────┴─────┴─────┘
        第4个请求 → 拿不到许可证 → 等待或拒绝

令牌桶：每秒放行 N 个，按速率补充
        桶容量=10，速率=5/s
        空闲时桶满(10个) → 突发可瞬时放行10个
        之后每秒补5个令牌 → 稳定5 QPS
授权校验场景的真实威胁是：

突然来了 1000 个请求，同时去调下游账号系统 / 查配置库 → 下游连接池被打爆、RT 飙升、雪崩

你真正要保证的是「同一时刻最多 20 个请求在调下游」，而不是「每秒最多 100 个请求」。

信号量天然表达这个语义：20 个许可证，第 21 个请求拿不到就拒绝/等待。

令牌桶控制的是"每秒 100 个"，但这 100 个可能是同一瞬间一起冲进去的，并发数依然没被限制住。



```

#### 什么是聚簇索引（Clustered Index） | 非聚簇索引（Secondary Index）
聚簇索引 = 数据本身；非聚簇索引 = 数据的地图（指向主键）
一个表 只有一个 聚簇索引（Clustered Index）
一张表只有一个聚簇索引——因为数据只能按一种方式物理排列。
InnoDB 有个关键设计：表的数据不是"独立存放"的，而是"按主键顺序组织成一棵 B+ 树"。
```
表 users(id, name, age, ...)
        │
        ▼
   主键 id 的 B+ 树
   ┌────────────────────────────┐
   │        非叶子节点            │
   │      [ 10 | 20 | 30 ]       │  ← 只存主键，用于导航
   └────────────────────────────┘
              │
   ┌──────────┴──────────┐
   ▼                     ▼
叶子节点（存的是【整行数据】！）
┌──────────────┐   ┌──────────────┐
│ id=1,name=张三│   │ id=5,name=李四│
│ age=20,...   │   │ age=30,...   │   ← 完整的行记录都在这
└──────────────┘   └──────────────┘
   叶子节点之间用链表相连（支持范围查询）


聚簇索引  特点: 从根节点一路导航到叶子 → 直接拿到整行（id、name、age 全有了） | 一次索引查找 = 拿到全部数据，这就是为什么"主键查询最快"
```
非聚簇索引（二级索引）：叶子只存主键
```
即普通索引。其叶子节点存储的是主键 ID，而不是整行数据
这是理解的关键差异。 假设你在 name 上建了个普通索引：
       name 的 B+ 树（二级索引）
   ┌────────────────────────────┐
   │        [ 张三 | 李四 | 王五 ]│  ← 按 name 排序
   └────────────────────────────┘
              │
   ┌──────────┴──────────┐
   ▼                     ▼
叶子节点（存的是【name + 主键id】！）
┌────────────────┐   ┌────────────────┐
│ name=张三, id=1 │   │ name=李四, id=5 │
└────────────────┘   └────────────────┘
       ↑                    ↑
   只存 name 和 id       没有 age、没有其他列！
关键点：二级索引的叶子节点只存"索引列的值 + 主键 ID"，不存整行。

```
回表
```
   二级索引(name树)              聚簇索引(主键树)
   ┌─────────────┐              ┌─────────────┐
   │ name=张三    │  回表         │  id=1        │
   │   id=1      │ ─────────→    │ 整行数据全在这 │
   └─────────────┘              └─────────────┘
      第1次查找                    第2次查找

```
#### 线程池
```
public ThreadPoolExecutor(
    int corePoolSize,                 // ① 核心线程数
    int maximumPoolSize,              // ② 最大线程数
    long keepAliveTime,               // ③ 空闲线程存活时间
    TimeUnit unit,                    // ④ 时间单位
    BlockingQueue<Runnable> workQueue,// ⑤ 任务队列
    ThreadFactory threadFactory,      // ⑥ 线程工厂
    RejectedExecutionHandler handler  // ⑦ 拒绝策略
)

```
> 任务提交后 执行流程
```
      提交任务
         │
    ┌────▼─────┐  是   ┌──────────┐
    │核心线程未满├──────→│创建核心线程│
    └────┬─────┘       └──────────┘
         │否
    ┌────▼─────┐  是   ┌──────────┐
    │ 队列未满  ├──────→│  入队等待  │
    └────┬─────┘       └──────────┘
         │否
    ┌────▼──────┐ 是   ┌──────────┐
    │最大线程未满├──────→│创建非核心线程│
    └────┬──────┘       └──────────┘
         │否
    ┌────▼─────┐
    │ 拒绝策略  │
    └──────────┘

```
线程池为什么先用队列、不用最大线程？
```
为了控制资源。如果一上来就创建到 max 线程，会瞬间消耗大量资源；先排队能复用核心线程、平滑处理流量。只有队列都满了说明真的扛不住，才扩容。这是**"先排队，后扩容"**的设计。
```
corePoolSize 和 maximumPoolSize 怎么设置？
```
任务类型	建议
CPU 密集型（计算）	core = CPU核数 + 1（+1 防线程偶尔阻塞）
IO 密集型（网络/DB）	core = CPU核数 × 2 或 CPU核数 / (1 - 阻塞系数)，阻塞系数 0.8~0.9
实际	先按公式估算，再压测调整
```
线程池状态有哪些？（面试加分）
```
RUNNING    // 正常运行，接受新任务、处理队列
SHUTDOWN   // 不接新任务，但处理完队列剩余任务（shutdown()）
STOP       // 不接新任务、不处理队列、中断正在执行的（shutdownNow()）
TIDYING    // 所有任务结束，准备终止
TERMINATED // 彻底终止

```
线程的状态
```
NEW           // 新建：new Thread() 但还没 start()
RUNNABLE      // 可运行：调了 start()，可能正在跑或在等 CPU 时间片
BLOCKED       // 阻塞：等待获取 synchronized 锁
WAITING       // 无限等待：wait() / join() / park()，需别人唤醒
TIMED_WAITING // 计时等待：sleep(n) / wait(n) / join(n)，超时自动醒
TERMINATED    // 终止：run() 执行完 或 异常退出

```
```
                    start()
       NEW ─────────────────────→ RUNNABLE ──────────────→ TERMINATED
                                    │  ↑                        ↑
                      ┌─────────────┤  │                        │
                      │             │  │                        │
              获取锁失败 │      拿到锁 │  │ run()结束/异常          │
                      ↓             │  │                        │
                  BLOCKED ──────────┘  │                        │
                                       │                        │
                          ┌────────────┼────────────┐           │
                          │            │            │           │
                   wait()/join()   sleep(n)/     唤醒/超时        │
                          ↓       wait(n)          ↓             │
                      WAITING ────→ TIMED_WAITING ─┘             │
                          │            │                         │
                          └────────────┴─────────────────────────┘

```
线程的 join() 有什么用？
```
让当前线程等待另一个线程执行结束再继续。
Thread t = new Thread(() -> { /* 耗时任务 */ });
t.start();
t.join();       // main 线程在这里等 t 执行完，再往下走
System.out.println("t 结束了");

```

#### 如何理解Spring的IOC
> Bean的生命周期主线
```
① 扫描/读取配置（@ComponentScan / XML / @Bean）
        ↓
② 生成 BeanDefinition（Bean 的"定义/元数据"：类名、作用域、依赖等）
        ↓
③ 实例化（反射 new 出对象）
        ↓
④ 属性注入（DI：把依赖注入进去）
        ↓
⑤ 初始化（Aware 回调 → BeanPostProcessor 前置 → @PostConstruct/init-method → 后置）
        ↓
⑥ 放入单例池（一级缓存 singletonObjects）
        ↓
⑦ 使用（getBean / @Autowired 拿到）
        ↓
⑧ 销毁（容器关闭时 @PreDestroy / destroy-method）

```
```
  配置文件/注解
       │  读取
       ▼
 ┌───────────────┐
 │ BeanDefinition │  ← Bean 的"图纸"
 └───────────────┘
       │  反射实例化
       ▼
   [ 空对象 ]  ──属性注入(DI)──→  [ 装配好的对象 ]
                                      │ 初始化
                                      ▼
                              [ 就绪的 Bean ]
                                      │
                                      ▼
                                 单例池缓存

```
#### 单例Bean
Spring怎么保证 单例Bean的
Spring 用 synchronized + 单例池 Map + 双重检查 保证并发下也只创建一个实例
```
① 容器启动，为每个 Bean 生成 BeanDefinition（标记 singleton）
        ↓
② getBean("xxx") 时，先查单例池 singletonObjects
        ↓
③ 池里有 → 直接返回（不走创建流程）
   池里没有 → 创建（加锁 + 双重检查），放入池

```
```
// DefaultSingletonBeanRegistry.getSingleton()
synchronized (this.singletonObjects) {          // ← 加锁
    Object singleton = this.singletonObjects.get(beanName);
    if (singleton == null) {                     // ← 双重检查
        singleton = createBean(beanName);
        this.singletonObjects.put(beanName, singleton);
    }
    return singleton;
}

```
单例Bean也不是线程安全的
```
单例 = 所有线程共享同一个对象。如果这个对象有可变成员变量，多线程并发读写就会数据错乱。
```

#### 什么是RPC
> 是什么
```java
RPC = Remote Procedure Call（远程过程调用）。核心是：让调用远程服务像调用本地方法一样简单，把网络通信的复杂性藏起来。
RPC = 代理 + 序列化 + 网络传输 + 服务发现 + 负载均衡，目标是"远程调用像本地调用"。
RPC的核心组件
组成	作用
代理（Stub）	让调用方"像调本地方法"一样调远程
序列化/反序列化	把对象变成字节流（跨网络传）
网络传输	TCP/HTTP，把字节流送到对端
服务寻址	注册中心找到服务提供者地址（Dubbo 用 ZK/Nacos）
负载均衡/容错	多个提供者怎么选、失败怎么办

调用方                          网络                     服务方
  │                                                          │
  ▼                                                          │
[动态代理]                                                    │
  │ 拦截方法调用                                             │
  ▼                                                          │
[序列化] 对象 → 字节流                                        │
  │                                                          │
  ▼                                                          │
[网络传输] ────────── TCP/HTTP ──────────► [反序列化] 字节流 → 对象
                                                │
                                                ▼
                                          [反射调用真实方法]
                                                │
                                                ▼
                                          [结果序列化] ──────► [反序列化] → 返回给调用方



代理：调用方拿到的不是真实对象，是代理（Invoker 的封装）
服务发现：从注册中心（ZK/Nacos）拿 Provider 地址列表
负载均衡：从列表选一个（Dubbo 有 5 种策略）
容错：调用失败按 Cluster 策略处理（重试/快速失败）
序列化：Dubbo 默认 hessian2

```
#### RPC 怎么保证"高可用"？
```
请求 → 负载均衡选 Provider
         │
         ▼
    调用超时/失败？
         │
    ├─ 否 → 返回
    └─ 是 → Cluster 策略处理
              ├─ Failover → 换台重试（注意幂等）
              ├─ Failfast → 立即报错
              └─ 熔断打开 → 直接降级返回兜底值

```
#### Dubbo 的服务注册与发现机制
```
① Provider 启动
      │ 把 接口名+地址+方法 注册到注册中心
      ▼
② 注册中心（ZK/Nacos）保存节点
      │
③ Consumer 启动
      │ 订阅接口 → 拉取 Provider 列表（本地缓存）
      ▼
④ 调用时：从本地缓存的列表里选（负载均衡）
      │
⑤ Provider 下线/宕机
      │ 注册中心感知 → 推送给 Consumer → 更新本地列表
      ▼
⑥ Consumer 拿到新列表，调用自动避开坏节点

```

> 为什么Consumer要本地缓存列表
```
性能 + 可用性。每次调用都查注册中心太慢；本地缓存后，即使注册中心挂了，已有列表还能继续调（注册中心不是调用链的强依赖）。
```

#### Dubbo 的负载均衡策略有哪些？
```
Dubbo 负载均衡（SPI 扩展点 LoadBalance）
├── RandomLoadBalance       ⭐ 默认，加权随机
├── RoundRobinLoadBalance   加权轮询
├── LeastActiveLoadBalance  最少活跃调用数
├── ConsistentHashLoadBalance 一致性哈希
├── ShortestResponseLoadBalance 最短响应时间（2.7.7+）
└── （自定义）扩展 LoadBalance 接口

```
> 权重
```
服务端配置：<dubbo:service weight="100"/> 或 @DubboService(weight = 100)
机器性能不同，分配的流量不同。权重越大，被选中的概率越高。
```
> RandomLoadBalance（加权随机，默认）
```
随机数 offset ∈ [0, 200)

  [0, 100)   → 机器A（权重100，概率 50%）
  [100,150)  → 机器B（权重50， 概率 25%）
  [150,200)  → 机器C（权重50， 概率 25%）

offset=73 → 减 A(100) → -27 < 0 → 选 A ✅

```
> RoundRobinLoadBalance（加权轮询）
```
平滑加权轮询（Smooth Weighted Round Robin）——借鉴 Nginx 算法：
// 核心思想：每次选"当前权重最大"的，选完后被选者权重减去总权重
// 每个 Invoker 维护一个 currentWeight

// 初始 currentWeight = [0, 0, 0]，weight = [100, 50, 50]，total = 200

// 第1次：current += weight → [100, 50, 50] → 选最大 A
//        A 的 current -= total → [0, 50, 50]
// 第2次：current += weight → [100, 100, 100] → 选 A（并列取第一个）
//        A -= total → [0, 100, 100]... 

```
> LeastActiveLoadBalance（最少活跃调用数）
```
机器A：活跃 5 个请求（处理慢，堆积）
机器B：活跃 1 个请求
机器C：活跃 1 个请求

→ 选 B 或 C（最少活跃），不会给 A

```
> 一致hash
```
原理：相同参数的请求，永远打到同一台机器——用一致性哈希环。
           0
       ┌───┴───┐
    hash环（2^32）
   机器A(有虚拟节点 A1,A2,A3...)
   机器B(有虚拟节点 B1,B2,B3...)
   机器C(有虚拟节点 C1,C2,C3...)

   请求参数 hash → 落到环上某点 → 顺时针找第一个节点 → 就是目标机器
// 默认用第一个参数做 hash
// 可通过 hash.arguments 配置用第几个参数
// 虚拟节点数默认 160（hash.nodes）

```
#### Dubbo 的集群容错策略 调用失败了怎么办
> 流程
```
一次 RPC 调用
   │
   ▼
① Cluster（集群）—— 把多个 Provider 包装成一个"逻辑 Invoker"
   │
   ▼
② Directory —— 拿到可用的 Provider 列表
   │
   ▼
③ Router —— 过滤（标签路由/灰度）
   │
   ▼
④ LoadBalance —— 选一台 ⭐"选谁"
   │
   ▼
⑤ 真正调用 ─── 失败？ ───► ⭐"失败怎么办" = Cluster 容错策略

Failover（默认，失败换台重试，默认 2 次，只重试 RPC 异常不重试业务异常）、Failfast（失败立即报错不重试）、Failsafe（忽略异常返回空）、Failback（后台定时重试）、Forking（并行多个取最快）、Broadcast（广播所有节点）。

最关键的判断标准是是否幂等：Failover 重试能提高成功率，但超时时服务端可能已经执行成功，重试会导致重复调用，所以非幂等的写操作（支付、授权）必须用 Failfast，或者业务做幂等（唯一索引/状态机）双保险。幂等的读操作才用 Failover。

我们 FAPM 的授权写操作用 Failfast + DB 唯一索引兜底，查询类用 Failover，审计日志用 Failsafe，通知所有节点刷缓存用 Broadcast。Cluster 本身也是 SPI 扩展点，可以自定义。」
```
> 策略
```
Dubbo Cluster（SPI 扩展点）
├── FailoverCluster   ⭐ 默认，失败重试（换台）
├── FailfastCluster   失败立即报错
├── FailsafeCluster   失败忽略
├── FailbackCluster   失败后台重试
├── ForkingCluster    并行调多个取最快
├── BroadcastCluster  广播所有，任一失败即失败
└── AvailableCluster  调第一个可用的（新版本）

```
> FailoverCluster   ⭐ 默认，失败重试（换台）
```
// FailoverClusterInvoker.doInvoke（简化）
for (int i = 0; i <= retries; i++) {           // retries 默认 2，所以循环 3 次
    Invoker<T> invoker = select(loadbalance, invokers, invoked, available);  // ← 选一台
    invoked.add(invoker);                       // 记录已调过的，下次避开
    try {
        Result result = invoker.invoke(invocation);
        return result;
    } catch (RpcException e) {
        if (e.isBiz()) { throw e; }             // 业务异常不重试（只重试 RPC 层异常）
        // 网络超时、连接失败等 → 继续循环重试下一台
    }
}
throw new RpcException("Failed after retry " + retries);
调用 A → 超时/网络异常
   │
   ▼ 重试（避开 A，选 B）
调用 B → 成功 ✅

```
> FailfastCluster —— 失败立即报错
```
// FailfastClusterInvoker.doInvoke（简化）
Invoker<T> invoker = select(loadbalance, invokers, null, available);
try {
    return invoker.invoke(invocation);
} catch (Throwable e) {
    throw new RpcException("Failfast invoke providers...", e);   // ← 直接抛，不重试
}

调用 A → 失败
   │
   ▼ 不重试
直接抛 RpcException ❌

```
> FailsafeCluster —— 失败忽略
```
try {
    return invoker.invoke(invocation);
} catch (Throwable e) {
    logger.error("Failsafe ignore exception", e);   // 只记日志
    return new RpcResult();                          // 返回空结果
}

```
> FailbackCluster —— 失败后台重试
```
原理：调用失败，记录到失败列表，后台定时（默认 5 秒）重试，对调用方立即返回成功。
try {
    return invoker.invoke(invocation);
} catch (Throwable e) {
    // 失败 → 放入失败队列，后台定时重试
    addFailed(loadbalance, invokers, invocation);   // 定时任务 5s 后重试
    return new RpcResult();                          // ← 立即返回"成功"
}
调用 A → 失败
   │
   ▼ 立即返回（假装成功）
调用方继续
   │
   ▼（后台线程，5 秒后）
自动重试，直到成功

```
> ForkingCluster —— 并行调用取最快
```
        ┌──► 调 A ──┐
调用 ───┤          ├──► 谁先回用谁（比如 B 先回，用 B）
        └──► 调 B ──┘

```
> BroadcastCluster —— 广播所有
```
for (Invoker<T> invoker : invokers) {
    try {
        invoker.invoke(invocation);   // 每个都调
    } catch (RpcException e) {
        exception = e;                 // 记录异常，继续调下一个
    }
}
if (exception != null) throw exception;   // 只要有一个失败就抛

```
#### 什么是dubbo直连
```
Dubbo 直连（Direct Connection）就是"绕过注册中心，Consumer 直接连 Provider 的 IP:端口"。它是 Dubbo 的调试/测试手段，不是生产环境的常规用法。面试官问它，本质是在考你"懂不懂注册中心的作用"和"能不能说清什么场景该用、什么场景千万别用"。
【常规调用：走注册中心】
Provider ──注册──► 注册中心(ZK/Nacos) ◄──订阅── Consumer
                                    │
                                    ▼ 拿到列表（本地缓存）
                              Consumer ──TCP──► Provider


【直连：绕过注册中心】
Provider ◄───────── TCP 直连 IP:端口 ───────── Consumer
        （URL 里写死 Provider 地址，不查注册中心）

```
> 直连的方式
```
方式1:@DubboReference 直接写 url（最常用）
// 点对点直连：url 指定协议 + IP + 端口 + 接口全名
@DubboReference(url = "dubbo://192.168.1.100:20880/com.fapm.api.UserService")
private UserService userService;


方式2:XML配置
<dubbo:reference id="userService"
                 interface="com.fapm.api.UserService"
                 url="dubbo://192.168.1.100:20880"
                 check="false"/>

方式3:-D 启动参数（不改代码，临时直连）
# 用 JVM 参数指定，覆盖配置里的地址
java -Ddubbo.reference.com.fapm.api.UserService=dubbo://192.168.1.100:20880 -jar app.jar
直连时一定要配 check="false"（或 @DubboReference(check = false)）。否则 Consumer 启动时会检查 Provider 是否可用，Provider 没起来就启动失败（check=true 是默认行为，走注册中心时也同理）。
```



























