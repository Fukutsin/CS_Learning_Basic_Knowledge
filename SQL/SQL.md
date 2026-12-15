
<img width="2720" height="1160" alt="geodatabase_types_and_storage" src="https://github.com/user-attachments/assets/9a224fca-a121-49cf-a3af-8433369418f9" />

# 1. 数据库基础

数据库是专门用来存放和查询结构化数据的系统。
（我们平时说"用 MySQL""用 SQLite"，指的其实是数据库管理系统（Database Management System, DBMS）：它是负责存数据、查数据、保证数据正确、管理多人同时访问的那套软件。）

## 1.1 关系模型（Relational Model）
目前最主流的是关系型数据库（relational database）。它把数据组织成一张张表（table），在理论上也叫关系（relation）：

| 术语 | 含义 | 无人机照片质检的例子 |
| :--- | :--- | :--- |
| 表（table） | 同一类事物的集合 | photos 表、flights 表 |
| 行（row / record / tuple） | 一条记录 | 一张照片 |
| 列（column / field / attribute） | 一个属性 | 文件名、大小、哈希值、高度 |
| 数据类型（data type） | 每列能存什么 | TEXT、REAL（小数）、INTEGER |
| 模式（schema） | 所有表、列、类型、约束的整体设计 | 下面的 CREATE TABLE 语句 |


表（table）就像一张 Excel 表：每一行（row）是一条记录，比如一个文件；每一列（column）是一个属性，比如文件名、大小、哈希值。每一列都有固定的数据类型，比如整数、小数、文字。
键（key）是关系模型的核心：

- 主键（primary key, PK）：唯一标识一行，不能重复，也不能为空。比如 photos.filename。
- 外键（foreign key, FK）：一张表里的某列，引用另一张表的主键，用来建立表与表之间的联系。比如 photos.flight_id 引用 flights.flight_id，意思是"这张照片属于哪次飞行"。数据库会保证：不能给一次不存在的飞行添加照片。

表与表之间的关系通常有三种：

- 一对一（1:1）：比如一张照片对应一条 EXIF 详细信息；
- 一对多（1:N）：一次飞行有很多张照片，这是最常见的；
- 多对多（N:M）：比如照片和"检测出的地物类别"，需要一张中间表（junction table）来记录配对关系。

## 1.2 为什么要拆成多张表：规范化（Normalization）

为什么不把飞行日期、飞手、地点直接写进 photos 表的每一行？如果这样做，一次飞行有 400 张照片，同样的日期和飞手就要重复存 400 遍。这会带来几个问题：

1. 浪费空间；
2. 更新异常（update anomaly）：如果发现飞手名字录错了，要改 400 行，漏改一行就会出现矛盾的数据；
3. 插入和删除异常：还没拍照片，就无法单独记录一次计划中的飞行；删光某次飞行的照片，这次飞行的信息也一起消失了。

所以要把"飞行"和"照片"拆成两张表，用外键关联。这种"每个事实只存一次"的设计原则叫规范化，通常要求达到第三范式（3NF）。
实际中有时也会为了查询速度有意保留一些冗余，叫反规范化（denormalization）。

## 1.3 其他类型的数据库

除了关系型数据库，还有各种 NoSQL 数据库：

- 文档数据库（document database），如 MongoDB：数据存成类似 JSON 的文档，结构可以灵活变化；
- 键值数据库（key-value store），如 Redis：像一个巨大的字典，速度极快，常用作缓存；
- 图数据库（graph database），如 Neo4j：专门存节点和边，适合社交网络、路网关系查询；
- 时序数据库（time-series database）：专门存传感器读数这类按时间排列的数据。

对 GIS 和遥感的结构化数据来说，关系型数据库（加上空间扩展）仍然是绝对的主流。

## 1.4 为什么不直接用 CSV：用实验说明

**原因：CSV 只是文本，每次查询都要从头读一遍，也没法保证数据类型和唯一性。数据库可以建索引快速查找，可以把多张表关联起来查询，还能保证写入要么全部成功、要么全部失败，不会写到一半。**

数据库理论里著名的 ACID 四个特性：

| 特性 | 含义 | 对应的实验 |
| :--- | :--- | :--- |
| 原子性（Atomicity） | 一个事务里的操作要么全做，要么全不做 | 100 行批量写入，全部回滚 |
| 一致性（Consistency） | 事务前后，数据都满足所有约束 | 主键、CHECK、外键约束 |
| 隔离性（Isolation） | 多个事务同时进行时互不干扰 | 多人同时编辑时才体现 |
| 持久性（Durability） | 事务一旦提交，即使断电也不会丢失 | 数据库通过日志保证 |

面试时回答模版：

