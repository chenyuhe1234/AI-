# Redis面试题

#### 问题1:基于Redis分布式锁的实现原理

> **解决什么问题的**

```java
// 基于 Redis 的分布式锁是分布式系统中解决资源竞争问题的常用方案
// 核心原理是利用 Redis 的单线程特性
  // 命令原子性执行 setNX
  // 过期机制
```
---
> `**SET**` **命令支持扩展参数，可以将“设置值”和“设置过期时间”合并为一个原子操作：**

```java
// SET lock_key unique_value NX EX 30

// lock_key: 锁的键名
// unique_value: 唯一标识（通常是 UUID + 线程ID），用于后续释放锁时验证身份（防止误删别人的锁）
// NX: Not Exists，只有键不存在时才设置。
// EX 30: 设置过期时间为 30 秒。
```
```
「Redis 分布式锁用 SET key value NX EX 一条命令原子完成"不存在才设置 + 设过期"，NX 保证互斥，EX 防死锁。
        ┌──────────────────────────────────────┐
        │  加锁：SET key uuid NX EX 30          │
        └──────────────────┬───────────────────┘
                           │
              ┌────────────┴────────────┐
           OK（拿到锁）              失败（锁被占）
              │                          │
              ▼                          ▼
       执行业务逻辑                等待/重试/直接失败
              │
              ▼
        ┌──────────────────────────────────────┐
        │ 解锁：Lua 脚本                         │
        │  if get(key)==uuid then del(key) end  │
        └──────────────────────────────────────┘

```
---
> **锁的释放 可能出现误删**

```java
// 【场景】
 // 【业务执行的时间】 > 【锁的过期时间】 
// 锁会自动失效，此时另一个客户端可能已经获取了锁。如果原客户端此时执行 DEL，就会误删别人的锁。

// 所以我们在【删除】锁时 要确认我们的删除的锁 是我们想要删除的锁

```
---
> **所以我们在【删除】锁时 要确认我们的删除的锁 是我们想要删除的锁**

```java
// 释放锁时必须先判断当前锁的 Value 是否等于自己持有的 unique_value，如果是则删除。为了保证“判断”和“删除”的原子性，必须使用 Lua 脚本：

// 借助lua脚本
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end

  // KEYS[1]: 锁的键名。
  // ARGV[1]: 客户端持有的唯一标识。
```
---
> **方案2:给【锁】续期-看门狗机制**

```java
// 【场景】
 // 设置锁过期时间为 30 秒，但业务逻辑执行了 40 秒。

// 【后果】
  // 第 30 秒时锁自动释放，其他线程获取锁；第 40 秒原线程执行完毕，删除了“别人”的锁。

// 看门狗机制
 // 原理:客户端在获取锁成功后，启动一个后台定时任务（看门狗）。

// 动作:每隔一段时间（如 10 秒），检查业务是否还在运行。如果仍在运行，则将锁的过期时间“续期”回初始时间（如 30 秒）。

// 结果:只要客户端活着且持有锁，锁就不会过期；一旦客户端宕机，看门狗停止，锁会在最后一次续期后的过期时间点自动释放。


```
---
> **在实际开发中，强烈建议直接使用 Redisson 库，它封装了上述所有复杂逻辑（原子操作、Lua 脚本、看门狗、可重入）。**

```java
RLock lock = redisson.getLock("myLock");

// 尝试加锁，最多等待 10 秒，上锁以后 30 秒自动解锁（若开启看门狗，30秒仅为初始值，会自动续期）
boolean isLocked = lock.tryLock(10, 30, TimeUnit.SECONDS);

if (isLocked) {
    try {
        // 执行业务逻辑
        doBusiness();
    } finally {
        // 自动判断是否是自己的锁并释放
        lock.unlock();
    }
} else {
    // 获取锁失败处理
    log.warn("获取锁失败");
}
```
---

#### 问题2:关系型数据库与非关系型数据库的区别

| 特性 | 关系型数据库 (RDBMS) | 非关系型数据库 (NoSQL) |
| --- | --- | --- |
| 定义 | 基于关系模型，数据以二维表形式存储，行与列结构严格。 | 泛指非关系型、分布式、不保证遵循 ACID 的数据存储系统。 |
| 代表产品 | MySQL, PostgreSQL, Oracle, SQL Server, SQLite | Redis, MongoDB, Cassandra, HBase, Elasticsearch, Neo4j |
| 查询语言 | SQL (结构化查询语言)，标准统一。 | 各自定义的 API 或查询语言 (如 MongoDB 的 JSON 查询，Redis 命令)。 |
| 核心哲学 | 数据一致性优先，强调事务安全。 | 高性能、高扩展性优先，强调灵活性和吞吐量。 |

