# eMysql — 纯 Cel (`.cer`) 高性能 MySQL Wire Protocol v10 异步客户端、预处理缓存与连接池

`eMysql` 是对标并完整增强 [`ErlGameWorld/eMysql`](https://github.com/ErlGameWorld/eMysql) 的纯 Cel (`.cer`) 零外部依赖 MySQL 驱动与游戏服 ORM/查询层，面向 `e-asi/cel`（Cranelift JIT + `scheduled_actor` 运行时）。

## 核心特性

1. **原生 MySQL Wire Protocol v10 完整实现（`src/mysql_proto.cer`）**：
   - 支持 4 字节分包头（24-bit 小端长度 + 序列号）、变长整数 `lenenc_int`、Server `HandshakeV10` 与 Client `HandshakeResponse41`（启用 `CLIENT_PROTOCOL_41`、`CLIENT_PLUGIN_AUTH`、`CLIENT_DEPRECATE_EOF`）。
   - 同时内置 MySQL 5.7/8.0 双认证插件：`mysql_native_password`（双轮 SHA-1 异或挑战）与 `caching_sha2_password`（三轮 SHA-256 快速认证令牌）。
   - 支持 `COM_PING`、`COM_QUERY`、`COM_STMT_PREPARE`、`COM_STMT_EXECUTE`（含二进制 `NULL-bitmap` 与强类型参数表）、`COM_STMT_CLOSE` 与 `COM_QUIT`。
2. **防注入参数化 SQL、Batch Upsert、JSON 与 DDL 构建器（`src/mysql_sql.cer`）**：
   - 支持比较、`IN` / `NOT IN`、`BETWEEN`、`IS NULL`、`OR` 嵌套分组、`JSON_CONTAINS`、`JSON_EXTRACT`、`JSON_SET`、`ON DUPLICATE KEY UPDATE` 批量 Upsert 与 `CREATE TABLE` DDL 生成。
3. **连接级 Prepared Statement 缓存与无锁原子轮询连接池（`src/e_mysql.cer`）**：
   - 每个 `MysqlConnWorker` Actor 独立维护 `SQL -> stmt_id` 预处理句柄缓存，重复参数化查询免去二次 `COM_STMT_PREPARE` 网络往返。
   - 基于 `std::atomic` 无锁轮询分发并发查询，并支持单会话隔离的 `BEGIN` / `COMMIT` / 异常自动 `ROLLBACK` 事务。

## 快速开始

```bash
cel compile --force
cel pack
cel test --allow-io --warn-unused
```

## License

MIT License
