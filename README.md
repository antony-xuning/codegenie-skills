# ECDC — Everything CodeGenie Code

适用于 **DevEco CodeGenie**（华为 DevEco Studio AI 编程助手）的技能集合。ECDC（Everything CodeGenie Code）基于 [ECC (Ergonomic Coding Convention)](https://github.com/affaan-m/ECC) v2.0.0-rc.1 适配而来，提供 68 个覆盖多语言、多框架的开发技能。

## 概述

- **技能总数**：68 个
- **格式**：YAML Frontmatter + Markdown Body（`SKILL.md`）
- **来源**：ECC 项目，已去除非通用基础设施技能，适配 CodeGenie 约束
- **支持级别**：Global Skills（跨项目）和 Project Skills（单项目）

## 技能列表

### 通用工程

| 技能 | 说明 |
|------|------|
| `coding-standards` | 跨项目编码规范：命名、可读性、不可变性、代码审查 |
| `error-handling` | 错误处理模式（TS/Python/Go）：类型化错误、重试、熔断 |
| `tdd-workflow` | TDD 工作流：测试先行，80%+ 覆盖率 |
| `code-tour` | 创建 CodeTour 演练文件，支持角色定向 |
| `verification-loop` | 综合验证系统：构建、lint、测试、安全检查 |
| `iterative-retrieval` | 渐进式上下文检索模式 |
| `production-audit` | 生产就绪审查：启动前 / 合并后 / 线上检查 |

### 前端

| 技能 | 说明 |
|------|------|
| `react-patterns` | React 18/19 模式：Hooks、Server/Client 组件、Suspense、表单 |
| `react-performance` | React/Next.js 性能优化（Core Web Vitals） |
| `react-testing` | React 组件测试：RTL、Vitest/Jest、MSW |
| `frontend-patterns` | 跨框架前端模式：React、Next.js、状态管理、UI |
| `frontend-design-direction` | 前端设计方向：网站、仪表盘、SaaS 界面 |
| `frontend-slides` | 动画 HTML 演示文稿创建 |
| `ui-to-vue` | UI 截图/设计稿批量转 Vue 3 组件 |
| `motion-ui` | React/Next.js 动画系统 |
| `make-interfaces-feel-better` | 界面润色：间距、排版、微交互细节 |
| `angular-developer` | Angular 代码生成与架构指导（含 35 个参考文件） |

### 后端 & API

| 技能 | 说明 |
|------|------|
| `api-design` | REST API 设计：命名、状态码、分页、版本化 |
| `backend-patterns` | 后端架构：Node.js、Express、数据库优化 |
| `fastapi-patterns` | FastAPI 异步模式：DI、Pydantic、OpenAPI、测试 |
| `nestjs-patterns` | NestJS 架构：模块、控制器、DTO、守卫 |
| `mcp-server-patterns` | MCP Server 构建：Node/TypeScript SDK、Zod、stdio/HTTP |
| `database-migrations` | 数据库迁移：零停机、回滚、数据迁移 |

### 数据库

| 技能 | 说明 |
|------|------|
| `postgres-patterns` | PostgreSQL：查询优化、索引、安全（Supabase） |
| `mysql-patterns` | MySQL/MariaDB：Schema、索引、事务、主从复制 |
| `clickhouse-io` | ClickHouse：高性能分析、列存储、查询优化 |
| `prisma-patterns` | Prisma ORM：Schema 设计、查询优化、事务、分页 |

### Python 生态

| 技能 | 说明 |
|------|------|
| `python-patterns` | Pythonic 惯用法、PEP 8、类型标注 |
| `python-testing` | pytest、TDD、fixtures、mock、覆盖率 |
| `django-patterns` | Django 架构：DRF、ORM、缓存、信号、中间件 |
| `django-tdd` | Django TDD：pytest-django、factory_boy、覆盖率 |
| `django-verification` | Django 验证：迁移、lint、测试、安全检查 |

### JVM 生态

| 技能 | 说明 |
|------|------|
| `java-coding-standards` | Java 编码规范：命名、不可变性、Optional、Stream |
| `springboot-patterns` | Spring Boot 架构：REST、分层、缓存、异步 |
| `springboot-tdd` | Spring Boot TDD：JUnit 5、Mockito、Testcontainers |
| `springboot-verification` | Spring Boot 验证：构建、静态分析、测试、安全 |
| `quarkus-patterns` | Quarkus 3.x LTS：Camel、REST、CDI、Panache |
| `quarkus-tdd` | Quarkus TDD：JUnit 5、REST Assured、JaCoCo |
| `quarkus-verification` | Quarkus 验证：构建、分析、测试、native 编译 |
| `jpa-patterns` | JPA/Hibernate：实体设计、关联、查询优化、审计 |

### Kotlin

| 技能 | 说明 |
|------|------|
| `kotlin-patterns` | Kotlin 惯用法与最佳实践 |
| `kotlin-testing` | Kotest、MockK、协程测试、Kover |
| `kotlin-coroutines-flows` | 协程与 Flow：结构化并发、StateFlow、错误处理 |
| `kotlin-ktor-patterns` | Ktor Server：路由 DSL、插件、认证、Koin DI |
| `kotlin-exposed-patterns` | JetBrains Exposed ORM：DSL、DAO、事务、HikariCP |
| `compose-multiplatform-patterns` | Compose Multiplatform：状态管理、导航、主题 |
| `android-clean-architecture` | Android Clean Architecture：模块、UseCase、依赖规则 |

### .NET

| 技能 | 说明 |
|------|------|
| `dotnet-patterns` | C#/.NET 惯用法：DI、async/await、最佳实践 |
| `csharp-testing` | C# 测试：xUnit、FluentAssertions、mock |
| `fsharp-testing` | F# 测试：xUnit、FsUnit、FsCheck 属性测试 |

### Go

| 技能 | 说明 |
|------|------|
| `golang-patterns` | Go 惯用法：错误处理、并发、接口 |
| `golang-testing` | Go 测试：表驱动、子测试、benchmark、fuzzing |

### Rust

| 技能 | 说明 |
|------|------|
| `rust-patterns` | Rust 惯用法：所有权、trait、并发、unsafe 边界 |
| `rust-testing` | Rust 测试：单元/集成、async、属性测试、mock |

### C/C++

| 技能 | 说明 |
|------|------|
| `cpp-coding-standards` | C++ 编码规范（C++ Core Guidelines） |
| `cpp-testing` | C++ 测试：GoogleTest、CTest、覆盖率 |

### PHP / Laravel

| 技能 | 说明 |
|------|------|
| `laravel-patterns` | Laravel 架构：路由、Eloquent、队列、事件 |
| `laravel-tdd` | Laravel TDD：PHPUnit、Pest、工厂、假数据 |
| `laravel-verification` | Laravel 验证：环境检查、lint、测试、安全 |
| `laravel-plugin-discovery` | Laravel 包发现（LaraPlugins.io MCP） |

### Perl

| 技能 | 说明 |
|------|------|
| `perl-patterns` | Modern Perl 5.36+ 惯用法 |
| `perl-testing` | Perl 测试：Test2::V0、prove、Devel::Cover |

### Dart / Flutter

| 技能 | 说明 |
|------|------|
| `dart-flutter-patterns` | Dart/Flutter：空安全、Widget 架构、async、状态管理 |

### 桌面 & E2E

| 技能 | 说明 |
|------|------|
| `e2e-testing` | Playwright E2E：Page Object Model、CI/CD、flaky 处理 |
| `windows-desktop-e2e` | Windows 桌面 E2E：pywinauto + UIA（WPF/WinForms/Qt） |

### AI & 运维

| 技能 | 说明 |
|------|------|
| `ai-regression-testing` | AI 辅助开发回归测试策略 |
| `agent-introspection-debugging` | AI Agent 自省调试工作流 |
| `plankton-code-quality` | 写入时代码质量强制执行 |

## 安装与使用

### 在 DevEco Studio 中使用

1. 打开 DevEco Studio，进入 **Settings → Skills**
2. 点击 **Import**，选择某个技能文件夹（如 `C:\Users\Admin\codegenie-skills\react-patterns`）
3. 或选择父目录 `C:\Users\Admin\codegenie-skills` 批量导入所有子技能
4. 导入后在 CodeGenie 对话框中输入技能名称即可调用

### 技能级别

- **Global Skills**：导入后在所有项目中可用
- **Project Skills**：仅当前项目有效

### 调用方式

在 CodeGenie 对话框中直接使用技能的 `name`（例如 `react-patterns`）即可触发。

## 适配说明

从 ECC v2.0.0-rc.1 原始技能进行了以下适配：

| 转换项 | 说明 |
|--------|------|
| 移除 `origin` 字段 | frontmatter 中 `origin: ECC`/`origin: community` 已删除 |
| Claude Code → CodeGenie | 产品名称替换为 CodeGenie |
| 移除 `.claude/` 路径 | 所有 Claude Code 特定路径改为通用描述 |
| 斜杠命令转换 | `/fastapi-review` 等转为自然语言描述 |
| 交叉引用重写 | Markdown 链接改为纯文本技能描述 |
| 移除 rules/agents 引用 | ECC 内部组件引用已清理 |
| 跳过基础设施技能 | 11 个 ECC 专属技能已排除 |

## 许可

基于 MIT 许可的 ECC 项目。原始项目：<https://github.com/affaan-m/ECC>
