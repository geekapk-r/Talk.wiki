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
> 在合适的地方也可以使用 _Markdown 引用_ 添加额外 __注意事项__

+ 数据库字段的英文单词的 __单复数__ 问题： _数据库表_ 使用 __复数__，_其他_ 则使用 __单数__
+ 有可能为字段添加所存储数据模式描述的，则添加描述，如： `install_url`、`icon_url`、`parent_category`
+ 记录 _创建时间_ 和 _更新时间_ 的字段使用命名 `created_at` 和 `updated_at`
+ _RDBMS_ 对象引用字段使用 _所引用对象单数名称_ 为名称，如 `user`、`app`
+ _Postgres_ 中，可能为 `NULL` 的字段在 _Rust_ 中表示为 `Option<T>`
+ 关于排行所用自动生成字段的问题，必须加 `_num`
+ 仔细检查 `database migration up/down、rust struct` 中字段和表的名称是否对应
+ 在数据结构中合理的增加 __限制__，如 _版本名长度_ 限制
+ 其实这个文档是很 ~~可爱~~ 的 (´・ω・`)

## 额外定义

### 通知

GeekApk 里，_通知_ 作为一种对 _用户_ 的提醒而存在，一般在 __动作执行后__ 直接保存等待用户阅读，GeekApk 中有这些通知：
+ _用户_ 的 _评论_ 被 __回复__ 的通知
+ _用户_ 被 `@` __提到__ 的通知
+ _用户_ 被 _用户_ __跟随__ 的通知 
+ _用户_ 的 _评论_ 被 __星标__ 的通知

### Timeline（时间线）

类似 _GitHub_，GeekApk 也会记录每个 _用户_ 的公开活动并允许所有人自由查询，这个特性被称为 __Timeline（时间线）__
+ _用户_ __Follow__ 了某个 _用户_
+ _用户_ __Star__ 了某个 _评论_
+ _用户_ __创建了__ 某个 _评论_
+ _用户_ __更新了__ 某个 _评论_
+ _用户_ __发布了__ 某个 _应用_
+ _用户_ __发布了__ 某个 _应用_ 的 _更新_
+ _用户_ __删除了__ 某个 _应用_
+ _用户_ __Star__ 了某个 _应用_

### WebSocket API

_WebSocket_ 为 GeekApk 提供了即使推送的特性，除此之外还有查询 __WebSocket 在线__ 和发送 __即时消息__ 的能力

GeekApk 服务会把 _WebSocket_ 服务开在 _2333_ 端口上，要建立连接 _URL_ 使用以下格式：

`wss://api.geekapk.org/:uid/:passhash`

由于推送和送信服务只对 __已登录用户__ 有意义，WebSocket __必须__ 先验证身份才可以连接

~~其实这个是可以有状态机描述的，我不想写，这文档也很明了了~~

#### 发送

+ `o` 以查询 _WebSocket_ 在线人数，服务器会返回一个 __短整数__(smallint) 的字符串表示如 `12`、`322`、`0`
+ `o?` + 以分号 `','` 切分的 _UID_ __短整数__ 列表以查询目标用户是否在线，服务器返回以 `'*'` 打头的 `0` 和 `1` 组成的在线状态字符串，其长度等于 _UID 列表_ 的长度，与 UID 列表对应位置的 UID 对应，如 发送 `o?12,32,43,32,43` 接收 `*01010`
+ `uid:message` 以向 _UID_ 发送一条消息，若不在线即收到发送错误

#### 接收

+ 可能是一个数字字符串，代表 `o` 的查询结果
+ 可能是一个以 `'*'` 打头的字符串，代表 `o?` 的查询结果
+ 可能是一个包含 `':'` 的字符串，在 `':'` 前的部分为发送者 _UID_，后面的部分为 _消息_
+ 可能是一个值等于 `ERROR` 的字符，代表发送操作出现错误

### WebHooks

GeekApk 可以与 _第三方服务_ 进行 __集成__，服务端使用的支持方式就是 _WebHooks_

_WebHooks_ 可以让 GeekApk 服务器在进行某种操作后 __通知__ 外部服务进行相应的处理

GeekApk 目前支持 __2__ 种 _WebHook_
+ __replyToMessage__ 在回复指定 _评论_ 时触发
+ __commentApp__ 在回复指定 _应用_ 时触发

GeekApk 服务器内部使用 _环境变量_ 存储 _WebHooks_ 设置，同时，要应用新 _WebHooks_ 设置需要 __重启服务器__

```ruby
WEBHOOKS='replyToMessage:2333:https://bar.org/bot;commentApp:23:https://geekbot.com/webhook;'
```

触发时 GeekApk 服务器使用 `POST` 为 _HTTP 方法_，相应 _对象_ 的 _ID_ 为 _POST body_ 请求目标地址，如果失败只会被记录在服务程序的 _错误输出_ 里

### 身份验证和权限管理

## 后端数据结构

## PostgreSQL

## 对应的 _Rust_ 结构

## RESTFul API

## RESTFul JSON 对象