---

#### 问题3:Redis的持久化机制

```java
// Redis的持久化机制
    // 1.RDB 快照持久化
      // Redis 会按照配置规则，在指定的时间间隔内，将内存中的数据集快照（二进制格式）写入磁盘文件
    // 2.AOF 增量持久化



```
> **RDB持久化配置**

```java
save 900 1      # 900秒内至少有1个key被修改
save 300 10     # 300秒内至少有10个key被修改
save 60 10000   # 60秒内至少有10000个key被修改

// 触发时，Redis 会 fork 一个子进程，由子进程负责将数据写入临时文件，写完后替换旧的 dump.rdb。主进程在此期间继续处理客户端请求（利用操作系统的 Copy-On-Write 机制保证数据一致性）。

// 【缺点】
    // 如果 Redis 在两次快照之间宕机，最后一次快照后的所有数据都会丢失。
```
---
> **生产环境通常配置 RDB + AOF 混合模式，既保证恢复速度，又最大限度减少数据丢失。**

```java
// 虽然默认是 RDB，但在对数据安全性要求较高的生产环境中，强烈建议开启 AOF 或使用 混合持久化。

// AOF (Append Only File)：记录每次写操作命令，重启时重放。数据更安全（可配置每秒同步），但文件大、恢复慢。

// 混合持久化 (Redis 4.0+)：
  // 原理：AOF 重写时，将当前内存数据以 RDB 格式 写入 AOF 文件开头，后续的增量写命令以 AOF 格式 追加。
 // 优势：兼具 RDB 的快速加载（前半部分）和 AOF 的数据安全性（后半部分增量日志）。
// 配置：
  appendonly yes              # 开启 AOF
aof-use-rdb-preamble yes    # 开启混合持久化 (Redis 4.0+ 默认开启)
```
---

#### 问题4:假如Redis里面有1亿个key 其中有10w个key是以某个固定的已知的前缀开头的 如何将他们全部的找出来 如果这个redis正在给线上的业务提供服务 那么使用keys指令会有什么问题

> **不能使用keys pattern** 

```java
// Redis的命令执行阶段是【单线程】的  KEYS pattern 命令的时间复杂度是 O(N)，其中 N 是数据库中 Key 的总数。
   // 1.在你的场景中，N = 1 亿。
   // 2.当执行 KEYS prefix:* 时，Redis 必须遍历这 1 亿个 Key 进行匹配。
   // 3.后果：在这几秒甚至几十秒的遍历过程中，Redis 无法响应任何其他请求。
   // 4.现象：线上所有业务（登录、下单、查询等）全部卡死、超时，导致服务雪崩。


```
---
> **使用SCAN命令  借助游标 每次返回一批数据**

```java
// 【SCAN 的原理】
  // SCAN 基于游标（Cursor）进行迭代。它不是一次性返回所有结果，而是分批次返回
  // 1.非阻塞：每次执行只遍历字典的一小部分，耗时极短（微秒级），不会阻塞主线程。
  // 2.分页返回：服务端返回一部分结果和一个新的游标，客户端拿着新游标继续请求，直到游标返回 0。
```
---
> 如何使用 `**SCAN**` 查找前缀 Key

```java
// 命令格式：SCAN cursor [MATCH pattern] [COUNT count]
# 第 1 次请求 一次性返回1000 满足要求的
> SCAN 0 MATCH "prefix:*" COUNT 1000
1) "2345"  (返回的新游标)
2) ["prefix:key1", "prefix:key2", ...] (部分结果)

# 第 2 次请求 (使用上一次返回的游标 2345)
> SCAN 2345 MATCH "prefix:*" COUNT 1000
1) "8976"
2) ["prefix:key3", ...]

# ... 重复直到游标返回 0
> SCAN 8976 MATCH "prefix:*" COUNT 1000
1) "0"   (游标为 0，表示遍历结束)
2) ["prefix:key_last"]
```
---

#### 问题5:Redis有哪些基本的数据类型

