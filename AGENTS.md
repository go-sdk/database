# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 修改原则

- 这是个人 Go 数据库基础类库，优先保持驱动隔离、公共行为一致和向后兼容。
- 代码注释、维护文档和面向使用者的说明统一使用简体中文。
- 错误创建和包装优先使用 `core/errx`；错误文本和日志消息使用小写字母开头。

## 设计约束

- `dbx` 主包不得直接导入 MySQL、PostgreSQL 或 SQLite 驱动。应用通过空白导入 `dbx/mysql`、`dbx/postgres` 或 `dbx/sqlite` 按需注册驱动。
- `dbx.Open` 只负责打开连接、应用默认配置、注册 `core/logx` GORM Logger 和通过 `core/lifex` 管理关闭，不得隐式执行迁移。
- 面向应用的数据库会话统一使用 `dbx.DB` 别名，常用翻译错误通过 `dbx.Is*` 判断，避免业务代码直接依赖 GORM 包。
- `dbx.Open` 始终启用 GORM `TranslateError`，调用方传入的配置不能关闭该行为。
- 连接池默认值从 `core/config` 的 `database.pool.*` 读取，数据库专用的 `database.<driver>.pool.*` 优先，显式 `WithPoolConfig` 的优先级最高。
- 数据库迁移统一由 `dbx/migrate` 管理，迁移表固定为 `_migrations`。
- 迁移 ID 使用 `YYYYMMDD_HHMMSS_NN_description`，构造 Migrator 时校验并排序。
- `Migrations.Add` 从直接调用方的 Go 文件名生成迁移 ID，一个迁移文件只注册一个迁移；已发布的迁移文件不得重命名。
- `Up`、`Down` 和 `Reset` 必须在数据库级互斥锁内执行；锁必须绑定同一个物理连接，不能依赖连接池碰巧复用连接。
- MySQL 和 MariaDB 执行迁移前必须已经选定目标数据库，DSN 未包含数据库名时返回错误。
- `Down` 回滚最后一个已应用版本，`Reset` 逆序回滚全部已应用版本；迁移未定义 `Down` 时仅移除迁移记录，不返回错误。
- MySQL 使用 `GET_LOCK`，PostgreSQL 使用 session-level advisory lock，SQLite 使用固定连接上的 `BEGIN IMMEDIATE`。
- 迁移需要记录各步骤开始和结果，并在操作结束时记录执行数量、起止版本和总耗时。
- `datatype.DeletedAt` 使用 `0` 表示有效记录，删除时写入 Unix 毫秒时间戳；普通查询和更新只处理 `deleted_at = 0` 的记录。
- `datatype.JSON` 在 MySQL、PostgreSQL、SQLite 中分别映射为 `JSON`、`JSONB`、`JSON`，并通过 gjson 提供进程内路径读取。
- 本仓库当前不提供租户字段或自动租户隔离。
- GORM Logger 必须使用传入的 context 获取 `core/logx` Logger，使 server 注入的 `trace-id` 和 `span-id` 自动进入数据库日志。
- SQL 日志按当前需求记录参数展开后的 SQL。调用方不得把密码、私钥、令牌或其他秘密作为 SQL 参数；涉及敏感业务字段时应降低日志级别或注入自定义 Logger。

## 数据库支持边界

- MySQL 5.7 及以上；MariaDB 10.5 及以上。
- PostgreSQL 14 及以上。
- SQLite 3.35 及以上。
- SQLite 多进程迁移锁要求各进程访问同一个数据库文件，并且底层文件系统正确支持 SQLite 文件锁。

## 验证边界

- 仅对改动文件运行 `gofmt`。确认可离线执行后，用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint` 和 `make test` 都先执行 `go mod tidy`。仅在获准整理依赖时使用，运行测试还须明确授权。
- `make build` 写入 `bin/db`，`make run` 还会启动示例。`make local-test` 通过 Docker Compose 启停 MySQL、MariaDB 和 PostgreSQL，递归调用 `make test`。执行前核对制品、容器、依赖整理和测试授权。
- 默认测试只用临时 SQLite 或测试替身。真实 MySQL、MariaDB 和 PostgreSQL 测试须显式注入 DSN 并单独授权。
