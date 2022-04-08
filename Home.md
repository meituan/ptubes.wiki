Ptubes是一款基于PITR（Point In Time Recovery）方式实现的数据库灾备产品，提供了数据库变更日志安全备份、高效分发等功能，可用于包括数据备份、数据回放、数据中心多活等场景。

1. 变更备份

Ptubes支持MySQL到MySQL之间的数据实时备份，适用于SET化、数据异地灾备、本地数据灾备、查询与报表分流、实时数据仓库等多种业务场景。

2. 日志分发

Ptubes将数据库变更数据分发到下游的服务，用户根据自己的需求定制消费逻辑，适用于缓存更新策略、业务异步解耦、异构数据源的数据实时同步和复杂ETL的数据实时同步等多种业务场景。
![架构图](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/architecture.png)
|模块名称|功能介绍|
|:-------|:-------|
|Reader模块|1.负责从Reader拉取binlog，并实现与Reader的负载均衡。<br>2.管理分片资源，并管理每个任务的存储点。<br>3.独立的SDK模块，可以提供给业务方使用。|
|SDK模块|1.实现了MySQL Replication协议，伪装为一个MySQL Slaver，拉取MySQL的binlog。<br>2.管理表结构（下面称为：Schema），根据Schema结构，将binlog解析并缓存起来（支持磁盘和内存两种缓存模式）。<br>3.管理与SDK的链接，并根据SDK的订阅位点，将指定位点的binlog发送给SDK（默认使用ProtoBuf编码发送binlog数据）。<br>4.一个Reader服务可以容纳多个Reader任务，一个Reader任务关联一个数据库集群。|