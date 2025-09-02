# 故障排除

本文档提供 Helianthus 游戏服务器的常见问题解决方案和故障排除指南。

## 🔍 问题诊断

### 1. 系统状态检查

```bash
# 检查服务状态
systemctl status helianthus

# 检查端口占用
netstat -tlnp | grep :8080
ss -tlnp | grep :8080

# 检查进程
ps aux | grep helianthus

# 检查日志
tail -f /var/log/helianthus.log
journalctl -u helianthus -f
```

### 2. 健康检查

```bash
# 检查HTTP健康端点
curl http://localhost:8080/health

# 检查指标端点
curl http://localhost:9090/metrics

# 检查版本信息
curl http://localhost:8080/version
```

## 🚨 常见问题

### 1. 编译问题

#### 问题: Bazel构建失败
```bash
ERROR: no such package '@com_google_protobuf//:protobuf'
```

**解决方案:**
```bash
# 清理构建缓存
bazel clean --expunge

# 重新同步依赖
bazel sync --configure

# 检查WORKSPACE文件
cat WORKSPACE

# 重新构建
bazel build //...
```

#### 问题: 编译器版本不兼容
```bash
error: #error "This file requires compiler and library support for the ISO C++ 2017 standard"
```

**解决方案:**
```bash
# 检查编译器版本
gcc --version
clang --version

# 升级编译器
sudo apt update
sudo apt install gcc-11 g++-11

# 使用特定编译器构建
bazel build //... --repo_env=CC=gcc-11 --repo_env=CXX=g++-11
```

#### 问题: 依赖库缺失
```bash
fatal error: 'boost/asio.hpp' file not found
```

**解决方案:**
```bash
# Ubuntu/Debian
sudo apt install libboost-all-dev

# CentOS/RHEL
sudo yum install boost-devel

# macOS
brew install boost

# 检查库路径
pkg-config --cflags --libs boost
```

### 2. 运行时问题

#### 问题: 服务启动失败
```bash
ERROR: Failed to start Helianthus service
```

**解决方案:**
```bash
# 检查配置文件
cat /etc/helianthus/helianthus.conf

# 检查权限
ls -la /etc/helianthus/
sudo chown -R helianthus:helianthus /etc/helianthus/

# 检查端口占用
sudo lsof -i :8080

# 手动启动测试
bazel run //Services/Gateway:gateway_server
```

#### 问题: 连接被拒绝
```bash
Connection refused (111)
```

**解决方案:**
```bash
# 检查防火墙
sudo ufw status
sudo firewall-cmd --list-all

# 检查SELinux
getenforce
sudo setenforce 0  # 临时禁用

# 检查服务监听
netstat -tlnp | grep :8080

# 检查配置文件中的端口设置
grep "port" /etc/helianthus/helianthus.conf
```

#### 问题: 内存不足
```bash
terminate called after throwing an instance of 'std::bad_alloc'
```

**解决方案:**
```bash
# 检查内存使用
free -h
top

# 检查交换空间
swapon --show

# 增加交换空间
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 永久启用交换空间
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 3. 网络问题

#### 问题: 网络延迟高
```bash
Network latency: 500ms (expected: <100ms)
```

**解决方案:**
```bash
# 检查网络质量
ping -c 10 localhost
traceroute google.com

# 检查网络配置
cat /proc/sys/net/core/rmem_default
cat /proc/sys/net/core/wmem_default

# 优化网络参数
echo 'net.core.rmem_default = 262144' | sudo tee -a /etc/sysctl.conf
echo 'net.core.wmem_default = 262144' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# 检查TCP参数
cat /proc/sys/net/ipv4/tcp_congestion_control
```

#### 问题: 连接数过多
```bash
Too many open files
```

**解决方案:**
```bash
# 检查文件描述符限制
ulimit -n

# 临时增加限制
ulimit -n 65536

# 永久增加限制
echo '* soft nofile 65536' | sudo tee -a /etc/security/limits.conf
echo '* hard nofile 65536' | sudo tee -a /etc/security/limits.conf

# 检查系统限制
cat /proc/sys/fs/file-max
echo 1048576 | sudo tee /proc/sys/fs/file-max
```

### 4. 数据库问题

#### 问题: 数据库连接失败
```bash
ERROR: Failed to connect to database
```

**解决方案:**
```bash
# 检查数据库服务
sudo systemctl status mysql
sudo systemctl status postgresql

# 检查连接参数
grep -A 10 "Database" /etc/helianthus/helianthus.conf

# 测试数据库连接
mysql -h localhost -u helianthus -p
psql -h localhost -U helianthus -d helianthus

# 检查防火墙
sudo ufw allow 3306  # MySQL
sudo ufw allow 5432  # PostgreSQL
```

#### 问题: 数据库性能慢
```bash
Database query timeout
```

**解决方案:**
```bash
# 检查数据库状态
mysql -e "SHOW PROCESSLIST;"
mysql -e "SHOW STATUS LIKE 'Slow_queries';"

# 优化MySQL配置
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf

