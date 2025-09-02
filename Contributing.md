# 贡献指南

感谢您对 Helianthus 游戏服务器项目的关注！我们欢迎所有形式的贡献，包括代码、文档、测试、反馈等。

## 🤝 贡献方式

### 1. 代码贡献
- **功能开发**: 实现新功能或改进现有功能
- **Bug修复**: 修复已知问题或漏洞
- **性能优化**: 提升系统性能和资源利用率
- **代码重构**: 改进代码结构和可读性

### 2. 文档贡献
- **API文档**: 完善接口文档和示例
- **用户指南**: 编写使用教程和最佳实践
- **架构文档**: 更新系统设计和架构说明
- **翻译**: 将文档翻译为其他语言

### 3. 测试贡献
- **单元测试**: 编写或改进单元测试
- **集成测试**: 完善系统集成测试
- **性能测试**: 添加性能基准测试
- **测试工具**: 开发测试辅助工具

### 4. 其他贡献
- **问题报告**: 报告Bug或提出改进建议
- **功能请求**: 提出新功能需求
- **代码审查**: 参与代码审查和讨论
- **社区支持**: 帮助其他用户解决问题

## 🚀 开始贡献

### 1. 环境准备

```bash
# 克隆项目
git clone https://github.com/lz1287209575/helianthus.git
cd helianthus

# 添加上游远程仓库
git remote add upstream https://github.com/lz1287209575/helianthus.git

# 安装依赖
# 参考 [安装指南](Installation-Guide) 完成环境搭建
```

### 2. 创建分支

```bash
# 确保主分支是最新的
git checkout main
git pull upstream main

# 创建功能分支
git checkout -b feature/your-feature-name
# 或者创建修复分支
git checkout -b fix/your-bug-description
```

### 3. 开发流程

```bash
# 进行开发工作
# ... 编写代码 ...

# 添加文件到暂存区
git add .

# 提交更改
git commit -m "feat: add new feature description"

# 推送到你的fork
git push origin feature/your-feature-name
```

## 📝 代码规范

### 1. C++ 代码规范

#### 命名规范
```cpp
// 类名: PascalCase
class GameServer { };

// 函数名: PascalCase
void StartServer() { }

// 常量: UPPER_SNAKE_CASE
const int MAX_CONNECTIONS = 10000;

// 成员变量: PascalCase
class NetworkManager {
private:
    int MaxConnections;
    std::string ServerAddress;
};
```

#### 代码格式
```cpp
// 使用 .clang-format 文件自动格式化
// 缩进: 4个空格
// 行长度: 120字符
// 括号风格: K&R风格

if (condition) {
    // 代码块
    DoSomething();
} else {
    DoSomethingElse();
}

// 函数参数换行
void ProcessMessage(const std::string& Message,
                   const MessageType& Type,
                   const MessagePriority& Priority);
```

#### 注释规范
```cpp
/**
 * @brief 处理游戏消息
 * @param Message 消息内容
 * @param Type 消息类型
 * @param Priority 消息优先级
 * @return 处理结果
 * @throws std::runtime_error 当消息格式无效时
 */
bool ProcessGameMessage(const std::string& Message,
                       const MessageType& Type,
                       const MessagePriority& Priority);

// 行内注释
int MaxRetries = 3;  // 最大重试次数
```

### 2. 提交信息规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```bash
# 格式: <type>[optional scope]: <description>

# 新功能
feat: add support for WebSocket protocol

# Bug修复
fix: resolve memory leak in connection pool

# 文档更新
docs: update API documentation

# 代码重构
refactor: simplify message routing logic

# 性能优化
perf: optimize network buffer allocation

# 测试相关
test: add unit tests for message queue

# 构建相关
build: update Bazel dependencies

# 其他
chore: update development tools
```

### 3. 文件组织

```
Helianthus/
├── Services/           # 微服务模块
│   ├── Gateway/       # 网关服务
│   ├── Auth/          # 认证服务
│   └── ...
├── Shared/            # 共享组件
│   ├── Network/       # 网络层
│   ├── MessageQueue/  # 消息队列
│   └── ...
├── Tests/             # 测试代码
│   ├── Unit/          # 单元测试
│   ├── Integration/   # 集成测试
│   └── ...
├── Docs/              # 文档
├── Examples/          # 示例代码
└── Tools/             # 开发工具
```

## 🧪 测试要求

### 1. 测试覆盖率

- **单元测试**: 新代码至少80%覆盖率
- **集成测试**: 关键功能必须有集成测试
- **性能测试**: 性能相关代码需要基准测试

### 2. 测试编写

```cpp
// 使用 Google Test 框架
#include <gtest/gtest.h>

class MessageQueueTest : public ::testing::Test {
protected:
    void SetUp() override {
        Queue = std::make_unique<Helianthus::MessageQueue::MessageQueue>();
        Queue->Initialize();
    }

    void TearDown() override {
        Queue.reset();
    }

    std::unique_ptr<Helianthus::MessageQueue::MessageQueue> Queue;
};

