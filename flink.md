# Flink

## 架构

Flink集群由JobManager和TaskManager组成：
* **JobManager**：负责作业调度、协调Checkpoint、故障恢复。内部包含ResourceManager（管理Task Slot）、Dispatcher（接收作业提交）和JobMaster（每个作业一个，管理该作业的执行）。
* **TaskManager**：真正执行任务的Worker进程，资源以**Task Slot**为单位划分，一个Slot可以运行一条完整的pipeline（Slot共享）。

作业提交后，代码被转换为 StreamGraph → JobGraph（算子链合并）→ ExecutionGraph（按并行度展开）→ 物理执行图。

**SubTask与Slot分配**

![Flink Slot分配](flink_slot.svg)

每个Task按照并行度拆分成多个SubTask，SubTask分配到Slot的原则：
* 同一个Task按照并行度拆分出来的SubTask，不会分配到同一个Slot。
* 同一个Slot只能分配给一个SlotSharingGroup。
* 不同Task的SubTask，如果SlotSharingGroup相同，可以分配到同一个Slot。

所以一个作业需要的Slot数量 = 各SlotSharingGroup中最大并行度之和。上图中group1最大并行度为3，group2最大并行度为3，共需要6个Slot。

**算子链（Operator Chain）**：并行度相同、one-to-one连接的算子会被合并到同一个Task中执行，减少线程切换和序列化开销。

## 时间语义与Watermark

* **Processing Time**：算子所在机器的系统时间，延迟低但结果不确定。
* **Event Time**：事件自身携带的时间，结果可重现，需要配合Watermark使用。

**Watermark**表示“小于等于该时间戳的事件已经全部到达”，用于触发窗口计算。常用的乱序Watermark：

```java
WatermarkStrategy
    .<Order>forBoundedOutOfOrderness(Duration.ofSeconds(5))
    .withTimestampAssigner((order, ts) -> order.getEventTime());
```

多个上游并行度时，下游算子的Watermark取所有输入中的**最小值**。如果某个分区长时间没有数据，会拖住整体Watermark，可以通过`withIdleness`标记空闲源。

迟到数据的处理方式：
* `allowedLateness`：窗口触发后继续保留一段时间，迟到数据到来时再次触发计算。
* `sideOutputLateData`：超过允许迟到时间的数据输出到侧输出流单独处理。

## 窗口

![Flink窗口对比](flink_window.svg)

| 窗口 | 大小 | 是否重叠 | 触发时机 | 典型场景 |
|---|---|---|---|---|
| 滚动窗口 Tumbling | 固定 | 不重叠 | 到达窗口结束时间 | 每分钟成交量、每小时PV |
| 滑动窗口 Sliding | 固定 | 重叠 | 每滑动一个步长触发一次 | 每1分钟统计最近5分钟均价 |
| 会话窗口 Session | 不固定 | 不重叠 | 超过gap没有新数据 | 用户访问会话、连续交易行为 |
| 全局窗口 Global | 无限 | — | 默认不触发，靠自定义Trigger | 每攒够N条计算一次 |

* **滚动窗口（Tumbling）**：固定大小、首尾相接、不重叠，每条数据只属于一个窗口，适合按固定周期出报表。
* **滑动窗口（Sliding）**：固定大小、按步长滑动，窗口互相重叠，一条数据属于`size/slide`个窗口，计算量和状态量都比滚动窗口大。滚动窗口就是`slide = size`的滑动窗口。
* **会话窗口（Session）**：按不活跃间隔（gap）切分，两条数据间隔小于gap就归入同一个会话，窗口长度不固定。实现上每条数据先生成一个小窗口，再把相邻的窗口合并。
* **全局窗口（Global）**：同一个key的所有数据进入一个永不结束的窗口，默认永不触发，必须自定义Trigger，否则状态会一直增长。`countWindow`就是基于全局窗口实现的。

