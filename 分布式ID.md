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