TEST_F(MessageQueueTest, SendAndReceiveMessage) {
    // 准备测试数据
    Helianthus::MessageQueue::Message Msg;
    Msg.body = "Test message";
    
    // 执行测试
    Queue->SendMessage("test_queue", Msg);
    
    // 验证结果
    bool MessageReceived = false;
    Queue->ConsumeMessage("test_queue", [&](const auto& ReceivedMsg) {
        EXPECT_EQ(ReceivedMsg.body, "Test message");
        MessageReceived = true;
        return true;
    });
    
    EXPECT_TRUE(MessageReceived);
}
```

### 3. 运行测试

```bash
# 运行所有测试
bazel test //...

# 运行特定测试
bazel test //Tests/MessageQueue:all

# 生成覆盖率报告
bazel coverage //Tests/MessageQueue:all
```

## 🔍 代码审查

### 1. 创建Pull Request

1. 在GitHub上创建Pull Request
2. 填写PR模板，包括：
   - 功能描述
   - 测试说明
   - 相关Issue链接
   - 检查清单

### 2. 审查检查清单

- [ ] 代码符合项目规范
- [ ] 添加了必要的测试
- [ ] 更新了相关文档
- [ ] 通过了所有CI检查
- [ ] 解决了代码审查意见

### 3. 审查流程

1. **自动化检查**: CI/CD流水线自动运行
2. **代码审查**: 维护者进行代码审查
3. **测试验证**: 确保测试通过
4. **合并决策**: 审查通过后合并

## 📚 文档贡献

### 1. 文档结构

```
wiki/
├── Home.md                    # 首页
├── Getting-Started.md         # 快速开始
├── Installation-Guide.md      # 安装指南
├── System-Architecture.md     # 系统架构
├── API-Reference.md           # API参考
├── Contributing.md            # 贡献指南
└── ...
```

### 2. 文档规范

- 使用Markdown格式
- 包含目录和导航链接
- 提供代码示例和截图
- 保持文档的时效性

### 3. 更新文档

```bash
# 编辑Wiki文件
cd wiki
nano Contributing.md

# 提交更改
git add Contributing.md
git commit -m "docs: update contributing guidelines"
git push origin main
```

## 🐛 问题报告

### 1. Bug报告模板

```markdown
## Bug描述
简要描述Bug的现象

## 重现步骤
1. 步骤1
2. 步骤2
3. 步骤3

## 预期行为
描述期望的正确行为

## 实际行为
描述实际发生的错误行为

## 环境信息
- 操作系统: Ubuntu 20.04
- 编译器: GCC 11.2
- 版本: v1.0.0

## 附加信息
错误日志、截图等
```

### 2. 功能请求模板

```markdown
## 功能描述
详细描述新功能的需求

## 使用场景
说明在什么情况下需要这个功能

## 替代方案
描述是否有可能的替代方案

## 附加信息
相关的设计思路、实现建议等
```

## 🏷️ 标签说明

### 1. Issue标签

- **bug**: 软件缺陷
- **enhancement**: 功能增强
- **feature**: 新功能
- **documentation**: 文档相关
- **help wanted**: 需要帮助
- **good first issue**: 适合新手
- **priority: high/medium/low**: 优先级

### 2. PR标签

- **WIP**: 工作进行中
- **ready for review**: 准备审查
- **needs review**: 需要审查
- **approved**: 已批准
- **blocked**: 被阻塞

## 🎯 贡献优先级

### 1. 高优先级
- 安全漏洞修复
- 严重Bug修复
- 核心功能完善
- 性能关键优化

### 2. 中优先级
- 功能增强
- 代码重构
- 测试完善
- 文档更新

### 3. 低优先级
- 代码风格改进
- 可选功能
- 示例代码
- 工具开发

## 🏆 贡献者奖励

### 1. 贡献者等级
- **贡献者**: 首次贡献
- **活跃贡献者**: 持续贡献
- **核心贡献者**: 重要贡献
- **维护者**: 项目维护

### 2. 贡献统计
- 代码行数
- 提交次数
- 问题解决数
- 代码审查参与度

### 3. 社区认可
- 贡献者名单
- 特殊贡献徽章
- 社区感谢
- 技术分享机会

## 📞 获取帮助

### 1. 社区资源
- [GitHub Issues](https://github.com/lz1287209575/helianthus/issues)
- [GitHub Discussions](https://github.com/lz1287209575/helianthus/discussions)
- [项目Wiki](https://github.com/lz1287209575/helianthus/wiki)

### 2. 联系方式
- 项目维护者: [@lz1287209575](https://github.com/lz1287209575)
- 邮件: [项目邮箱]
- 即时通讯: [社区频道]

### 3. 学习资源
- [快速开始](Getting-Started)
- [系统架构](System-Architecture)
- [API参考](API-Reference)
- [开发环境](Development-Environment)

## 📋 贡献检查清单

在提交贡献前，请确保：

- [ ] 阅读了项目文档和规范
- [ ] 代码符合项目编码标准
- [ ] 添加了必要的测试
- [ ] 更新了相关文档
- [ ] 通过了所有检查
- [ ] 遵循了提交信息规范
- [ ] 创建了清晰的PR描述

---

感谢您的贡献！您的参与让 Helianthus 变得更好。

*贡献指南 - 让我们一起构建优秀的游戏服务器平台*