| 类型 | 底层结构 (简略) | 典型应用场景 |
| --- | --- | --- |
| String | 动态字符串 (SDS) | 缓存对象、计数器 (点赞/浏览)、分布式锁 (`SETNX`)、Session 共享。 |
| List | 双向链表 / 压缩列表 | 消息队列 (简单版)、最新列表 (如微博最新动态)、栈/队列。 |
| Hash | 哈希表 / 压缩列表 | 存储对象 (如用户信息)，支持字段级修改，比 String 更省空间。 |
| Set | 哈希表 / 整数集合 | 去重 (如抽奖名单)、共同好友 (交集)、随机抽取。 |
| ZSet (Sorted Set) | 跳表 + 字典 | 排行榜 (带分数排序)、延时队列 (时间戳作为 score)。 |
| Bitmap | 位图 | 用户签到、在线状态统计 (极度节省空间)。 |
| HyperLogLog | 概率算法 | 海量数据去重统计 (如 UV 统计)，允许极低误差。 |
| Geo | GeoHash | 附近的人、地理位置距离计算。 |

---

#### 问题6:Redis的内存淘汰机制

> **什么是Redis的内存淘汰机制**

```java
// 当 Redis 使用的内存达到 maxmemory 配置上限时，新的写入操作（如 SET, LPUSH 等）会触发淘汰机制。
// 1.如果配置了淘汰策略：Redis 会根据策略删除部分 Key，腾出空间写入新数据。
// 2.如果没有配置（或配置为 noeviction）：Redis 会拒绝写入，返回 (error) OOM command not allowed when used memory > 'maxmemory' 错误，但读操作依然正常。
```
---
> **不同的场景 用不同的策略**

```java
// 场景1:存缓存场景
  // 在所有的key去淘汰 避免存在僵尸数据
    // allkeys-lru 或 allkeys-lfu

// 场景2:混合场景（缓存 + 持久化数据）
  // 业务：Redis 中既存了临时验证码（有过期时间），又存了部分配置信息（无过期时间，希望永久保存）。
 // 痛点：如果用 allkeys-lru，可能会误删那些不常读但必须存在的配置信息。
 // 保护那些没设过期时间的“重要数据”，只牺牲那些明确标记为“临时”的数据


// 场景3:周期性热点数据（如秒杀、微博热搜）
  // 1.业务：某商品在上午 10 点秒杀，访问量巨大；下午没人看。
  // 2.痛点：LRU (最近最少使用) 可能会误杀。因为该商品昨天很热，今天刚冷下来，LRU 觉得它“最近”用过，可能留着它而删掉了一个刚开始变热的商品。
  // 推荐策略：allkeys-lfu (Least Frequently Used)。
  // LFU 基于访问频率。秒杀商品虽然刚才访问多，但长期频率可能不如那些常年稳定的热门商品。LFU 能更精准地识别“长期热点”和“短期突发热点”，避免短期突发流量挤占长期热点的空间。
```
---
> **具体的淘汰策略**

```java
// 当内存达到 maxmemory 时，Redis 如何处理？
// 1.noeviction：报错（默认）。
// 2.allkeys-lru：从所有 key 中剔除最近最少使用的（最常用，适合纯缓存）。
// 3.volatile-lru：从设置了过期时间的 key 中剔除最近最少使用的。
// 4.allkeys-random / volatile-random：随机剔除。
// 5.volatile-ttl：剔除即将过期的 key。
// 6.LFU (Least Frequently Used)：4.0+ 新增，按访问频率淘汰（比 LRU 更智能）。


// LRU (Least Recently Used) 和 LFU (Least Frequently Used) 是两种最经典的缓存淘汰算法。它们的核心区别在于“判断数据是否重要的标准不同”。

// 1.LRU 关注的是 “最近”：谁最近没被用过，就淘汰谁。（基于时间）
// 2.LFU 关注的是 “频率”：谁总共被用的次数最少，就淘汰谁。（基于次数）

```
---

#### 问题7: 什么是缓存穿透、缓存击穿、缓存雪崩？如何解决？
```java
【穿透】缓存和DB都没有，请求每次都穿透到DB
  请求 → [缓存 miss] → [DB 查无此数据] → 返回空
  请求 → [缓存 miss] → [DB 查无此数据] → 返回空   ← 恶意刷
  请求 → [缓存 miss] → [DB 查无此数据] → 返回空

【击穿】一个热点 key 过期瞬间，大量请求打穿
  请求 ┐
  请求 ├→ [热点key 刚过期] → 全部打到 DB（并发查同一条）
  请求 ┘

【雪崩】大量 key 同时过期
  请求 → [key1 过期] ┐
  请求 → [key2 过期] ├→ 全部打到 DB（大面积）
  请求 → [key3 过期] ┘

```
> **什么是缓存穿透**

