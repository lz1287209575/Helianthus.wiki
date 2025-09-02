# 安装指南

本文档提供 Helianthus 游戏服务器的详细安装和配置步骤。

## 📋 系统要求

### 最低要求
- **操作系统**: Linux (Ubuntu 18.04+ / CentOS 7+), macOS 10.15+, Windows 10+
- **编译器**: GCC 9+ / Clang 10+ / MSVC 2019+
- **内存**: 4GB RAM
- **磁盘**: 1GB 可用空间
- **网络**: 稳定的网络连接

### 推荐配置
- **操作系统**: Linux (Ubuntu 20.04+ / CentOS 8+), macOS 11+, Windows 11+
- **编译器**: GCC 11+ / Clang 13+ / MSVC 2022+
- **内存**: 8GB+ RAM
- **磁盘**: 5GB+ 可用空间 (SSD推荐)
- **网络**: 千兆网络连接

## 🚀 快速安装

### 1. 克隆项目

```bash
git clone https://github.com/lz1287209575/helianthus.git
cd helianthus
```

### 2. 安装 Bazel

#### Ubuntu/Debian
```bash
# 添加Bazel源
sudo apt install curl gnupg
curl -fsSL https://bazel.build/bazel-release.pub.gpg | gpg --dearmor > bazel.gpg
sudo mv bazel.gpg /etc/apt/trusted.gpg.d/
echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list

# 安装Bazel
sudo apt update && sudo apt install bazel
```

#### CentOS/RHEL
```bash
# 安装依赖
sudo yum install -y java-11-openjdk-devel

# 下载并安装Bazel
curl -Lo bazel https://github.com/bazelbuild/bazel/releases/download/6.0.0/bazel-6.0.0-linux-x86_64
chmod +x bazel
sudo mv bazel /usr/local/bin/
```

#### macOS
```bash
# 使用Homebrew安装
brew install bazel

# 或者手动安装
curl -Lo bazel https://github.com/bazelbuild/bazel/releases/download/6.0.0/bazel-6.0.0-darwin-x86_64
chmod +x bazel
sudo mv bazel /usr/local/bin/
```

