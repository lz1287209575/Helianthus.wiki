# 消息队列

本文档详细介绍 Helianthus 的消息队列系统设计，包括架构、特性和使用方法。

## 🏗️ 系统架构

Helianthus 消息队列系统采用分布式架构，支持高可用、高并发的消息处理。

```
┌─────────────────────────────────────────────────────────────┐
│                    消息队列系统架构                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Producer  │  │   Router    │  │   Consumer  │        │
│  │   生产者     │  │   路由器     │  │   消费者     │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│                        集群管理层                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Shard 1   │  │   Shard 2   │  │   Shard N   │        │
│  │  Leader     │  │  Leader     │  │  Leader     │        │
│  │  Follower   │  │  Follower   │  │  Follower   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│                        存储层                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   WAL       │  │   Index     │  │   Cache     │        │
│  │   日志      │  │   索引      │  │   缓存      │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 🔧 核心特性

### 1. 高性能设计
- **异步处理**: 基于事件驱动的异步消息处理
- **内存优化**: 零拷贝技术，减少内存分配
- **批量操作**: 支持消息批量发送和消费
- **连接池**: 高效的连接管理和复用

### 2. 可靠性保证
- **消息确认**: ACK机制确保消息可靠传递
- **重传机制**: 自动重传失败的消息
- **死信队列**: 处理失败消息的专门队列
- **事务支持**: 支持分布式事务操作

### 3. 集群支持
- **一致性哈希**: 基于虚拟节点的分片策略
- **故障转移**: 自动Leader选举和故障恢复
- **负载均衡**: 智能消息路由和负载分配
- **水平扩展**: 支持动态添加和移除节点

## 📊 指标系统

### 基础指标
- **队列长度**: 当前队列中的消息数量
- **累计计数**: 发送/接收/确认/重试/死信消息总数
- **队列状态**: 队列的健康状态和可用性

### 速率指标
- **入队速率**: 消息进入队列的速率
- **出队速率**: 消息被消费的速率
- **滑动窗口**: 基于可配置时间窗口的速率计算

### 时延指标
- **处理时延**: P50/P95时延统计
- **样本容量**: 可配置的时延样本数量
- **实时监控**: 时延趋势和异常检测

## ⚙️ 配置参数

### 全局配置

```cpp
auto Queue = std::make_unique<Helianthus::MessageQueue::MessageQueue>();
Queue->Initialize();

// 指标配置
Queue->SetGlobalConfig("metrics.interval.ms", "2000");        // 指标输出间隔（毫秒）
Queue->SetGlobalConfig("metrics.window.ms", "60000");         // 滑动窗口（毫秒）
Queue->SetGlobalConfig("metrics.latency.capacity", "1024");  // 时延样本容量

// 集群配置
Queue->SetGlobalConfig("cluster.shards", "4");               // 分片数量
Queue->SetGlobalConfig("cluster.shard.vnodes", "150");       // 每个分片的虚拟节点数
Queue->SetGlobalConfig("cluster.heartbeat.flap.prob", "0.1"); // 心跳波动概率
```

### 队列配置

```cpp
// 创建队列
Queue->CreateQueue("game_events", {
    .maxSize = 10000,           // 最大队列长度
    .ttl = 3600,                // 消息生存时间（秒）
    .priority = 1,              // 队列优先级
    .persistent = true,         // 是否持久化
    .maxRetries = 3             // 最大重试次数
});
```

## 🚀 使用方法

### 1. 基本操作

```cpp
// 发送消息
Helianthus::MessageQueue::Message msg;
msg.body = "Hello World";
msg.priority = 1;
msg.partition_key = "user_123";

Queue->SendMessage("game_events", msg);

// 消费消息
Queue->ConsumeMessage("game_events", [](const auto& msg) {
    std::cout << "收到消息: " << msg.body << std::endl;
    return true; // 返回true表示确认消息
});
```

### 2. 批量操作

```cpp
// 批量发送
std::vector<Helianthus::MessageQueue::Message> messages;
for (int i = 0; i < 100; ++i) {
    Helianthus::MessageQueue::Message msg;
    msg.body = "Message " + std::to_string(i);
    messages.push_back(msg);
}

