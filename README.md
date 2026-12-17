# YASqlEngine

一个小型 SQL 解析器：把一条 `SELECT` 语句解析成结构化对象，再重新生成规范的 SQL。

A small SQL parser: it turns a `SELECT` statement into a structured object (`SelectStmtInfo`) and regenerates SQL from it. Built with ANTLR4 in C#.

这是同一套解析器里只有类库的一个版本，基于 .NET Core 1.1。带控制台示例和单元测试的版本在 [SuperSqlEngine](https://github.com/McKayDai-MKD/SuperSqlEngine)，.NET Framework 版本在 [McKaySQLParser](https://github.com/McKayDai-MKD/McKaySQLParser)。

## 目录结构

| 目录 | 内容 |
|---|---|
| `Core/` | `SQLParser`（解析入口）、`SelectStmtInfo`、`SelectSQLTreeListener`、`DefaultSqlGenerator`，以及列、条件、排序等结构定义 |
| `Grammars/` | ANTLR4 语法文件 `SelectSQL.g4` |

## 怎么编译

需要 .NET Core SDK（项目目标框架是 netcoreapp1.1）：

```bash
dotnet build YASqlEngine.csproj
```

这个仓库里没有示例程序，调用方式可以参考 [SuperSqlEngine](https://github.com/McKayDai-MKD/SuperSqlEngine) 里的 `YASqlEngineConsole` 和单元测试。

## 怎么用

```csharp
var info = SQLParser.ParseSQL(sql);          // 解析成 SelectStmtInfo
var generator = new DefaultSqlGenerator();
string result = generator.Generate(info);    // 重新生成 SQL
```

解析过程是：词法和语法分析由 ANTLR4 完成，`SelectSQLTreeListener` 在遍历语法树时把各部分填进 `SelectStmtInfo`，最后由 `DefaultSqlGenerator` 生成 SQL。

## 支持的语法

语法文件是 `Grammars/SelectSQL.g4`，只支持 `SELECT` 一种语句：

| 部分 | 支持的内容 |
|---|---|
| 列 | `*`、列名、`COUNT` / `MAX` / `MIN` / `SUM` / `AVG` 聚合函数、`AS` 别名、`DISTINCT` |
| 表 | `FROM 表名`，可带 `(NOLOCK)` 或 `(READPAST)` |
| 条件 | `WHERE` |
| 排序 | `ORDER BY`，可带 `ASC` 或 `DESC` |

## 注意

- 仓库里有一个 `config-sample.txt`，内容是分表配置的样例，和这个解析器无关。

> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：Apache-2.0，见 [LICENSE](LICENSE)。