*我们的照片元数据有几万条，需要频繁按文件名、哈希值查找，还要按飞行批次做统计。
SQLite 可以建索引，查找从全表扫描变成直接定位，我测过 30 万条记录时快了约 2000 倍；
它可以用主键、唯一约束和 CHECK 约束在写入时就拦截重复文件和非法值；
用事务保证批量导入要么全部成功、要么全部回滚，不会留下写了一半的数据。
同时它只是一个文件，不需要部署数据库服务器，Python 自带驱动，SQL 语法以后迁移到 PostgreSQL 基本不用改。
CSV 更适合用来做数据交换和导出，而不是作为工作中的主存储。*

# 2. SQL语言

## 2.1 声明式语言

SQL（Structured Query Language，结构化查询语言）是操作关系型数据库的标准语言，读作 "S-Q-L" 或 "sequel"。
它是声明式（declarative）语言：你只描述"要什么结果"，数据库自己决定"怎么找"，比如是否使用索引、先连接哪张表。
这和 Python 这种命令式（imperative）语言不同，Python 要你一步一步写出循环和判断。

决定"怎么找"的组件叫查询优化器（query optimizer）。前面的 EXPLAIN QUERY PLAN 就是让数据库把它选定的执行方案打印出来。

## 2.2 SQL 语句的分类

| 类别 | 全称 | 作用 | 主要语句 |
| :--- | :--- | :--- | :--- |
| DDL | Data Definition Language，数据定义语言 | 定义结构 | CREATE、ALTER、DROP |
| DML | Data Manipulation Language，数据操作语言 | 增、删、改数据 | INSERT、UPDATE、DELETE |
| DQL | Data Query Language，数据查询语言 | 查数据 | SELECT |
| DCL | Data Control Language，数据控制语言 | 权限 | GRANT、REVOKE |
| TCL | Transaction Control Language，事务控制语言 | 事务 | BEGIN、COMMIT、ROLLBACK |

日常最常用的增删改查，合称 CRUD（Create、Read、Update、Delete）

## 2.3 建表

```sql
CREATE TABLE flights (
    flight_id   TEXT PRIMARY KEY,
    flight_date TEXT NOT NULL,
    pilot       TEXT NOT NULL,
    site        TEXT NOT NULL
);

CREATE TABLE photos (
    filename    TEXT PRIMARY KEY,                          -- 主键：不能重复
    flight_id   TEXT NOT NULL REFERENCES flights(flight_id), -- 外键：必须是存在的飞行
    size_mb     REAL NOT NULL CHECK (size_mb > 0),         -- 检查约束：文件大小必须为正
    sha256      TEXT NOT NULL UNIQUE,                      -- 唯一约束：不允许重复文件
    lon         REAL NOT NULL CHECK (lon BETWEEN -180 AND 180),
    lat         REAL NOT NULL CHECK (lat BETWEEN -90 AND 90),
    alt_m       REAL,                                      -- 允许为空（NULL）
    blur_score  REAL,
    qc_status   TEXT NOT NULL DEFAULT 'unchecked'          -- 默认值
                CHECK (qc_status IN ('unchecked', 'pass', 'fail'))
);
```

常用的约束（constraint）：PRIMARY KEY、FOREIGN KEY ... REFERENCES、NOT NULL、UNIQUE、CHECK、DEFAULT。

NULL 表示"值未知或不存在"，它和 0、空字符串都不一样。判断时必须写 alt_m IS NULL，不能写 alt_m = NULL（后者的结果永远不为真）。这是初学者最常见的错误之一。

SQLite 的一个特殊之处：外键约束默认是不检查的，需要每次连接后执行 PRAGMA foreign_keys = ON，示例代码里就是这么做的。

## 2.4 查询

```sql
SELECT   列                     -- 要哪些列
FROM     表                     -- 从哪张表
WHERE    行的筛选条件            -- 先筛选行
GROUP BY 分组的列               -- 再分组
HAVING   对分组结果的筛选条件     -- 筛选分组
ORDER BY 排序的列 [ASC|DESC]    -- 排序
LIMIT    条数;                  -- 只取前几条
```

一个非常重要的细节是执行顺序。SQL 的书写顺序和实际执行顺序并不一样：

```plain
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

理解这个顺序，就能解释很多常见的报错。比如为什么在 WHERE 里不能用 COUNT(*)：因为执行 WHERE 时还没有分组，自然也没法计数。对聚合结果的筛选必须写在 HAVING 里。

#### 例1：筛选和排序

```sql
SELECT filename, size_mb FROM photos
WHERE size_mb > 8.8
ORDER BY size_mb DESC;
```
结果：
```plain
DJI_0847.JPG | 9.97
DJI_0994.JPG | 9.97
DJI_0031.JPG | 9.93
... (247 rows)
```

#### 例2：分组统计（GROUP BY + 聚合函数）

聚合函数（aggregate function）把多行汇总成一个值：COUNT、SUM、AVG、MIN、MAX。

```sql
SELECT flight_id,
       COUNT(*)                     AS n_photos,
       ROUND(AVG(size_mb), 2)       AS avg_mb,
       ROUND(AVG(alt_m), 1)         AS avg_alt,
       ROUND(SUM(size_mb) / 1024, 2) AS total_gb
