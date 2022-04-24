Ptubes是一款基于PITR（Point In Time Recovery）方式实现的数据库灾备产品，可用于将整个数据库还原到特定的时间点，帮助使用者提升数据库的可靠性和安全性。

Ptubes提供了数据库变更事件安全备份、高效分发等功能，可广泛应用于数据备份、数据恢复、数据回放、事件驱动、数据库多活等场景。

1. 变更备份

Ptubes支持MySQL到MySQL之间的数据实时备份，适用于SET化、数据异地灾备、本地数据灾备、查询与报表分流、实时数据仓库等多种业务场景。

2. 日志分发

Ptubes将数据库变更数据分发到下游的服务，用户根据自己的需求定制消费逻辑，适用于缓存更新策略、业务异步解耦、异构数据源的数据实时同步和复杂ETL的数据实时同步等多种业务场景。
![架构图](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/architecture.png)
|模块名称|功能介绍|
|:-------|:-------|
|Reader模块|1.负责从Reader拉取binlog，并实现与Reader的负载均衡。<br>2.管理分片资源，并管理每个任务的存储点。<br>3.独立的SDK模块，可以提供给业务方使用。|
|SDK模块|1.实现了MySQL Replication协议，伪装为一个MySQL Slaver，拉取MySQL的binlog。<br>2.管理表结构（下面称为：Schema），根据Schema结构，将binlog解析并缓存起来（支持磁盘和内存两种缓存模式）。<br>3.管理与SDK的链接，并根据SDK的订阅位点，将指定位点的binlog发送给SDK（默认使用ProtoBuf编码发送binlog数据）。<br>4.一个Reader服务可以容纳多个Reader任务，一个Reader任务关联一个数据库集群。|

## Ptubes支持场景
Ptubes支持的场景比较多，主要是围绕着日志分发、变更备份和数据中心多三大模块展开。

1.异地多活<br>
![1](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/changjing1.png)<br>
为避免可用区级别的故障导致服务不可用，现在部分业务已经构建了异地灾备中心以提高服务可用性。灾备中心和业务中心的数据通过Ptubes实现实时同步，用以保障数据一致性。当业务中心故障时，业务方可以直接将业务流量切换至灾备中心，快速恢复服务。
这种模式在外卖、配送和金融等系统中均已大规模使用，其中Ptubes是实现异地多活的基础。<br>

2.日志分发到缓存<br>
![2](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/changjing2.png)<br>
大部分业务为提高访问速度，提升业务读并发，都会在业务架构中引入缓存层，让业务所有读请求全部路由到缓存层，通过缓存的内存读取机制来提升业务读取性能。这时候就会涉及更新数据库数据，然后在更新缓存数据，这两步，而使用Ptubes后，业务可以就关注写操作，缓存的同步就直接交给Ptubes来完成。Ptubes可以实现轻量级的缓存更新策略。<br>

3.变更实时备份到归档服务<br>
![3](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/changjing3.png)<br>
为了避免MySQL集群容量不足的问题，有些业务会将一些不经常访问的数据归档到一些适合归档的存储介质上，MySQL集群只保留部分数据。借助Ptubes的实时同步功能，业务方可以很轻松的将数据实时归档到归档数据库中，同时再配置合适的清理，整体上就满足了业务需求。<br>

4.数据实时分析<br>
![4](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/changjing4.png)<br>
Ptubes提供的数据订阅功能，可以在不影响线上业务的情况下，帮助下游使用方获取实时增量数据，帮助业务实时数据。<br>

5.变更实时备份到异构数据源<br>
![5](https://raw.githubusercontent.com/wiki/meituan/ptubes/images/changjing5.png)<br>
Ptubes提供异构数据源的写入能力，可以将MySQL的变更实时同步到异构数据源中，帮忙产品/运营等同学实时查看数据。
