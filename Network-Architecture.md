# 网络架构

本文档详细介绍 Helianthus 游戏服务器的网络层架构设计，包括协议支持、连接管理和性能优化。

## 🏗️ 网络架构概览

Helianthus 网络层采用分层设计，支持多种协议和高并发连接。

```
┌─────────────────────────────────────────────────────────────┐
│                    网络架构层次                              │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  应用层     │  │   协议层     │  │   传输层     │        │
│  │  (应用协议) │  │  (编解码)    │  │  (TCP/UDP)  │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  会话层     │  │   连接层     │  │   事件层     │        │
│  │  (会话管理) │  │  (连接池)    │  │  (事件驱动)  │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  安全层     │  │   监控层     │  │   配置层     │        │
│  │  (TLS/SSL) │  │  (性能监控)  │  │  (网络配置)  │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## 🔧 核心特性

### 1. 多协议支持
- **TCP**: 可靠的有序传输，适合游戏逻辑
- **UDP**: 低延迟传输，适合实时数据
- **WebSocket**: 基于HTTP的实时通信
- **自定义协议**: 二进制协议，高效序列化

### 2. 高性能设计
- **异步IO**: 基于事件驱动的异步处理
- **连接池**: 智能连接复用和管理
- **零拷贝**: 减少数据拷贝，提高性能
- **内存池**: 高效的内存分配和回收

### 3. 可靠性保证
- **连接管理**: 自动连接建立和维护
- **心跳检测**: 定期健康检查
- **故障恢复**: 自动重连和故障转移
- **负载均衡**: 智能路由和负载分配

## 📡 协议支持

### TCP 协议

```cpp
// 创建TCP服务器
auto tcpServer = std::make_unique<Helianthus::Network::TCPServer>();
tcpServer->SetPort(8080);
tcpServer->SetMaxConnections(10000);

// 设置消息处理器
tcpServer->SetMessageHandler([](const auto& connection, const auto& message) {
    // 处理接收到的消息
    ProcessMessage(message);
    
    // 发送响应
    connection->Send("Response");
});

// 启动服务器
tcpServer->Start();
```

### UDP 协议

```cpp
// 创建UDP服务器
auto udpServer = std::make_unique<Helianthus::Network::UDPServer>();
udpServer->SetPort(8081);
udpServer->SetBufferSize(8192);

// 设置数据包处理器
udpServer->SetPacketHandler([](const auto& endpoint, const auto& data) {
    // 处理UDP数据包
    ProcessPacket(data);
    
    // 发送响应
    udpServer->SendTo(endpoint, "Response");
});

// 启动服务器
udpServer->Start();
```

### WebSocket 协议

```cpp
// 创建WebSocket服务器
auto wsServer = std::make_unique<Helianthus::Network::WebSocketServer>();
wsServer->SetPort(8082);
wsServer->SetPath("/ws");

// 设置连接处理器
wsServer->SetConnectionHandler([](const auto& connection) {
    std::cout << "新的WebSocket连接: " << connection->GetId() << std::endl;
});

// 设置消息处理器
wsServer->SetMessageHandler([](const auto& connection, const auto& message) {
    // 处理WebSocket消息
    ProcessWebSocketMessage(message);
    
    // 广播消息
    wsServer->Broadcast("Broadcast: " + message);
});

// 启动服务器
wsServer->Start();
```

## 🔌 连接管理

### 连接池配置

```cpp
// 配置连接池
Helianthus::Network::ConnectionPoolConfig config;
config.maxConnections = 1000;           // 最大连接数
config.initialConnections = 10;          // 初始连接数
config.maxIdleTime = 300;               // 最大空闲时间（秒）
config.connectionTimeout = 30;           // 连接超时（秒）
config.retryAttempts = 3;               // 重试次数
config.retryDelay = 1000;               // 重试延迟（毫秒）