FROM photos
GROUP BY flight_id;
```
结果：
```
F01 | 400 | 8.43 | 100.00 | 3.29
F02 | 400 | 8.36 | 59.90  | 3.27
F03 | 400 | 8.41 | 99.70  | 3.28
```

一眼就能看出 F02 这次飞行的高度只有 60 米左右，和另外两次不同。在质检中，这种按批次汇总的检查非常常用。

#### 例3：多表连接（JOIN）+ HAVING

```sql
SELECT f.site, f.flight_date, COUNT(*) AS n, ROUND(AVG(p.blur_score), 1) AS mean_sharpness
FROM photos AS p
JOIN flights AS f ON p.flight_id = f.flight_id
GROUP BY f.site, f.flight_date
HAVING COUNT(*) > 300;
```

结果：
```plain
Lund campus   | 2026-05-12 | 800 | 121.10
Revinge field | 2026-06-03 | 400 | 119.80
```

AS p、AS f 是给表起的别名（alias），让语句更简短。

常见的连接类型：

- 内连接（INNER JOIN，即 JOIN）：只保留两张表都能匹配上的行；
- 左连接（LEFT JOIN）：保留左表的所有行，右表匹配不上的部分填 NULL。比如"列出所有飞行，包括还没有照片的"；
- 右连接（RIGHT JOIN）和全外连接（FULL OUTER JOIN）：使用较少。

ArcGIS 里做的属性连接（Add Join / Join Field），本质上就是 SQL 的 JOIN。

#### 例4: 更新（UPDATE + CASE）

```sql
UPDATE photos
SET qc_status = CASE WHEN blur_score < 60 THEN 'fail' ELSE 'pass' END;
```

结果：
```plain
fail | 172
pass | 1028
```

一条语句就完成了 1200 张照片的质检标记。CASE WHEN ... THEN ... ELSE ... END 相当于 SQL 里的 if-else。

⚠️：UPDATE 和 DELETE 如果忘了写 WHERE，就会作用于整张表的所有行。执行前最好先用相同条件的 SELECT 看一眼会影响哪些行。

## 2.5 事务（Transaction）

```sql
BEGIN;
INSERT INTO photos ...;
INSERT INTO photos ...;
COMMIT;      -- 全部成功，正式写入
-- 或者
ROLLBACK;    -- 撤销本次事务中的所有操作
```

在 Python 中，with con: 会自动开启事务：代码块正常结束就提交，出现异常就回滚。前面"100 行中 1 行非法、全部回滚"的实验就是这么写的：

```python
with con:
    con.executemany("INSERT INTO photos (...) VALUES (?, ?, ?, ?, ?, ?)", batch)
