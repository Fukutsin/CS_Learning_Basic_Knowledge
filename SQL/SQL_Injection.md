<img width="2720" height="1200" alt="sql_injection_concat_vs_parameterized" src="https://github.com/user-attachments/assets/5ee7afed-32b5-457c-bbaa-4b9b50ef92b7" />
# 1. 定义

SQL 注入是指：程序把用户输入的内容直接拼接进 SQL 语句，攻击者就可以在输入中夹带一段精心构造的 SQL 片段，
让数据库把这段本应只是"数据"的内容，当成"代码"执行，从而绕过检查、读取或篡改本不该接触的数据。

根本原因只有一个：代码和数据混在同一段文本里，数据库分不清哪部分是程序员写的指令、哪部分是用户填的内容。

#### 例1: 登录绕过

一个有漏洞的登录检查：

```python
sql = f"SELECT username, role FROM users WHERE username = '{username}' AND pw_hash = '{h(password)}'"
```

正常使用时没有任何问题：

```plain
user='budi'  pw='lund2026'  -> ('fuxin', 'editor')    ← 密码正确，登录成功
user='budi'  pw='wrong'     -> None                   ← 密码错误，拒绝
```

但如果用户名填的是 admin' --：

```plain
user="admin' --"  pw='anything'  -> ('admin', 'admin')   ← 没有密码，却以管理员身份登录了
SQL actually executed:
  SELECT username, role FROM users WHERE username = 'admin' --' AND pw_hash = 'ee0874170b7f6f32'
```

逐步拆解：

1. 输入中的单引号 ' 提前闭合了程序写的那个字符串；
2. -- 在 SQL 中表示注释，它后面的内容全部被忽略；
3. 于是密码检查 AND pw_hash = ... 整个被注释掉了，条件只剩下 username = 'admin'。

改用参数化查询后，同样的输入返回 None：数据库只会去找"用户名恰好叫 admin' -- 的用户"，当然找不到。

#### 例 2：通过 UNION 读取其他表

一个按飞行编号搜索照片的功能：

```python
sql = f"SELECT filename, size_mb FROM photos WHERE flight_id = '{term}'"
```

正常输入 F02 返回 10 张照片。但如果输入的是一段以 UNION SELECT 结尾的特殊文本，结果变成了：

```plain
[('admin', '88d3ff09991bae39'), ('fuxin', '130098b0e91c3c74'), ('guest', '84983c60f7daadc1')]
```

一个"查照片"的功能，返回了用户表里所有的用户名和密码哈希。UNION 的作用是把两个查询的结果合并在一起。攻击者先让原来的条件查不到任何照片，再把另一张表的查询"接"在后面，结果就混进了本不该出现的数据。只要列数对得上，数据库中任何一张表都可能被这样读出来。

参数化之后，同样的输入只会被当作一个奇怪的飞行编号，返回空结果。

#### 例 3：只转义引号是不够的

有人会想：既然问题出在单引号上，那把用户输入中的 ' 都转义掉（替换成 ''）不就行了？

```python
escaped = str(photo_id).replace("'", "''")
sql = f"SELECT id, filename FROM photos WHERE id = {escaped}"
```

问题是，这个值放在了数字位置上，两边没有引号，攻击者根本不需要用引号：

```plain
input '5'         -> 1 row
input '5 OR 1=1'  -> 30 rows   SQL: SELECT id, filename FROM photos WHERE id = 5 OR 1=1
```

转义引号在这里毫无作用，整张表都被返回了。这说明靠自己写规则去"清洗"输入是靠不住的：你需要考虑引号、数字、注释符、编码方式、不同数据库方言的各种细节，只要漏掉一种情况，防线就失效。

正确的做法是：先用 int() 确认输入真的是整数（"5 OR 1=1" 会直接被拒绝），再用参数化查询传入。

#### 例 4: 表名和列名不能用参数，要用白名单

假设用户可以选择"按哪一列排序"。参数占位符 ? 只能代替"值"，不能代替表名、列名这类"标识符（identifier）"：

```plain
ORDER BY ? with 'size_mb' runs, but sorts by a constant string
```

这条语句不会报错，但它实际上是"按一个常量字符串 'size_mb' 排序"，等于没有排序。