auto connectionPool = std::make_unique<Helianthus::Network::ConnectionPool>(config);
```

### 连接生命周期管理

```cpp
// 获取连接
auto connection = connectionPool->GetConnection("server:8080");
if (connection) {
    try {
        // 使用连接发送数据
        connection->Send("Hello Server");
        
        // 接收响应
        auto response = connection->Receive();
        std::cout << "收到响应: " << response << std::endl;
        
        // 归还连接到池中
        connectionPool->ReturnConnection(connection);
    } catch (const std::exception& e) {
        // 处理错误，标记连接为不可用
        connectionPool->MarkConnectionAsUnhealthy(connection);
    }
}
```

### 连接健康检查

```cpp
// 设置健康检查回调
connectionPool->SetHealthCheckHandler([](const auto& connection) {
    try {
        // 发送心跳包
        connection->Send("PING");
        
        // 等待响应
        auto response = connection->Receive(1000); // 1秒超时
        return response == "PONG";
    } catch (...) {
        return false;
    }
});

// 启动定期健康检查
connectionPool->StartHealthCheck(30000); // 每30秒检查一次
```

## 📊 性能监控

### 网络指标

```cpp
// 获取网络统计信息
auto stats = networkManager->GetStatistics();

std::cout << "活跃连接数: " << stats.activeConnections << std::endl;
std::cout << "总连接数: " << stats.totalConnections << std::endl;
std::cout << "发送字节数: " << stats.bytesSent << std::endl;
std::cout << "接收字节数: " << stats.bytesReceived << std::endl;
std::cout << "连接错误数: " << stats.connectionErrors << std::endl;
std::cout << "平均延迟: " << stats.averageLatency << " ms" << std::endl;
```

### 性能分析

```cpp
// 启用性能分析
networkManager->EnableProfiling(true);

// 设置性能回调
networkManager->SetPerformanceCallback([](const auto& metrics) {
    std::cout << "网络性能指标:" << std::endl;
    std::cout << "  吞吐量: " << metrics.throughput << " MB/s" << std::endl;
    std::cout << "  P95延迟: " << metrics.p95Latency << " ms" << std::endl;
    std::cout << "  连接利用率: " << metrics.connectionUtilization << "%" << std::endl;
    std::cout << "  错误率: " << metrics.errorRate << "%" << std::endl;
});
```

## 🔒 安全特性

### TLS/SSL 支持

```cpp
// 配置TLS
Helianthus::Network::TLSConfig tlsConfig;
tlsConfig.certificateFile = "server.crt";
tlsConfig.privateKeyFile = "server.key";
tlsConfig.caFile = "ca.crt";
tlsConfig.verifyPeer = true;
tlsConfig.minTLSVersion = "TLSv1.2";

// 在服务器上启用TLS
tcpServer->EnableTLS(tlsConfig);
```

### 访问控制

```cpp
// 设置连接过滤器
tcpServer->SetConnectionFilter([](const auto& clientInfo) {
    // 检查IP白名单
    if (!IsIPAllowed(clientInfo.ipAddress)) {
        return false;
    }
    
    // 检查用户代理
    if (clientInfo.userAgent.find("GameClient") == std::string::npos) {
        return false;
    }
    
    return true;
});
```

## 🚀 高级特性

### 负载均衡

```cpp
// 配置负载均衡器
auto loadBalancer = std::make_unique<Helianthus::Network::LoadBalancer>();

// 添加后端服务器
loadBalancer->AddBackend("server1:8080", 1.0);  // 权重1.0
loadBalancer->AddBackend("server2:8080", 1.0);  // 权重1.0
loadBalancer->AddBackend("server3:8080", 2.0);  // 权重2.0

// 设置负载均衡策略
loadBalancer->SetStrategy(Helianthus::Network::LoadBalanceStrategy::WeightedRoundRobin);

// 获取下一个后端
auto backend = loadBalancer->GetNextBackend();
```

### 故障转移

```cpp
// 配置故障转移
auto failoverManager = std::make_unique<Helianthus::Network::FailoverManager>();