Queue->SendMessages("game_events", messages);

// 批量消费
Queue->ConsumeMessages("game_events", 10, [](const auto& batch) {
    for (const auto& msg : batch) {
        ProcessMessage(msg);
    }
    return true;
});
```

### 3. 事务操作

```cpp
// 开始事务
auto transaction = Queue->BeginTransaction();

try {
    // 在事务中发送消息
    transaction->SendMessage("queue1", msg1);
    transaction->SendMessage("queue2", msg2);
    
    // 提交事务
    transaction->Commit();
} catch (...) {
    // 回滚事务
    transaction->Rollback();
}
```

## 🔄 集群管理

### 分片状态查询

```cpp
// 获取集群分片状态
std::vector<ShardInfo> ShardStatuses;
Queue->GetClusterShardStatuses(ShardStatuses);

for (const auto& Shard : ShardStatuses) {
    std::cout << "分片 " << Shard.id 
              << " Leader: " << Shard.leader
              << " 健康Follower: " << Shard.healthyFollowers.size()
              << std::endl;
}
```

### 故障转移回调

```cpp
// Leader变更回调
Queue->SetLeaderChangeHandler([](ShardId Shard, 
                                 const std::string& OldLeader, 
                                 const std::string& NewLeader) {
    std::cout << "分片 " << Shard << " Leader从 " 
              << OldLeader << " 变更为 " << NewLeader << std::endl;
});

// 故障转移回调
Queue->SetFailoverHandler([](ShardId Shard, 
                             const std::string& FailedLeader, 
                             const std::string& TakeoverNode) {
    std::cout << "分片 " << Shard << " 从 " 
              << FailedLeader << " 故障转移到 " << TakeoverNode << std::endl;
});
```

## 📈 性能优化

### 1. 连接优化
- **连接池**: 复用连接，减少连接开销
- **批量操作**: 减少网络往返次数
- **压缩**: 支持消息压缩，减少传输数据量

### 2. 内存优化
- **对象池**: 复用消息对象，减少内存分配
- **零拷贝**: 避免不必要的数据拷贝
- **缓存策略**: 智能缓存热点数据

### 3. 并发优化
- **无锁设计**: 关键路径使用无锁数据结构
- **工作线程池**: 异步处理消息，提高并发能力
- **分区策略**: 减少锁竞争，提高并行度

## 🔍 监控和调试

### 指标查询

```cpp
// 查询单队列指标
Helianthus::MessageQueue::QueueMetrics metrics;
Queue->GetQueueMetrics("game_events", metrics);

std::cout << "队列长度: " << metrics.queueLength << std::endl;
std::cout << "入队速率: " << metrics.enqueueRate << " msg/s" << std::endl;
std::cout << "出队速率: " << metrics.dequeueRate << " msg/s" << std::endl;
std::cout << "P95时延: " << metrics.p95Latency << " ms" << std::endl;
```

### 日志配置

```cpp
// 设置日志级别
Queue->SetGlobalConfig("logging.level", "INFO");
Queue->SetGlobalConfig("logging.file", "/var/log/helianthus_mq.log");

// 结构化日志输出
Queue->SetGlobalConfig("logging.format", "json");
```

## 🚨 故障排除

### 常见问题

1. **消息丢失**
   - 检查ACK机制是否启用
   - 验证重传配置
   - 检查网络连接稳定性

2. **性能下降**
   - 监控队列长度和时延
   - 检查分片负载分布
   - 优化批量操作大小

3. **集群不稳定**
   - 检查心跳配置
   - 验证网络延迟
   - 监控Leader选举过程

### 调试工具

```cpp
// 启用调试模式
Queue->SetGlobalConfig("debug.enabled", "true");
Queue->SetGlobalConfig("debug.trace", "true");

// 获取详细状态信息
auto status = Queue->GetDetailedStatus();
std::cout << "详细状态: " << status << std::endl;
```

---

*消息队列文档 - 深入了解 Helianthus 的高性能消息处理系统*