这种情况的正确做法是白名单（whitelist）：只允许事先列好的几个列名，其他一律拒绝。

```python
ALLOWED_SORT = {"filename", "size_mb", "flight_id"}
if sort_by not in ALLOWED_SORT:
    raise ValueError(f"cannot sort by {sort_by!r}")
sql = f"SELECT filename FROM photos ORDER BY {sort_by}"     # 已经确认是合法列名，才拼接
```

```plain
whitelist, 'size_mb'     -> 正常排序
whitelist, crafted input -> rejected: cannot sort by 'size_mb; DROP TABLE photos'
```

#### 例 5：多条语句（堆叠查询）

如果输入中含有分号，就可能在原来的查询后面再"堆"一条新语句，比如 DROP TABLE（删表）。
著名的网络漫画 xkcd 第 327 期 "Exploits of a Mom" 讲的就是这个：一位母亲给孩子起名叫 Robert'); DROP TABLE Students;--，结果学校的学生数据库被删了。
程序员圈子里常用 "Little Bobby Tables" 来指代 SQL 注入。

Python 的 sqlite3 在这一点上有一道保护：

```plain
execute()       -> refused: You can only execute one statement at a time.
executescript() -> ran everything; tables left in that database: []
```

execute() 一次只允许执行一条语句，所以堆叠的 DROP TABLE 被拒绝了；但 executescript() 会执行文本中的所有语句，表真的被删掉了。
所以绝对不要把任何用户输入传给 executescript()。
另外要注意，这道保护只能挡住"多语句"这一种手法，例 1 到例 3 的注入在 execute() 下照样成功，它不能替代参数化查询。
不同数据库驱动的行为也不一样，有的驱动默认允许多语句。

# 2. SQL 注入的类型

了解分类，有助于理解为什么"看不到报错"不等于"没有漏洞"：

| 类型 | 英文 | 特点 |
| :--- | :--- | :--- |
| 带内注入 | in-band | 结果直接显示在页面或返回值中，最直观。例 2 的 UNION 就属于这一类；另一种是利用数据库的报错信息（error-based）来获取数据 |
| 盲注 | blind | 页面不显示查询结果，但攻击者可以通过页面的细微差别（比如"有结果"和"无结果"两种状态，即 boolean-based），或者响应时间的长短（time-based），一点一点地推断出数据。所以不返回数据的接口同样可能有漏洞 |
| 带外注入 | out-of-band | 让数据库把数据通过其他渠道（如网络请求）发送出去，较少见 |
| 二阶注入 | second-order | 恶意内容先被安全地存进数据库，之后另一段程序把它取出来再拼接进新的 SQL 时才被触发。所以"来自自己数据库的数据"也不能默认可信 |

危害:

- 数据泄露：读取用户名、密码哈希、个人信息、未公开的数据；
- 绕过身份验证：像例 1 那样，不需要密码就能登录；
- 篡改和删除数据：修改记录、删除整张表；
- 进一步控制服务器：在某些配置不当的数据库中，可能借此读写服务器上的文件，甚至执行系统命令。

"注入"类漏洞长期列在 OWASP Top 10 中。OWASP 是一个专注于网络应用安全的非营利组织，它的 Top 10 是业界最常引用的十大 Web 安全风险清单。

# 3. 参数化查询（parameterized query）

也叫预处理语句（prepared statement），它的执行分为两步：

- 先编译结构：数据库拿到 SELECT ... WHERE name = ?，先解析出这条语句的完整结构："在 users 表中，按 name 这一列做相等比较"。此时 ? 只是一个占位的"空格子"；
- 再填入数值：用户输入通过单独的通道传进来，直接放进那个格子里。不管它里面有多少引号、OR、-- 或分号，语句的结构在第 1 步已经定死了，这些字符不会再被解析成 SQL 语法，只是一串普通的字符。

- 从机制上让数据永远不可能变成代码。这就是它比任何转义、过滤规则都可靠的原因。

- #### 防御措施（按重要性排列）