```

## 2.6 索引（index）

索引是一种额外的数据结构，最常见的是 B 树（B-tree）。原理和书末的"关键词索引"一样：不用逐页翻找，查一下索引就知道在第几页。

```sql
CREATE INDEX idx_photos_sha ON photos(sha256);
```

- 主键和 UNIQUE 约束会自动建立索引；
- 经常出现在 WHERE、JOIN ... ON、ORDER BY 里的列，适合建索引；
- 索引不是越多越好：它要占用额外空间，而且每次插入、更新数据时都要同步更新索引，会让写入变慢；
- 用 EXPLAIN（SQLite 中是 EXPLAIN QUERY PLAN）可以检查查询有没有用上索引。

GIS 中的空间索引（spatial index）是同样的思想，只不过用的是 R 树（R-tree）这种按空间范围组织的结构（见第四部分）。

## 2.7 安全（security）

**永远不要用字符串拼接的方式把用户输入放进 SQL。**

```plain
string formatting builds: SELECT COUNT(*) FROM photos WHERE flight_id = 'F01' OR '1'='1'
-> rows matched: 1200 (every row: the filter was bypassed)
parameterised query with ?  -> rows matched: 0 (input treated as a plain value)
```

用户输入了一段精心构造的文本 F01' OR '1'='1，拼进 SQL 后，条件变成了"恒为真"，筛选被完全绕过。如果这是一个登录验证，攻击者就能不用密码直接登录；
如果拼进去的是 DELETE，后果更严重。这叫**SQL 注入（SQL injection）**，是最经典的网络安全漏洞之一。

正确做法是参数化查询（parameterized query），用 ?（SQLite）或 %s（MySQL 的 Python 驱动）作为占位符，把值单独传进去：

```python
cur.execute("SELECT * FROM photos WHERE flight_id = ?", (user_input,))   # 正确
cur.execute(f"SELECT * FROM photos WHERE flight_id = '{user_input}'")    # 危险
```

这样数据库会把输入当作纯粹的值来处理，永远不会把它当成 SQL 代码执行。

## 2.8 SQL方言（dialects）

SQL 有国际标准（ISO/IEC 9075），但各个数据库都有自己的扩展，叫方言。核心的 SELECT、JOIN、GROUP BY 基本通用，差异主要在细节上：

| 功能 | SQLite | MySQL | PostgreSQL |
| :--- | :--- | :--- | :--- |
| 自增主键 | INTEGER PRIMARY KEY | INT AUTO_INCREMENT PRIMARY KEY | SERIAL 或 GENERATED ... AS IDENTITY |
| 取前 N 条 | LIMIT 10 | LIMIT 10 | LIMIT 10 |
| 参数占位符（Python 驱动） | ? | %s | %s |
| 类型检查 | 宽松（"类型亲和性"） | 较严格 | 严格 |
| 字符串拼接 | 'a' \|\| 'b' | CONCAT('a', 'b') | 'a' \|\| 'b' |

# 3. SQLite、MySQL 与 PostgreSQL

## 3.1 两种架构

嵌入式（embedded）数据库，以 SQLite 为代表：

- 数据库就是一个文件，没有单独运行的服务器进程；
- 程序直接调用 SQLite 库来读写这个文件；
- 适合单机程序、手机 App、个人数据分析、中小规模的数据管理。

客户端-服务器（client-server）数据库，以 MySQL 和 PostgreSQL 为代表：

- 数据库作为一个服务一直运行在服务器上，监听网络端口（MySQL 默认 3306，PostgreSQL 默认 5432）；
- 程序作为客户端，通过网络连接，提供用户名和密码登录；
- 适合多人同时读写、需要权限管理的网站后台和企业系统。

## 3.2 MySQL

MySQL 是世界上使用最广泛的开源关系型数据库之一，1995 年诞生，现在由 Oracle 公司维护。
它是经典网站技术栈 LAMP（Linux + Apache + MySQL + PHP）中的 M，大量网站后台都用它。
它的默认存储引擎是 InnoDB，支持事务和外键。社区还有一个由 MySQL 原作者主导的分支，叫 MariaDB，两者高度兼容。

版本情况：MySQL 现在采用两条发布线并行的模式，一条是长期支持版（LTS），另一条是创新版（Innovation）。
按照官方的发布计划，大约每两年开启一个新的 LTS 系列，8.4.x 和 9.7.x 都属于这一类。
每个 LTS 系列都遵循 Oracle 的终身支持政策：先提供 5 年标准支持（premier support），再提供 3 年延长支持。
做学习或项目时，选择 8.4 LTS 或更新的 LTS 版本比较稳妥。

用 Python 连接 MySQL 的写法：

```python
import mysql.connector                     # pip install mysql-connector-python

con = mysql.connector.connect(host="localhost", port=3306,
                              user="fuxin", password="...", database="uavqc")
cur = con.cursor()
cur.execute("""
    CREATE TABLE IF NOT EXISTS photos (
        id        INT AUTO_INCREMENT PRIMARY KEY,
        filename  VARCHAR(255) NOT NULL UNIQUE,
        size_mb   DECIMAL(6, 2) NOT NULL CHECK (size_mb > 0)
    ) ENGINE=InnoDB
""")
cur.execute("SELECT filename FROM photos WHERE size_mb > %s ORDER BY size_mb DESC", (8.8,))
print(cur.fetchall())
con.close()
```

可以看到，除了连接方式、自增写法和 %s 占位符，SQL 本身和 SQLite 几乎一样。

## 3.3 PostGIS: GIS 领域的首选

PostgreSQL（常简称 Postgres）同样开源，功能更全面，对 SQL 标准的遵循也更严格。
它在 GIS 领域的地位特别重要，原因在于 PostGIS 扩展：它给 PostgreSQL 加上了完整的空间数据类型、空间索引和几百个空间分析函数，是开源 GIS 世界的事实标准。
QGIS、GeoServer 都能直接连接 PostGIS。
ArcGIS 也支持它：在 PostgreSQL 中，ArcGIS 既能使用 PostGIS 的 geometry 和 geography 类型，也能使用 Esri 自己的 ST_Geometry 类型。
MySQL 虽然也有空间数据类型，但功能比 PostGIS 少很多，而且不能用来建 ArcGIS 的企业级地理数据库。
所以在 GIS 场景中，服务器数据库一般优先选 PostgreSQL + PostGIS。

## 3.4 三者对比

| | SQLite | MySQL | PostgreSQL（+ PostGIS） |
| :--- | :--- | :--- | :--- |
| 架构 | 嵌入式，一个文件 | 客户端-服务器 | 客户端-服务器 |
| 安装 | 不需要，Python 自带 | 需要安装并运行服务 | 需要安装并运行服务 |
| 并发写入 | 同一时刻只允许一个写入者 | 多用户并发 | 多用户并发 |
| 用户和权限 | 无（靠文件系统权限） | 完善 | 完善 |
| 空间功能 | SpatiaLite 扩展，或 GeoPackage | 基础的空间类型 | PostGIS，最强大 |
| ArcGIS 企业级地理数据库 | 不支持（但移动地理数据库基于 SQLite） | 不支持 | 支持 |
| 典型用途 | 单机程序、移动端、个人项目 | 网站后台 | GIS 服务器、空间数据中心 |

*选择建议：个人项目和单机工具用 SQLite；需要多人同时访问、做成服务时，GIS 项目选 PostgreSQL + PostGIS，普通网站后台可以选 MySQL。*

# 4. 空间数据库（spatial database）

一个关系型数据库要变成空间数据库（spatial database），需要增加四样东西：

- 几何数据类型（geometry type）：一列专门存点、线、面，内部通常以 WKB（Well-Known Binary）等二进制格式保存；
- 空间参考（spatial reference）：记录坐标属于哪个坐标系，通常用 EPSG 代码标识，例如 WGS 84 是 EPSG:4326；
- 空间索引（spatial index）：用 R 树等结构，按每个要素的外包矩形组织数据，快速找出"落在某个范围里"的要素；
- 空间函数（spatial functions）：比如求交、缓冲区、距离。OGC 制定的简单要素（Simple Features）标准规定了这些函数的名称，通常以 ST_ 开头（ST 是 Spatial Type 的缩写）。

## 4.1 GeoPackage

GeoPackage（.gpkg）是 OGC 制定的开放标准格式，它本身就是一个 SQLite 数据库。

```plain
tables inside the .gpkg file:
  - gpkg_contents              ← 图层目录：有哪些图层、范围是多少
  - gpkg_geometry_columns      ← 哪一列存的是几何、是什么类型
  - gpkg_spatial_ref_sys       ← 坐标系定义
  - photos                     ← 真正的数据表
  - rtree_photos_geom ...      ← R 树空间索引（几张表）
  ...

