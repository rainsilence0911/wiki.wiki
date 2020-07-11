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

## uuid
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