- | 优先级 | 措施 | 说明 |
| :--- | :--- | :--- |
| 1 | 参数化查询 | 所有"值"一律用占位符传入：SQLite 用 ?，MySQL / PostgreSQL 的 Python 驱动用 %s。这是最主要、最有效的防御 |
| 2 | 白名单 | 表名、列名、排序方向（ASC / DESC）等无法参数化的部分，只允许从预先定义的列表中选择 |
| 3 | 类型校验 | 应该是数字的输入，先转成 int 或 float；应该是日期的，先解析成日期。格式不对就直接拒绝 |
| 4 | 使用 ORM 或查询构建器 | 如 SQLAlchemy，它们默认使用参数化查询。但要注意，ORM 里如果写了原始 SQL 字符串拼接，照样有漏洞 |
| 5 | 最小权限原则（principle of least privilege） | 程序连接数据库所用的账号，只给它完成任务所需的最少权限。比如一个只读的查询功能，就用只有 SELECT 权限的账号，这样即使被注入，也删不了表 |
| 6 | 不向用户显示详细的数据库报错 | 详细错误信息只记录在日志里，对外只显示通用提示，避免给攻击者提供线索 |

#### 在 GIS 工作中的场景

SQL 注入并不只存在于网站开发里，GIS 工作中有很多地方也在拼接 SQL：

1. arcpy 的 where_clause。ArcGIS 中"按属性选择"、游标的筛选条件，本质上都是 SQL 的 WHERE 子句。
arcpy 的游标没有提供参数占位符，所以如果条件里要用到外部输入（比如从 CSV 或用户输入读来的飞行编号），就必须先校验：

```python
import re
import arcpy

flight_id = user_input
if not re.fullmatch(r"F\d{2}", flight_id):                  # 白名单格式：F 加两位数字
    raise ValueError(f"invalid flight id: {flight_id!r}")
field = arcpy.AddFieldDelimiters(fc, "flight_id")           # 正确处理字段名的引号
where = f"{field} = '{flight_id}'"                          # 已校验过格式，才拼接
with arcpy.da.SearchCursor(fc, ["filename"], where_clause=where) as cur:
    ...

min_size = float(size_input)                                # 数字：先转换类型
where = f"{arcpy.AddFieldDelimiters(fc, 'size_mb')} > {min_size}"
```

2. Web GIS 服务。ArcGIS 要素服务的 REST 查询接口有一个 where 参数，GeoServer 也支持类似的过滤条件。这些条件来自客户端，服务器端必须做好限制。如果你以后自己用 Flask、FastAPI 等搭建一个查询 PostGIS 的 Web 服务，就要严格按照上面的方法使用参数化查询。

3. 处理外业数据。比如野外采集的照片文件名、属性表中的地名，如果含有单引号（像 O'Brien Road 这样的英文地名很常见），直接拼接进 SQL 时，即使没有任何恶意，也会导致语句出错或查询结果不正确。这其实是"意外的 SQL 注入"，参数化查询同样能避免。

#### 问：什么是 SQL 注入？怎么防范？

SQL 注入是指程序把用户输入直接拼接进 SQL 语句，攻击者可以在输入中夹带 SQL 片段，让数据库把数据当成代码执行。比如在登录框的用户名里输入 admin' --，单引号闭合了字符串，两个短横线把后面的密码检查注释掉，就能不用密码登录。它的根本原因是代码和数据混在同一段文本里。
最有效的防范是参数化查询：SQL 的结构先由数据库编译确定，用户输入通过单独的通道作为值传入，无论里面有什么字符都不会被解析成语法。表名、列名这类不能参数化的部分用白名单限制；数字等输入先做类型校验；再配合最小权限的数据库账号，以及不向用户暴露详细报错。手工转义引号和过滤关键字都不可靠，比如在数字位置上注入根本不需要引号。

# 小结

- 本质：用户输入被拼接进 SQL，数据被当成代码执行；
- 手法：闭合引号、用注释截断后续条件、用 UNION 读取其他表、在数字位置直接追加条件、用分号堆叠新语句；看不到结果的接口也可能通过"盲注"被利用；
- 根本防御：参数化查询。它不是清洗输入，而是从机制上把代码和数据分开；
- 补充防御：标识符用白名单，输入做类型校验，数据库账号遵循最小权限原则，不暴露详细报错；
- 误区：手工转义、关键字黑名单、只做前端校验，都不能真正解决问题。

