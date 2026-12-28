# WeRedis

基于 Java 的 Redis 图形化工具实验，规划包括 IntelliJ IDEA 插件与桌面客户端。

> **历史未完成项目，暂不可用。** 没有经过验证的发布包，不应在真实 Redis 实例上试用。

## 源码结构

| 模块 | 说明 |
| --- | --- |
| weredis-common | 公共模块 |
| weredis-core | 核心模块 |
| weredis-desktop | 桌面端 |
| weredis-plugin-idea | IntelliJ IDEA 插件 |

源码按 Maven 模块组织。现代 JDK、IDEA 和 Redis 兼容性均未重新验证；如继续开发，先在隔离的样例 Redis 环境核对依赖、命令作用及权限，不使用生产凭据。