// 添加主备服务器
failoverManager->AddPrimary("primary:8080");
failoverManager->AddBackup("backup1:8080");
failoverManager->AddBackup("backup2:8080");

// 设置故障检测
failoverManager->SetHealthCheckInterval(5000);  // 5秒检查一次
failoverManager->SetFailoverThreshold(3);       // 3次失败后切换

// 获取当前可用服务器
auto server = failoverManager->GetAvailableServer();
```

### 消息路由

```cpp
// 配置消息路由器
auto messageRouter = std::make_unique<Helianthus::Network::MessageRouter>();

// 添加路由规则
messageRouter->AddRoute("game.*", "game-server:8080");
messageRouter->AddRoute("chat.*", "chat-server:8081");
messageRouter->AddRoute("auth.*", "auth-server:8082");

// 路由消息
auto target = messageRouter->RouteMessage("game.move");
// 返回: "game-server:8080"
```

## ⚙️ 配置参数

### 网络配置

```cpp
// 全局网络配置
Helianthus::Network::NetworkConfig config;
config.maxConnections = 10000;          // 最大连接数
config.connectionTimeout = 30000;        // 连接超时（毫秒）
config.readTimeout = 10000;             // 读取超时（毫秒）
config.writeTimeout = 10000;            // 写入超时（毫秒）
config.keepAlive = true;                // 启用保活
config.keepAliveInterval = 60000;       // 保活间隔（毫秒）
config.maxMessageSize = 1048576;        // 最大消息大小（字节）
config.enableCompression = true;        // 启用压缩
config.compressionLevel = 6;            // 压缩级别

networkManager->SetConfig(config);
```

### 性能调优

```cpp
// 性能调优参数
Helianthus::Network::PerformanceConfig perfConfig;
perfConfig.workerThreads = 8;           // 工作线程数
perfConfig.maxPendingConnections = 1000; // 最大待处理连接
perfConfig.bufferSize = 8192;           // 缓冲区大小
perfConfig.enableNagle = false;         // 禁用Nagle算法
perfConfig.enableReuseAddr = true;      // 启用地址重用
perfConfig.enableReusePort = true;      // 启用端口重用

networkManager->SetPerformanceConfig(perfConfig);
```

## 🔍 调试和故障排除

### 调试模式

```cpp
// 启用调试模式
networkManager->EnableDebugMode(true);

// 设置调试回调
networkManager->SetDebugCallback([](const auto& debugInfo) {
    std::cout << "[DEBUG] " << debugInfo.message << std::endl;
    if (debugInfo.level == Helianthus::Network::DebugLevel::Verbose) {
        std::cout << "  连接ID: " << debugInfo.connectionId << std::endl;
        std::cout << "  时间戳: " << debugInfo.timestamp << std::endl;
        std::cout << "  数据: " << debugInfo.data << std::endl;
    }
});
```

### 网络诊断

```cpp
// 网络诊断工具
auto networkDiagnostics = std::make_unique<Helianthus::Network::NetworkDiagnostics>();

// 检查网络连通性
auto connectivity = networkDiagnostics->CheckConnectivity("server:8080");
if (connectivity.isReachable) {
    std::cout << "服务器可达，延迟: " << connectivity.latency << " ms" << std::endl;
} else {
    std::cout << "服务器不可达: " << connectivity.errorMessage << std::endl;
}

// 网络性能测试
auto performance = networkDiagnostics->TestPerformance("server:8080", 1000);
std::cout << "平均延迟: " << performance.averageLatency << " ms" << std::endl;
std::cout << "P95延迟: " << performance.p95Latency << " ms" << std::endl;
std::cout << "吞吐量: " << performance.throughput << " MB/s" << std::endl;
```

---

*网络架构文档 - 深入了解 Helianthus 的高性能网络层设计*
