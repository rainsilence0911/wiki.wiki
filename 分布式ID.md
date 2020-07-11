以身份证为例

110 101 19840406 0022
| 内容 | Description | 映射到分布式系统中的位置 |
|  ----  | ----  | ---- |
| 110三位 | 省或者直辖市编号(全局唯一) | server id
| 101三位 | 区号(省内唯一，即局部唯一) | thread id
| 生日8位 | 不唯一                    | 时间戳或者日期
| 递增4位 | 生日内递增                | 递增项

一言以蔽之： 分布式id需要全局唯一，局部唯一，按情况保持递增


# 业界解决方案
1. 基于uuid
2. 基于db数据库多种模式(自增主键，segment)
3. 基于redis
4. 基于zookeeper, etcd
5. 基于snowflake
6. 美团leaf (db-segment zk+snowflake)
7. 百度-uid-generator

## 基于uuid实现分布式ID
长度128bit，32个16进制字符，占用存储空间多，且生成的id是无序的。对于innodb这种聚集主键类型的的引擎来说，数据会按照主键进行排序。由于uuid的无序性，innodb会产生巨大的io压力。因为innodb是用b+树来实现的，无序容易造成过度分裂。此时不适合使用uuid作为物理主键。可以作为逻辑主键，物理主键依然使用自增ID

### 组成部分
包括网卡mac地址，名字空间（国家-地区），时间戳，随机或伪随机数，时序等元素

### 优点：性能非常高，本地生成没有网络延迟

### 缺点：
#### 不易于存储。
uuid太长，16字节128位。通常以32长度的字符串表示，很多场景不适用
#### 信息不安全
基于mac地址的uuid算法会造成mac地址泄露。这个漏洞曾经被用于寻找梅丽莎病毒的制作者位置
#### 很多场景不适用
在特定环境会出现问题，比如作为db主键的时候

### 测试用例
``` java
public static String generateUID() {
    return UUID.randomUUID().toString().replace("-", "");
}
private static int THREADS = 100;
private ExecutorService executorService = Executors.newCachedExecutorService();

public static void main(String args[]) {
    Map<String, String> idMap = new ConcurrentHashMap<>();
    CountDownLatch latch = new CountDownLatch(THREADS);
    for (int i = 0; i < THREADS; i++) {
        executorService.execute(() -> {
            
            
            String id = generateUID();
            idMap.put(id, "1");
            latch.countDown();
        });
    }
    latch.await();
    executorService.shutdown();
    executorService.awaitTermination(60, TimeUnit.SECONDS);
    System.out.println(idMap);
}
```

## 基于DB的自增主键方案(绝对不要用)
### 实现原理
基于mysql，最简单的方案是基于auto_increment来生成全局唯一递增Id。但是高并发场景下，数据库压力大，存在单点宕机风险


### 优点
实现简单，基于数据库底层机制

### 缺点
高并发场景下，数据库压力大，存在单点宕机风险

``` sql
CREATE TABLE `seq_id` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT
    `value` varchar(1) DEFAULT NULL
    PRIMARY KEY (`id`)
) ENGINE=MyISAM AUTO_INCREMENT=821 DEFAULT CHARSET=utf-8;
```

## 基于DB号段的方案
### 实现原理
每次向db申请一个号段，加载到内存中，然后以自增的方式来生成id。这个号段用完后，再次向db申请号段。这样对db的压力就减轻了很多，同时内存中直接生成id。对数据库申请新号段，对max_id做一次update操作update max_id=max_id+step。update成功则代表新号段获取成功。新号段的范围是(max_id, max_id + step]

多台机器申请号段，并发不大，用乐观锁。

### 优点
利用了缓存，减轻了DB的压力，性能提升

### 缺点
依然存在高并发场景下DB的性能瓶颈，ID最大值的限制

``` sql
CREATE TABLE `id_generator` (
    `id` int(10) NOT NULL AUTO_INCREMENT,
    `max_id` bigint(20) NOT NULL COMMENT `当前最大ID`,
    `step` bigint(20) NOT NULL COMMENT `号段步长`,
    `biz_code` varchar(16) DEFAULT NULL COMMENT `业务编码`,
    PRIMARY KEY (`id`),
    UNIQUE KEY `biz_code`(`biz_code`) USING BTREE
) ENGINE=INNODB AUTO_INCREMENT=2 DEFAULT CHARSET=utf-8;
```

## 基于redis实现分布式ID

### 实现原理
因为redis是单线程的，所以天然没有资源争用问题，可以采用incr命令，实现id原子式自增。但是redis有数据备份RDB，会存在漏掉数据的可能，所以理论上存在已经用掉的id被再次使用的可能。

### 突破单点的步骤
1. 布置一个redis集群，每台redis用AOF方式持久化，并将其分布到一个散列环。
2. 业务code, biz_code后增加散列。每次请求先进行hash，hash到散列环的任意一台机器调用redis.

#### 存在的问题
由于redis的持久化回复是异步的。单点故障后，顶上来的slave redis可能会重复用到之前已经发出去的号，所以解决方法有两个，一个是改redis源码。让其异步变同步。另外一个方法是用之前取号段的方法。机器拿到号段，挂一个中间件(zookeeper)。每次发一个号就往zookeeper里查一条数据。能插进去就算成功发号。每次宕机回复的时候从zookeeper里面拿最新的号。究竟是先写zk还是先给用户？应该是先写zk。因为可以容忍不连续。

## 基于snowflake
就是一开始所讲的。

## 基于zookeeper
### 原理
利用zookeeper中顺序节点的特性，制作分布式序列号生成器。