# 添加性能优化参数
[mysqld]
innodb_buffer_pool_size = 1G
innodb_log_file_size = 256M
query_cache_size = 128M
```

### 5. 脚本引擎问题

#### 问题: Lua脚本执行失败
```bash
Lua script execution error
```

**解决方案:**
```bash
# 检查Lua版本
lua -v

# 检查Lua库
pkg-config --cflags --libs lua

# 重新编译启用Lua支持
bazel build //... --define=ENABLE_LUA_SCRIPTING=1

# 检查脚本文件权限
ls -la /usr/local/share/helianthus/scripts/
```

#### 问题: Python脚本导入错误
```bash
ModuleNotFoundError: No module named 'requests'
```

**解决方案:**
```bash
# 安装Python依赖
pip3 install requests

# 检查Python路径
python3 -c "import sys; print(sys.path)"

# 设置PYTHONPATH
export PYTHONPATH=/usr/local/lib/python3.8/site-packages:$PYTHONPATH
```

## 🔧 性能调优

### 1. 系统调优

#### 内核参数优化
```bash
# 编辑sysctl配置
sudo nano /etc/sysctl.conf

# 网络优化
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.ipv4.tcp_congestion_control = bbr

# 文件系统优化
fs.file-max = 1048576
fs.nr_open = 1048576

# 应用配置
sudo sysctl -p
```

#### 进程限制优化
```bash
# 编辑limits配置
sudo nano /etc/security/limits.conf

# 增加限制
* soft nofile 65536
* hard nofile 65536
* soft nproc 32768
* hard nproc 32768

# 重新登录生效
```

### 2. 应用调优

#### 连接池优化
```ini
[Network]
max_connections = 10000
connection_timeout = 30000
keep_alive = true
keep_alive_interval = 60000

[MessageQueue]
max_queues = 100
max_message_size = 1048576
worker_threads = 8
```

#### 内存优化
```ini
[System]
max_memory = 8G
gc_interval = 300
enable_memory_pool = true
memory_pool_size = 1G
```

## 📊 监控和诊断

### 1. 性能监控

#### 系统监控
```bash
# 实时监控
htop
iotop
nethogs

# 历史数据
sar -u 1 10
sar -r 1 10
sar -n DEV 1 10
```

#### 应用监控
```bash
# 检查指标端点
curl http://localhost:9090/metrics | grep helianthus

# 检查健康状态
curl http://localhost:8080/health | jq

# 检查性能统计
curl http://localhost:8080/stats | jq
```

### 2. 日志分析

#### 日志级别调整
```ini
[Logging]
level = DEBUG
file = /var/log/helianthus.log
max_size = 100M
max_files = 10
format = json
```

#### 日志分析工具
```bash
# 实时日志监控
tail -f /var/log/helianthus.log | grep ERROR

# 错误统计
grep "ERROR" /var/log/helianthus.log | wc -l

# 性能分析
grep "latency" /var/log/helianthus.log | awk '{print $NF}' | sort -n
```

## 🚀 高级故障排除

### 1. 核心转储分析

#### 启用核心转储
```bash
# 设置核心转储路径
echo '/tmp/core.%e.%p' | sudo tee /proc/sys/kernel/core_pattern

# 设置核心转储大小
ulimit -c unlimited

# 分析核心转储
gdb /usr/local/bin/helianthus /tmp/core.helianthus.12345
```

#### 内存泄漏检测
```bash
# 使用Valgrind检测
valgrind --leak-check=full --show-leak-kinds=all \
    bazel run //Services/Gateway:gateway_server

# 使用AddressSanitizer
bazel build //... --config=asan
```

### 2. 网络诊断

#### 网络抓包
```bash
# 使用tcpdump抓包
sudo tcpdump -i any -w capture.pcap port 8080

# 使用Wireshark分析
wireshark capture.pcap

# 使用tshark命令行分析
tshark -r capture.pcap -q -z io,stat,1
```

#### 性能测试
```bash
# 使用ab进行压力测试
ab -n 10000 -c 100 http://localhost:8080/health

# 使用wrk进行性能测试
wrk -t12 -c400 -d30s http://localhost:8080/health

# 使用iperf测试网络带宽
iperf -c localhost -p 8080
```

## 📞 获取帮助

### 1. 自助诊断

- 检查 [快速开始](Getting-Started) 页面
- 查看 [安装指南](Installation-Guide) 中的故障排除部分
- 运行内置诊断工具

### 2. 社区支持

- [GitHub Issues](https://github.com/lz1287209575/helianthus/issues)
- [GitHub Discussions](https://github.com/lz1287209575/helianthus/discussions)
- [项目Wiki](https://github.com/lz1287209575/helianthus/wiki)

### 3. 专业支持

- 项目维护者: [@lz1287209575](https://github.com/lz1287209575)
- 邮件支持: [项目邮箱]
- 商业支持: [联系项目维护者]

## 📋 故障排除检查清单

在报告问题前，请检查：

- [ ] 是否阅读了相关文档
- [ ] 是否尝试了基本解决方案
- [ ] 是否收集了足够的错误信息
- [ ] 是否提供了环境信息
- [ ] 是否描述了重现步骤
- [ ] 是否检查了日志文件
- [ ] 是否验证了配置正确性

---

*故障排除指南 - 帮助您快速解决 Helianthus 使用中的问题*
