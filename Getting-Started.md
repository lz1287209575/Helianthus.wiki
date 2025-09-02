# 快速开始

本指南将帮助您在5分钟内快速上手 Helianthus 游戏服务器。

## 🚀 5分钟快速体验

### 1. 克隆项目

```bash
git clone https://github.com/lz1287209575/helianthus.git
cd helianthus
```

### 2. 安装 Bazel

**Ubuntu/Debian:**
```bash
sudo apt install bazel
```

**macOS:**
```bash
brew install bazel
```

**Windows:**
从 [Bazel官网](https://bazel.build/install) 下载安装包

### 3. 构建项目

```bash
# 构建所有组件
bazel build //...

# 或者构建特定组件
bazel build //Shared/Network:network
bazel build //Shared/MessageQueue:message_queue
```

### 4. 运行示例

```bash
# 运行网络测试
bazel run //Tests/Network:network_test

# 运行消息队列测试
bazel run //Tests/MessageQueue:message_queue_test
```

### 5. 查看结果

如果一切正常，您应该能看到测试通过的消息。恭喜！您已经成功运行了 Helianthus 的核心组件。

## 🔧 启用脚本支持

如果您需要脚本语言支持，可以使用以下命令构建：

```bash
# 启用 Lua 脚本支持
bazel build //... --define=ENABLE_LUA_SCRIPTING=1

# 启用 Python 脚本支持
bazel build //... --define=ENABLE_PYTHON_SCRIPTING=1

# 启用 JavaScript 脚本支持
bazel build //... --define=ENABLE_JS_SCRIPTING=1
```

## 📁 项目结构概览

```
Helianthus/
├── Services/           # 微服务模块
├── Shared/            # 共享组件
│   ├── Network/       # 网络层
│   ├── MessageQueue/  # 消息队列
│   ├── Scripting/     # 脚本引擎
│   └── ...
├── Tools/             # 开发工具
├── Tests/             # 测试代码
└── Docs/              # 文档
```

## 🎯 下一步

- [安装指南](Installation-Guide) - 详细的安装和配置步骤
- [系统架构](System-Architecture) - 了解系统整体设计
- [开发环境](Development-Environment) - 搭建完整的开发环境
- [API参考](API-Reference) - 查看核心API文档

## ❓ 遇到问题？

如果遇到构建或运行问题，请：

1. 检查 [故障排除](Troubleshooting) 页面
2. 在 [GitHub Issues](https://github.com/lz1287209575/helianthus/issues) 中搜索解决方案
3. 创建新的 Issue 描述您的问题

---

*快速开始指南 - 让您在5分钟内体验 Helianthus 的强大功能！*
