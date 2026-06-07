1. 当用户在 12306 网站注册新账号或添加乘车人时，系统需验证用户提交信息的真实性和准确性。如何有效预防用户提交虚假信息，保障系统购票的安全？
2. 12306 的大规模用户和乘车人数据如何选择分库分表？选择哪个字段作为分片键？如何在老业务上平滑上线分库分表？出现问题如何快速回滚？
3. 系统支持会员使用用户名、手机号以及邮箱等多种方式进行登录。由于登录时无法确定用户的分片键，造成的“读请求扩散”问题如何解决？
4. 在高并发的会员注册场景下，绝对会出现缓存穿透问题。网上鼓吹的对不存在 Key 进行缓存值设为 Null，以及布隆过滤器等都存在漏洞，如何解决？
5. 存在较多的敏感信息，比如会员或者乘车人的姓名、手机号、邮箱、证件号码以及住址，如何防止数据库被攻击时造成的敏感信息泄露？

再以购票服务为例，当用户购买两个乘车人的高铁一等座票且没有选座时，座位的分配逻辑如下：

1. 首先检查当前列车的一等座余票是否足够。如果余票不足，直接向客户端返回购票请求失败的响应；
2. 获取所有车厢中有两个座位余票的车厢，并对这些车厢进行遍历，按照下述流程执行；
3. 首先检查所有车厢中是否存在一等座车票的相邻座位。如果所有车厢中都没有相邻座位，进入下一步逻辑；
4. 接着检查是否有车厢中包含两个不相邻的一等座座位？因为同车厢两座位相邻座位没有的话，就退而找同车厢不相邻座位；
5. 如果以上逻辑都无法满足，那么最后选择分配不同车厢的不相邻座位。这种情况下，由于已经确认一等座的余票充足，因此一定能够成功完成购票；
6. 通过以上步骤，购票系统能够在高铁一等座票余票充足的情况下，合理地分配座位，确保乘车人出行时有良好的座位体验。同时，如果余票不足，系统会优先满足乘车人顺利购票的需求。


# 服务列表

如果你想以小成本启动前后端系统，前端项目参考另一篇文档，后端项目仅启动 `aggregation-service` 和 `gateway-service` 服务即可。

**Q：aggregation-service 服务是做什么的？**

**A：** 为了减少大家本地启动内存压力以及服务器部署压力，将订单、支付、用户以及购票系统进行了聚合，启动一个服务即可享受 12306 购票系统全部功能。

如果你是想跑微服务全流程，需依次启动 `pay-service`、`order-service`、`ticket-service`、`user-service` 以及 `gateway-service` 等服务。

#前端启动
yarn serve
```
.
├── aggregation-service  || -- # 聚合服务
├── gateway-service  || -- # 网关服务
├── order-service  || -- # 订单服务
├── pay-service  || -- # 支付服务
├── ticket-service  || -- # 购票服务
└── user-service  || -- # 用户服务
```

```
ticket-service/
├── TicketServiceApplication.java          ← 启动类
├── controller/                            ← 4个对外API控制器
│   ├── TicketController.java              ← 核心：查票/购票/取消/退款/支付查询
│   ├── TempSeatController.java            ← 临时座位管理
│   ├── RegionStationController.java       ← 地区车站查询
│   └── TrainStationController.java        ← 列车车站查询
├── service/                               ← 业务逻辑层
│   ├── TicketService.java                 ← 车票服务接口
│   ├── SeatService.java                   ← 座位服务接口（锁座/解锁/余票）
│   ├── CarriageService.java               ← 车厢服务
│   ├── RegionStationService.java          ← 地区车站服务
│   ├── TrainStationService.java           ← 列车车站服务
│   ├── impl/                              ← 5个实现类
│   │   └── TicketServiceImpl.java         ← ⭐核心实现 (690行)
│   ├── cache/
│   │   └── SeatMarginCacheLoader.java     ← 座位余量缓存加载
│   └── handler/ticket/                    ← 购票处理链（策略模式+责任链）
│       ├── base/                          ← 8个基础抽象类（模板方法模式）
│       │   ├── AbstractTrainPurchaseTicketTemplate.java
│       │   ├── BitMapCheckSeat.java / BitMapCheckSeatStatusFactory.java
│       │   └── TrainBusiness/First/SecondCheckSeat.java
│       ├── filter/                        ← 过滤器责任链
│       │   ├── query/    (4个：参数校验、数据校验等)
│       │   ├── purchase/ (5个：参数必填、库存检查、重复购买等)
│       │   └── refund/   (2个)
│       ├── select/                        ← 座位选择策略
│       │   ├── TrainSeatTypeSelector.java ← 按列车类型选择购票Handler
│       │   └── SeatSelection.java         ← 邻座/同车厢选座算法
│       ├── tokenbucket/                   ← 令牌桶限流
│       │   └── TicketAvailabilityTokenBucket.java
│       └── TrainBusiness/First/SecondClassPurchaseTicketHandler.java ← 3个座位等级购票Handler
├── dao/                                   ← 数据访问层
│   ├── entity/ (9个DO实体)
│   │   ├── TrainDO / TrainStationDO / TrainStationRelationDO
│   │   ├── TrainStationPriceDO / SeatDO / CarriageDO
│   │   ├── TicketDO / StationDO / RegionDO
│   └── mapper/ (9个Mapper接口)
├── dto/                                   ← 数据传输对象
│   ├── domain/ (9个)  req/ (6个)  resp/ (7个)
├── remote/                                ← 远程调用（Feign）
│   ├── TicketOrderRemoteService.java      ← → order-service
│   ├── PayRemoteService.java              ← → pay-service
│   ├── UserRemoteService.java             ← → user-service
│   └── dto/ (8个远程调用DTO)
├── mq/                                    ← RocketMQ 消息
│   ├── consumer/
│   │   ├── PayResultCallbackTicketConsumer.java    ← 支付回调→改座位状态
│   │   ├── DelayCloseOrderConsumer.java           ← 延迟关闭订单
│   │   └── CanalCommonSyncBinlogConsumer.java     ← Canal binlog同步
│   └── event/ (3个事件类)
├── job/                                   ← XXL-JOB 定时任务
│   ├── TrainStationDetailJobHandler.java  ← 站点详情缓存初始化(@Deprecated)
│   ├── TrainStationJobHandler.java        ← 列车车站数据预热
│   ├── RegionTrainStationJobHandler.java  ← 地区-列车-车站映射预热
│   ├── TrainStationRemainingTicketJobHandler.java ← 余票数据预热
│   └── base/ (公共模板)
├── canal/                                 ← Canal 数据变更监听
│   ├── OrderCloseCacheAndTokenUpdateHandler.java  ← 订单关闭→回滚余票+令牌
│   └── TicketAvailabilityCacheUpdateHandler.java  ← 余票缓存更新
├── toolkit/                               ← 7个工具类
│   ├── SeatNumberUtil / ChooseSeatUtil / StationCalculateUtil
│   ├── DateUtil / TimeStringComparator / ...
├── common/
│   ├── enums/ (10个枚举：座位类型、车票状态、车辆类型等)
│   └── constant/ (3个常量类)
└── config/
    └── Hippo4jThreadPoolConfiguration.java ← 动态线程池配置

```