```java
// 滚动窗口
.window(TumblingEventTimeWindows.of(Time.minutes(4)))
// 滑动窗口
.window(SlidingEventTimeWindows.of(Time.minutes(4), Time.minutes(2)))
// 会话窗口
.window(EventTimeSessionWindows.withGap(Time.minutes(2)))
// 全局窗口：每3条触发一次，等价于countWindow(3)
.window(GlobalWindows.create())
.trigger(PurgingTrigger.of(CountTrigger.of(3)))
```

窗口函数：`ReduceFunction`/`AggregateFunction`是增量聚合，内存占用小；`ProcessWindowFunction`会缓存窗口内全部数据，但可以拿到窗口上下文，两者可以组合使用。

## 状态

* **Keyed State**：按key隔离，只能用在KeyedStream上，包括ValueState、ListState、MapState、ReducingState、AggregatingState。
* **Operator State**：与算子并行实例绑定，如Kafka Source记录的分区offset；Broadcast State是其中一种特殊形式。

**State Backend**：
* `HashMapStateBackend`：状态存放在TaskManager堆内存，读写快，受内存限制。
* `EmbeddedRocksDBStateBackend`：状态存放在本地RocksDB，支持超大状态和增量Checkpoint，读写需要序列化。

状态可以设置TTL，避免无限增长：

```java
StateTtlConfig ttlConfig = StateTtlConfig
    .newBuilder(Time.hours(1))
    .setUpdateType(StateTtlConfig.UpdateType.OnCreateAndWrite)
    .build();
```

## Checkpoint与容错

Flink基于**Chandy-Lamport分布式快照**算法实现Checkpoint：
1. JobManager的CheckpointCoordinator向所有Source注入**Barrier**。
2. Barrier随数据流向下游流动，算子收到所有输入通道的Barrier后（**Barrier对齐**），对自身状态做快照，再把Barrier发往下游。
3. 所有Sink确认后，该Checkpoint完成。

**对齐与非对齐**：Barrier对齐时，先到Barrier的通道会被阻塞，反压严重时Checkpoint会很慢；Unaligned Checkpoint把在途数据一起存进快照，不需要等待对齐，代价是快照更大。

**Checkpoint与Savepoint**：Checkpoint由Flink自动触发，用于故障恢复；Savepoint由用户手动触发，用于版本升级、修改并行度、迁移集群。

## Exactly-Once

Flink内部状态通过Checkpoint保证Exactly-Once，端到端Exactly-Once还需要Source和Sink配合：
* **Source**：可重放，如Kafka，offset保存在状态中。
* **Sink**：幂等写入，或者支持**两阶段提交（TwoPhaseCommitSinkFunction）**。

以Kafka Sink为例的两阶段提交：
1. 每个Checkpoint周期开启一个Kafka事务，数据写入事务中（pre-commit）。
2. 收到Barrier时flush并预提交。
3. Checkpoint完成后，JobManager通知所有算子，Sink提交事务（commit）。
4. 如果失败，从上一个Checkpoint恢复并回滚未提交的事务。

下游消费者需要设置`isolation.level=read_committed`，否则会读到未提交的数据。

## 反压

Flink基于**Credit的流控**：下游向上游反馈可用buffer数量（credit），上游只在有credit时发送数据。下游处理慢时，buffer逐级填满，压力一直传递到Source，Source降低读取速度。

排查方法：在Web UI查看各算子的Backpressured/Busy比例，找到第一个Busy很高的算子就是瓶颈。常见原因有数据倾斜、外部系统调用慢、GC频繁、状态过大等。

## 数据倾斜

* **keyBy前倾斜**：上游分区不均，可以使用`rebalance`重新分配。
* **keyBy后倾斜**：热点key，可以采用**两阶段聚合**：先给key加随机前缀做局部聚合，再去掉前缀做全局聚合。
* **窗口聚合倾斜**：开启MiniBatch和Local-Global聚合（Flink SQL）。