#### Windows
1. 下载 [Bazel Windows安装包](https://github.com/bazelbuild/bazel/releases)
2. 运行安装程序
3. 将Bazel添加到PATH环境变量

### 3. 验证安装

```bash
# 检查Bazel版本
bazel --version

# 应该显示类似: bazel 6.0.0
```

## 🔧 详细安装步骤

### 1. 安装系统依赖

#### Ubuntu/Debian
```bash
sudo apt update
sudo apt install -y \
    build-essential \
    cmake \
    libssl-dev \
    libboost-all-dev \
    libevent-dev \
    libgoogle-glog-dev \
    libgflags-dev \
    libprotobuf-dev \
    protobuf-compiler \
    libgrpc++-dev \
    libgrpc-dev \
    protobuf-compiler-grpc \
    libsnappy-dev \
    libzstd-dev \
    liblz4-dev \
    libbz2-dev \
    liblua5.3-dev \
    python3-dev \
    nodejs \
    npm
```

#### CentOS/RHEL
```bash
sudo yum groupinstall -y "Development Tools"
sudo yum install -y \
    cmake \
    openssl-devel \
    boost-devel \
    libevent-devel \
    glog-devel \
    gflags-devel \
    protobuf-devel \
    protobuf-compiler \
    grpc-devel \
    grpc-plugins \
    snappy-devel \
    zstd-devel \
    lz4-devel \
    bzip2-devel \
    lua-devel \
    python3-devel \
    nodejs \
    npm
```

#### macOS
```bash
brew install \
    cmake \
    openssl \
    boost \
    libevent \
    glog \
    gflags \
    protobuf \
    grpc \
    snappy \
    zstd \
    lz4 \
    bzip2 \
    lua \
    python \
    node
```

### 2. 安装第三方库

#### 手动编译 (可选)
```bash
# 如果系统包管理器版本过低，可以手动编译
cd ThirdParty

# 编译Protobuf
cd protobuf
./autogen.sh
./configure --prefix=/usr/local
make -j$(nproc)
sudo make install

# 编译gRPC
cd ../grpc
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
sudo make install

# 编译其他依赖...
```

### 3. 配置环境变量

```bash
# 添加到 ~/.bashrc 或 ~/.zshrc
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH

# 重新加载配置
source ~/.bashrc
```

## 🏗️ 构建项目

### 1. 基础构建

```bash
# 构建所有组件
bazel build //...

# 构建特定组件
bazel build //Shared/Network:network
bazel build //Shared/MessageQueue:message_queue
bazel build //Shared/Scripting:scripting
```

### 2. 启用脚本支持

```bash
# 启用Lua脚本支持
bazel build //... --define=ENABLE_LUA_SCRIPTING=1

# 启用Python脚本支持
bazel build //... --define=ENABLE_PYTHON_SCRIPTING=1

# 启用JavaScript脚本支持
bazel build //... --define=ENABLE_JS_SCRIPTING=1

# 启用C#脚本支持
bazel build //... --define=ENABLE_CS_SCRIPTING=1

# 启用所有脚本支持
bazel build //... \
    --define=ENABLE_LUA_SCRIPTING=1 \
    --define=ENABLE_PYTHON_SCRIPTING=1 \
    --define=ENABLE_JS_SCRIPTING=1 \
    --define=ENABLE_CS_SCRIPTING=1
```

### 3. 优化构建

```bash
# 启用优化编译
bazel build //... --compilation_mode=opt

# 启用调试信息
bazel build //... --compilation_mode=dbg

# 并行构建
bazel build //... --jobs=8

# 使用特定编译器
bazel build //... --repo_env=CC=gcc-11
bazel build //... --repo_env=CC=clang-13
```

## 🧪 运行测试

### 1. 单元测试

```bash
# 运行所有测试
bazel test //...

# 运行特定测试
bazel test //Tests/Network:all
bazel test //Tests/MessageQueue:all
bazel test //Tests/Scripting:all

# 运行测试并显示详细输出
bazel test //... --test_output=all
```

### 2. 集成测试

```bash
# 运行集成测试
bazel test //Tests/Integration:all

# 运行性能测试
bazel test //Tests/Performance:all

# 运行压力测试
bazel test //Tests/Stress:all
```

### 3. 测试覆盖率

```bash
# 生成测试覆盖率报告
bazel coverage //...

# 查看覆盖率报告
genhtml bazel-out/_coverage/_coverage_report.dat -o coverage_report
open coverage_report/index.html
```

## ⚙️ 配置系统

### 1. 基础配置

```bash
# 复制配置模板
cp config/helianthus.conf.example config/helianthus.conf

# 编辑配置文件
nano config/helianthus.conf
```

#### 配置文件示例
```ini
[Network]
port = 8080
max_connections = 10000
enable_ssl = false
ssl_cert = /path/to/cert.pem
ssl_key = /path/to/key.pem

[MessageQueue]
max_queues = 100
max_message_size = 1048576
enable_persistence = true
data_dir = /var/lib/helianthus

[Scripting]
enable_lua = true
enable_python = true
enable_js = true
script_dir = /usr/local/share/helianthus/scripts

[Database]
type = mysql
host = localhost
port = 3306
database = helianthus
username = helianthus
password = your_password

[Monitoring]
enable_metrics = true
metrics_port = 9090
enable_logging = true
log_level = INFO
log_file = /var/log/helianthus.log
```

### 2. 环境特定配置

#### 开发环境
```bash
# 创建开发环境配置
cp config/helianthus.conf config/helianthus.dev.conf

# 编辑开发配置
nano config/helianthus.dev.conf
```

#### 生产环境
```bash
# 创建生产环境配置
cp config/helianthus.conf config/helianthus.prod.conf

# 编辑生产配置
nano config/helianthus.prod.conf
```

### 3. 配置验证

```bash
# 验证配置文件语法
bazel run //Tools/ConfigValidator:config_validator -- config/helianthus.conf

# 测试配置
bazel run //Tools/ConfigTester:config_tester -- config/helianthus.conf
```

## 🐳 Docker 安装

### 1. 使用预构建镜像

```bash
# 拉取官方镜像
docker pull helianthus/helianthus:latest

# 运行容器
docker run -d \
    --name helianthus \
    -p 8080:8080 \
    -v /path/to/config:/etc/helianthus \
    -v /path/to/data:/var/lib/helianthus \
    helianthus/helianthus:latest
```

### 2. 构建自定义镜像

```bash
# 克隆项目
git clone https://github.com/lz1287209575/helianthus.git
cd helianthus

# 构建Docker镜像
docker build -t helianthus:custom .

# 运行自定义镜像
docker run -d \
    --name helianthus-custom \
    -p 8080:8080 \
    helianthus:custom
```

### 3. Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  helianthus:
    image: helianthus/helianthus:latest
    ports:
      - "8080:8080"
    volumes:
      - ./config:/etc/helianthus
      - ./data:/var/lib/helianthus
    environment:
      - HELIANTHUS_ENV=production
    restart: unless-stopped
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: helianthus
      MYSQL_USER: helianthus
      MYSQL_PASSWORD: helianthus
    volumes:
      - mysql_data:/var/lib/mysql
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    restart: unless-stopped

volumes:
  mysql_data:
  redis_data:
```

```bash
# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f helianthus
```

## ☸️ Kubernetes 部署

### 1. 基础部署

```yaml
# helianthus-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: helianthus
  labels:
    app: helianthus
spec:
  replicas: 3
  selector:
    matchLabels:
      app: helianthus
  template:
    metadata:
      labels:
        app: helianthus
    spec:
      containers:
      - name: helianthus
        image: helianthus/helianthus:latest
        ports:
        - containerPort: 8080
        env:
        - name: HELIANTHUS_ENV
          value: "production"
        volumeMounts:
        - name: config
          mountPath: /etc/helianthus
        - name: data
          mountPath: /var/lib/helianthus
      volumes:
      - name: config
        configMap:
          name: helianthus-config
      - name: data
        persistentVolumeClaim:
          claimName: helianthus-data
---
apiVersion: v1
kind: Service
metadata:
  name: helianthus-service
spec:
  selector:
    app: helianthus
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

### 2. 应用配置

```bash
# 创建ConfigMap
kubectl create configmap helianthus-config \
    --from-file=config/helianthus.prod.conf

# 部署应用
kubectl apply -f helianthus-deployment.yaml

# 查看部署状态
kubectl get pods -l app=helianthus
```

## 🔍 安装验证

### 1. 基础功能测试

```bash
# 运行示例程序
bazel run //Examples/HelloWorld:hello_world

# 运行网络测试
bazel run //Tests/Network:network_test

# 运行消息队列测试
bazel run //Tests/MessageQueue:message_queue_test
```

### 2. 性能测试

```bash
# 运行性能基准测试
bazel run //Tests/Benchmark:network_benchmark
bazel run //Tests/Benchmark:message_queue_benchmark

# 运行压力测试
bazel run //Tests/Stress:connection_stress_test
```

### 3. 健康检查

```bash
# 检查服务状态
curl http://localhost:8080/health

# 检查指标端点
curl http://localhost:9090/metrics

# 检查日志
tail -f /var/log/helianthus.log
```

## 🚨 故障排除

### 1. 常见问题

#### 编译错误
```bash
# 清理构建缓存
bazel clean --expunge

# 重新构建
bazel build //...
```

#### 依赖问题
```bash
# 更新依赖
bazel sync --configure

# 检查依赖状态
bazel query --output=location //...
```

#### 运行时错误
```bash
# 检查日志
tail -f /var/log/helianthus.log

# 启用调试模式
export HELIANTHUS_DEBUG=1
bazel run //Examples/HelloWorld:hello_world
```

### 2. 获取帮助

- [故障排除](Troubleshooting) - 常见问题解决方案
- [GitHub Issues](https://github.com/lz1287209575/helianthus/issues) - 问题反馈
- [讨论区](https://github.com/lz1287209575/helianthus/discussions) - 社区讨论

## 📚 下一步

安装完成后，建议阅读以下文档：

- [快速开始](Getting-Started) - 5分钟快速上手
- [系统架构](System-Architecture) - 了解系统设计
- [开发环境](Development-Environment) - 搭建开发环境
- [API参考](API-Reference) - 查看API文档

---

*安装指南 - 帮助您成功安装和配置 Helianthus 游戏服务器*