gpkg_geometry_columns:  photos | geom | POINT | 4326
one geometry value is a BLOB of 29 bytes, starting with b'GP' (GeoPackage binary header 'GP')
```

所谓"空间数据库"，就是普通的数据库表 + 一列二进制的几何数据 + 几张记录坐标系和索引的辅助表。属性部分仍然可以用普通 SQL 查询：

```plain
SELECT qc_status, COUNT(*) FROM photos GROUP BY qc_status   →   fail 172, pass 1028
```

空间范围查询则会用到 R 树索引：

```plain
bbox query (13.395, 55.685, 13.405, 55.695): 396 photos, flights = ['F03']
```

给定一个矩形范围，很快就找出了落在 Revinge 试验场的 396 张照片，它们全部来自 F03 这次飞行。

## 4.2 PostGIS 中的空间 SQL

在 PostGIS 中，空间分析可以直接写成 SQL。比如"找出距离控制点 50 米以内、并且质检合格的照片":

```sql
SELECT p.filename, ST_Distance(p.geom::geography, c.geom::geography) AS dist_m
FROM photos AS p
JOIN control_points AS c ON c.id = 'GCP_07'
WHERE p.qc_status = 'pass'
  AND ST_DWithin(p.geom::geography, c.geom::geography, 50)   -- 50 米以内
