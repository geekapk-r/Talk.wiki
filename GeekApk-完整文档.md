# Complete Documentation of Project GeekApk

这是 __GeekApk Project__ 的完整文档，包含：

#### 额外定义

+ _通知/Timeline_ 的 __定义__
+ __WebSocket API__
+ __WebHooks__ 支持
+ _身份验证_ 模式

#### API/数据结构

+ [Postgres](//postgresql.org) __表结构、限制和描述__ 文档
+ [JSON](//json.org) __RESTFul API 对象__ 文档
+ GeekApk __RESTFul API__ 文档
+ 使用 _PostgreSQL_ 语言编写的 __database migration__ 程序
+ [Diesel](//diesel.rs) Rust __Queryable, Insertable__ 数据结构定义

## 文档和设计标准

+ 应该尽可能符合 _GitHub Styled Markdown_ 语法规范，使用合适的中文文体并合理使用 _斜体_ __粗体__ `代码块` [链接](//example.org)
+ __粗体__ 在强调对象描述时使用、_斜体_ 在引用对象时使用、 `代码块` 在引用代码时使用、如果有必要，可以给 [资源](//example.org) 添加链接
+ 不应该有不正确的 __缩进、空格、大小写、全半角符号__，中文字符（非全角标点）和 _数字/英文字符_ 间必须添加空格

+ 数据库字段的英文单词的 __单复数__ 问题： _数据库表_ 使用 __复数__，_其他_ 则使用 __单数__
+ 有可能为字段添加所存储数据模式描述的，则添加描述，如： `install_url`、`icon_url`、`parent_category`
+ 记录 _创建时间_ 和 _更新时间_ 的字段使用命名 `created_at` 和 `updated_at`
+ 

## 额外定义