```java
// 【缓存穿透】是指【缓存】与【数据库】都没有数据 而用户不断发起请求 发起id=-1的请求 这样的数据不可能存在 这时的用户可能是【攻击者】 攻击导致数据压力过大 直接打死

// 恶意的攻击 缓存里面没有数据 数据库里面也没有数据


// 【解决方案】
  // 1.布隆过滤
      // 1.1 针对所有可能的请求参数进行hash计算 计算出一个int类型的值 将其存储到bitMap中 只有请求参数对应的hash值 在bitMap中存在 才允许请求 其他的都拦截 返回空
  // 2.缓存null对象 Map<key,null>
    // 2.1 当存储层不命中后 即时返回空对象 也将其缓存起来 同时设置一个过期时间 之后再访问
```
布隆过滤
```
请求 id
  │
  ▼
[布隆过滤器] ── 判定不存在 ──→ 直接返回（拦截！）
  │
  ▼ 判定可能存在
[缓存] → [DB]
// 初始化：把所有合法 id 放入布隆过滤器
BloomFilter<Long> bloomFilter = BloomFilter.create(
    Funnels.longFunnel(), 1000000, 0.01);   // 100万数据，1% 误判率
for (Long id : allValidIds) {
    bloomFilter.put(id);
}

// 查询前先判断
if (!bloomFilter.mightContain(id)) {
    return null;   // 一定不存在，直接拦截
}

```


---
> **缓存击穿**

```java
// 什么是【缓存击穿】
  // 某一个热点 Key（Hot Key）在缓存中过期失效的瞬间，恰好有大量的并发请求访问该 Key

// 解决方案(互斥锁)
 // 利用 SETNX 加锁，只让一个线程查库回写，其他线程重试。优点是数据一致性好，缺点是性能有损耗。适用于对数据一致性要求高的场景（如库存、账户）。
 public User getUser(Long id) {
    String key = "user:" + id;
    User user = getFromCache(key);
    if (user != null) return user;

    // 缓存 miss → 抢锁
    String lockKey = "lock:user:" + id;
    if (tryLock(lockKey)) {              // 只有一个人拿到锁
        try {
            // 双重检查（防止等锁期间别人已经重建了缓存）
            user = getFromCache(key);
            if (user != null) return user;

            user = userMapper.selectById(id);   // 只有它查 DB
            redis.setex(key, 3600, JSON.toJSONString(user));
            return user;
        } finally {
            unlock(lockKey);
        }
    } else {
        // 没抢到锁 → 短暂 sleep 后重试读缓存
        Thread.sleep(50);
        return getUser(id);   // 递归重试
    }
}

```
---
> **缓存雪崩**

```java
// 什么是【缓存雪崩】
  // 大量 Key 同时过期 或 Redis 宕机

// 为什么会有大量的key同时过期 是不是都设置了相同的过期时间

// 在原有的过期时间基础上，增加一个随机值。
  // 实际过期时间 = 基础时间 + 随机时间 (0 ~ N分钟)

// 基础过期时间 60 分钟，随机浮动 0-10 分钟
long expireTime = 60 * 60 + new Random().nextInt(600); 
redisTemplate.set(key, value, expireTime, TimeUnit.SECONDS);

// 当缓存真的失效了，也要控制打入数据库的流量，不能让数据库死掉。
   // 1.限流
   // 2.服务降级 (Fallback) 牺牲部分用户体验

```
---

#### 问题8:如何保证数据库 缓存 一致性问题
```java
策略	做法	问题
① 先更缓存，再更 DB	先 set 缓存，再 update DB	缓存可能写入成功但 DB 失败 → 脏数据长期驻留
② 先更 DB，再更缓存	先 update DB，再 set 缓存	并发下缓存可能被"旧值覆盖新值"
③ 先删缓存，再更 DB	先 del 缓存，再 update DB	删完后、DB 更新前，别的请求把旧值重新加载进缓存
④ 先更 DB，再删缓存 ⭐	先 update DB，再 del 缓存	业界主流，问题最小（见下文）
```
> **什么是缓存一致性问题**

```java
// 如果先更新缓存 则可能面临持久层更新失败 产生缓存脏数据的问题

// 如果先更新数据库 我们要面对数据库更新成功到到缓存更新之前这个【期间】 缓存对外提供旧数据的问题
```

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j5d4KPelvD/img/b6861991-fd1b-4f47-b5bd-398b2cbe9c64.png)

---
> **方案1:借助消息中间件**

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j5d4KPelvD/img/542fa8e1-b9c8-49dc-a47e-b10382affb67.png)

---
> **方案2:监听binLog日志**

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j5d4KPelvD/img/125d2b18-53b1-44e5-b747-c62aa3819690.png)

---