ORDER BY dist_m;
```

空间连接（spatial join）也只是把 JOIN 的条件换成空间关系：

```sql
-- 统计每个行政区内的照片数量
SELECT d.name, COUNT(p.*) AS n_photos
FROM districts AS d
LEFT JOIN photos AS p ON ST_Contains(d.geom, p.geom)
GROUP BY d.name;
```

ArcGIS 里用的"按位置选择"和"空间连接"工具，背后做的就是这类查询。

# 5. Geodatabase（地理数据库）

Geodatabase 是 Esri 为 ArcGIS 设计的原生数据格式。理解它的关键是分清两个层面：

- 数据模型（data model）：Geodatabase 定义了 GIS 数据如何组织，包括有哪些数据集类型、它们之间有什么规则和关系；
- 物理存储（physical storage）：这些数据实际存在哪里。前面的图画的就是这一点：同一个"地理数据库"概念，可以落在 Access 文件、Esri 自有的文件格式、SQLite 或服务器数据库上。

## 5.1 Geodatabase 里能存什么

| 元素 | 英文 | 说明 |
| :--- | :--- | :--- |
| 要素类 | feature class | 同一几何类型（点、线、面）的要素集合，带属性表，相当于"图层"的数据本体 |
| 要素数据集 | feature dataset | 文件夹一样的容器，里面的要素类必须使用同一坐标系；拓扑、网络数据集等需要放在要素数据集里 |
| 表 | table | 没有几何信息的普通属性表 |
| 栅格数据集 | raster dataset | 影像、DEM 等栅格数据 |
| 镶嵌数据集 | mosaic dataset | 管理大量影像的目录，可以动态镶嵌显示，遥感中很常用 |
| 关系类 | relationship class | 定义表之间的关系，相当于外键 |
| 属性域 | domain | 限制字段的取值范围或可选值，相当于 CHECK 约束 |
| 子类型 | subtype | 在同一个要素类中划分小类，各自可以有不同的默认值和属性域 |
| 拓扑 | topology | 定义空间规则，比如"地块之间不能重叠""道路必须连通" |
| 网络数据集 | network dataset | 用于路径分析、服务区分析（背后就是 Dijkstra 这类算法） |
| 属性规则 | attribute rules | 自动计算字段或校验数据的规则 |

可以发现，Geodatabase 的很多功能，比如关系类、属性域、子类型，正好对应关系型数据库的外键和约束，只是 Esri 用 GIS 的语言重新包装，并加上了拓扑、网络这些空间特有的功能。

## 5.2 四种Geodatabse

① 个人地理数据库（Personal Geodatabase, .mdb）——已淘汰

它是单用户的地理数据库，底层使用 Microsoft Jet 格式，全部内容保存在一个扩展名为 .mdb 的 Microsoft Access 文件中，大小上限为 2 GB。
实际上远没到 2 GB 就会出问题：Esri 的旧版帮助文档指出，一个 Access 数据库通常超过 250 到 500 MB 时，性能就会开始明显下降。

它在 ArcGIS Pro 中完全不受支持。原因是技术层面的：支撑它的 Microsoft Jet 4.0 引擎已经被微软弃用，而且这些库没有 64 位版本，而 ArcGIS Pro 是 64 位程序。
目前在 Pro 中唯一能做的，是通过 OLE DB 只读地查看其中的属性表：这种方式不能在 Pro 中新建、修改或删除 .mdb 里的数据。

② 文件地理数据库（File Geodatabase, .gdb）——单机首选

文件地理数据库是随 ArcGIS 9.2 在 2006 年底推出的，它相比个人地理数据库功能更多、容量更大、速度更快。
它的形式是操作系统里的一个文件夹，名字以 .gdb 结尾，里面每个数据集由若干个文件组成。
容量方面：整个文件地理数据库的大小没有上限；单个表或要素类默认上限为 1 TB，借助配置关键字可以改为 4 GB 或扩展到 256 TB。

它可以在不同操作系统之间使用，ArcGIS Pro 用户都可以免费创建。开源的 GDAL/OGR（以及基于它的 QGIS、geopandas）也能读取，较新版本的 GDAL 还能写入。

③ 移动地理数据库（Mobile Geodatabase, .geodatabase）

它基于 SQLite，所有内容存在一个扩展名为 .geodatabase 的单个文件里。
从 ArcGIS Pro 2.7 开始，Esri 把它推广到软件的各个界面中，使用体验向文件地理数据库和企业级地理数据库看齐。
它的一个好处是开放：由于底层的 SQLite 本身不需要许可，所以用 SQL 访问移动地理数据库中的数据不需要任何许可证。
不过要注意，Esri 警告说，**如果直接用 SQL 修改移动地理数据库中数据集的数据或结构，可能会破坏地理数据库的模式**。
也就是说，用 SQL 读取没问题，但编辑应该通过 ArcGIS 进行。它主要用于和 ArcGIS 移动应用、ArcGIS Maps SDK 之间交换数据。

④ 企业级地理数据库（Enterprise Geodatabase）

它建立在服务器数据库之上，支持多用户同时编辑、版本管理（versioning）、归档历史记录、精细的权限控制，是政府部门和大企业 GIS 数据中心的标准方案。
ArcGIS Pro 支持在 Oracle、Microsoft SQL Server、IBM Db2、PostgreSQL 和 SAP HANA 上创建企业级地理数据库。
注意这个列表里没有 MySQL。如果项目需要 ArcGIS 企业级地理数据库，就不能选 MySQL 作为底层数据库。

## 5.3 .gdb 与 .mdb 的详细对比

| 维度 | 个人地理数据库 .mdb | 文件地理数据库 .gdb |
| :--- | :--- | :--- |
| 推出时间 | 早期 ArcGIS Desktop（8.x 时代） | ArcGIS 9.2（2006 年） |
| 物理形式 | 一个 Microsoft Access 文件 | 一个文件夹，里面有许多文件 |
| 底层技术 | Microsoft Jet 数据库引擎 | Esri 自己设计的文件格式 |
| 容量上限 | 整个数据库 2 GB（几百 MB 后性能就明显下降） | 整个数据库无上限；单个数据集默认 1 TB，最大 256 TB |
| 性能 | 较慢 | 快得多，可处理上亿个要素 |
| 操作系统 | 只能在 Windows 上使用 | 跨平台 |
| 编辑锁 | 锁住整个数据库 | 按表加锁，可以同时编辑不同的要素类 |
| 能否用 Access 直接打开 | 能（但直接修改有破坏地理数据库结构的风险） | 不能 |
| ArcGIS Pro 支持 | 不支持，只能通过 OLE DB 只读查看属性表 | 完全支持 |
| 当前状态 | 已淘汰 | 单机工作的推荐格式 |

**.mdb 是早期基于 Microsoft Access 的旧格式，容量小、只能在 Windows 上用、ArcGIS Pro 已不支持；
.gdb 是取代它的文件夹式格式，容量大、性能好、跨平台，是目前单机 GIS 工作的标准格式。**

⚠️：在 Windows 的文件管理器里，.gdb 看起来是一个文件夹，里面是一堆名字很奇怪的文件（如 a00000001.gdbtable）。
千万不要在文件管理器里直接修改、删除或拷贝其中的单个文件，那样会损坏整个数据库。
要复制或移动，就把整个 .gdb 文件夹作为一个整体操作，或者在 ArcGIS 的目录窗格中操作。

## 5.4 老的 .mdb 数据怎么迁移

如果你从以前的项目、老师或单位那里拿到 .mdb 数据：

1. 还能使用 ArcMap 时：在 ArcMap 中把 .mdb 中的数据导出或复制到一个 .gdb 中，再在 Pro 中使用。
   Esri 在 2026 年 1 月更新的技术文档中，给出的正是"先在 ArcMap 中把数据转存到文件地理数据库"的方法。

2. 没有 ArcMap 时：可以使用 ArcGIS Data Interoperability 扩展模块，或者尝试用 GDAL 的 PGeo 驱动读取（在 Windows 上需要安装 Access 驱动），再导出成 .gdb 或 GeoPackage。
3. 只需要属性表时：在 ArcGIS Pro 中建立 OLE DB 连接，只读地查看表格数据。

# 6. ArcCatalog 与 ArcGIS Pro 的目录窗格

## 6.1 什么是ArcCatalog

ArcCatalog 是 ArcGIS Desktop（ArcMap 时代）中专门用来管理数据的独立程序，作用类似一个"GIS 数据的文件管理器"

- 浏览文件夹、地理数据库、数据库连接；
- 新建地理数据库、要素数据集、要素类、表；
- 复制、粘贴、删除、重命名数据集（并且能正确处理 shapefile 的多个附属文件和 .gdb 的内部结构）；
- 查看和编辑元数据（metadata）；
- 设置字段、属性域、子类型、索引等属性；
- 运行地理处理工具。

包括 ArcMap、ArcCatalog 在内的 ArcGIS Desktop，从 2024 年 3 月 1 日起进入"成熟支持"阶段，这意味着它不再获得功能更新、补丁和热修复。
Esri 官方博客确认，从 2026 年 3 月 1 日起，ArcGIS Desktop（包括 ArcMap）已正式退役。

所以，ArcCatalog 现在只有历史意义。在很多教材、旧教程和论文中还会经常看到它，但新的工作都应该在 ArcGIS Pro 中完成。

## 6.2 ArcGIS中的功能

ArcGIS Pro 没有单独的"Catalog 程序"，数据管理功能被整合进了主程序：

| ArcCatalog 时代 | ArcGIS Pro 中的对应 |
| :--- | :--- |
| ArcCatalog 独立程序 | 目录窗格（Catalog pane）：停靠在侧边，随时可用；目录视图（Catalog view）：在主窗口中打开，适合大量的数据管理工作 |
| 文件夹连接 | 工程（.aprx）中的文件夹连接 |
| 新建个人地理数据库 | 不再可用，改为新建文件或移动地理数据库 |
| 数据库连接（.sde 文件） | 同样使用 .sde 连接文件 |
| 元数据编辑 | 目录视图中的元数据选项卡 |
| ArcToolbox | 地理处理窗格（Geoprocessing pane） |

ArcCatalog 中的大部分操作，在 ArcGIS Pro 中都可以用 arcpy 写成脚本，批量自动执行。下面是一个示意：

```python
import arcpy

folder = r"C:\Projects\UAV"
arcpy.management.CreateFileGDB(folder, "uavqc.gdb")                  # 新建文件地理数据库
gdb = folder + r"\uavqc.gdb"

sr = arcpy.SpatialReference(4326)                                   # WGS 84
arcpy.management.CreateFeatureclass(gdb, "photos", "POINT", spatial_reference=sr)
arcpy.management.AddField(gdb + r"\photos", "filename", "TEXT", field_length=64)
arcpy.management.AddField(gdb + r"\photos", "size_mb", "DOUBLE")

# 用插入游标写入要素
with arcpy.da.InsertCursor(gdb + r"\photos", ["filename", "size_mb", "SHAPE@XY"]) as cur:
    cur.insertRow(["DJI_0001.JPG", 8.43, (13.21, 55.71)])

# 用 SQL 条件读取：where_clause 就是 SQL 的 WHERE 子句
with arcpy.da.SearchCursor(gdb + r"\photos", ["filename", "size_mb"],
                           where_clause="size_mb > 8.8") as cur:
    for row in cur:
        print(row)

arcpy.env.workspace = gdb
print(arcpy.ListFeatureClasses())                                   # 列出所有要素类
```

可以看到，ArcGIS 里"按属性选择"对话框中填写的表达式，以及 arcpy 里的 where_clause，本质上都是 SQL 的 WHERE 子句。
学会 SQL，在 ArcGIS 中做属性查询也会顺手很多。

# 7. 常见的GIS数据格式的选择

| 格式 | 本质 | 优点 | 缺点 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| Shapefile（.shp） | 一组文件（.shp、.shx、.dbf、.prj 等，至少 3 个） | 几乎所有软件都支持 | 单个文件上限 2 GB；字段名最多 10 个字符；一个文件只能存一个图层；不支持属性域等规则 | 简单的数据交换 |
| 文件地理数据库（.gdb） | Esri 的文件夹格式 | 功能完整，性能好，支持拓扑、网络、属性域等 | 主要在 ArcGIS 生态中使用 | 用 ArcGIS 做单机项目 |
| GeoPackage（.gpkg） | SQLite 数据库（OGC 开放标准） | 一个文件可放多个矢量和栅格图层；开放标准，QGIS 默认格式；ArcGIS 也支持 | 不支持 Esri 的高级行为（拓扑、网络数据集等） | 跨软件交换、开源工作流 |
| 移动地理数据库（.geodatabase） | SQLite 数据库 | 单个文件，支持大部分 Geodatabase 行为 | 主要用于 ArcGIS 生态 | 离线移动采集，与 ArcGIS 应用交换 |
| PostgreSQL + PostGIS | 服务器数据库 | 多用户、可扩展、空间 SQL 最强大 | 需要部署和维护服务器 | 团队协作、Web GIS 后台 |

- 在 ArcGIS Pro 里做项目时，用 .gdb；
- 要发给使用 QGIS 的同学，或者用 Python（geopandas）处理时，用 GeoPackage，它可以完全替代 shapefile；
- 尽量不再新建 shapefile；
- 遇到旧的 .mdb，尽快迁移到 .gdb 或 GeoPackage。

#### 问1：.gdb 和 .mdb 有什么区别？

.mdb 是个人地理数据库，底层是 Microsoft Access 的 Jet 引擎，整个数据库是一个文件，上限 2 GB，而且几百 MB 后就会明显变慢，只能在 Windows 上使用。由于 Jet 引擎已被微软弃用、没有 64 位版本，ArcGIS Pro 不支持它，只能只读查看属性表。.gdb 是 2006 年 ArcGIS 9.2 推出的文件地理数据库，以文件夹形式存储，数据库整体没有大小上限，单个数据集默认 1 TB、最大可到 256 TB，性能更好、跨平台，按表加锁，是目前单机 GIS 工作的标准格式。所以遇到旧的 .mdb 数据，我会先把它迁移到 .gdb 或 GeoPackage。

#### 问2：SQLite 和 MySQL 怎么选？

SQLite 是嵌入式数据库，一个文件就是一个库，不需要服务器，适合单机程序和个人数据管理，但同一时间只允许一个写入者。MySQL 是客户端-服务器数据库，支持多用户并发读写和权限管理，适合网站后台和多人系统。如果是 GIS 项目需要服务器数据库，我会优先考虑 PostgreSQL 加 PostGIS，因为它的空间功能最完善，而且 ArcGIS 的企业级地理数据库支持 PostgreSQL，不支持 MySQL。

#### 问3：空间数据库和普通数据库有什么区别？

空间数据库是在关系型数据库的基础上，增加了几何数据类型、坐标参考系、R 树这类空间索引，以及以 ST_ 开头的空间函数。比如 GeoPackage 本身就是一个 SQLite 数据库，几何以二进制形式存在一列里，另外有几张辅助表记录坐标系和空间索引，属性仍然可以用普通 SQL 查询。

# 小结

小结
- 数据库用表组织结构化数据，通过主键、外键和约束保证数据正确，通过索引加速查询，通过事务保证写入要么全部成功、要么全部失败（ACID）；
- SQL 是声明式语言，核心是 SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY，注意它的执行顺序；写程序时一定要用参数化查询，防止 SQL 注入；
- SQLite 是单文件的嵌入式数据库，MySQL 和 PostgreSQL 是客户端-服务器数据库；GIS 领域的服务器数据库首选 PostgreSQL + PostGIS；
- 空间数据库 = 普通数据库 + 几何类型 + 坐标系 + 空间索引 + 空间函数；GeoPackage 就是一个带空间表的 SQLite 数据库；
- Geodatabase 是 Esri 的数据模型，可以存储在四种介质上：已淘汰的 .mdb（Access 文件）、单机首选的 .gdb（文件夹）、基于 SQLite 的移动地理数据库，以及建立在 Oracle、SQL Server、PostgreSQL 等之上的企业级地理数据库；
- ArcCatalog 已经随 ArcGIS Desktop 在 2026 年 3 月 1 日正式退役，它的功能由 ArcGIS Pro 的目录窗格和目录视图以及 arcpy 取代。

