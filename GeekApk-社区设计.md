## GeekApk 社区设计

这个 wiki 页面将帮助你认识 GeekApk 社区 [开始的内容设计](https://gist.github.com/duangsuse/a04ae068f01d00116dc235da8500652d) （这个版本和原本的设计有出入）

> 优秀的设计是 __简洁而明了的__，一切应该尽可能 __统一__，可能的特性虽然 __多__ 但底层表示 __不乱__，像一道彩虹，__不是__「满天都是花花绿绿杂乱的彩带」
是之前水平不够的原因 ~~（现在也一样）~~，真正的这种社区应该是 __尽可能简单的__，不过设计时添加了 __太多莫名其妙的特性__ 让她变得 __复杂不堪且难以理解__，我决定在此进行 __精简__，依然保留插件设计

__GeekApk__ 里主要还是有三大模型： __用户，应用，评论__
其他的都可以省掉 （__话题，头条，应用集，新闻__ 都可以是应用或评论）
另外还有必须要有的 __PM__，__收件箱__，__时间线__ 设计
模型里偏重 __星标，置顶，过滤，排序，推荐__

用户系统不开放注册，需要有人开 _issue 引荐_，~~一个特别不人性化但是实在没办法的事是密码是自动生成的
密码的分发和重置依赖第三方平台~~

## 用户

字段 | 类型 | 描述
:-- | :-- | :--
id | integer | 用户的 __唯一标识__
name | varchar | 用户名
alias | varchar | 用户名
email | varchar | 邮件
github | varchar | _GitHub_ 用户简名
super | integer | 超应用 __AID__
bio | varchar | 介绍
dev_bio | varchar | 开发者介绍
ctime | datetime | 创建时间
atime | datetime | 上线时间
_following_ | integer | 跟随数
_followed_ | integer | 被跟随数

> follow

字段 | 类型 | 描述
:-- | :-- | :--
user | integer | 跟随者 __UID__
followed | integer | 被跟随者 __UID__

> hash

字段 | 类型 | 描述
:-- | :-- | :--
user | integer | 用户
hash | varchar | 用户密码 __SHA-256__ hash


+ Filter _超级用户? 填写email? 填写bio? 有别名? 已经跟随?_
+ Sort _创建时间 上线时间 跟随数 被跟随数_
+ 检索 _用户名 用户别名 bio_

## 应用

字段 | 类型 | 描述
:-- | :-- | :--
id | integer | 应用 __AID （唯一标识）__
creator | integer | 创建人 __UID__
category | integer | 分类 __SID__
name | varchar | 名称
alias | varchar | 别名
pkgname | varchar | 包名
icon | varchar | 图标链接
version | varchar | 版本
reversion | integer | 重版本 __（用于标识更新）__
description | varchar | 描述
updates | varchar | 更新内容
visualizer | varchar | applayout
optlabel | varchar | 操作名覆盖
special | varchar | 应用特殊标签
install | varchar | 获取链接
previews | varchar | 预览图片们
apimin | integer | _Android API_ 最小需求
apitarget | integer | _Android API_ 目标
size | integer | 以千字节计算的安装包体积
lang | varchar | 语言标识代码
src | varchar | 源代码地址
perm | varchar | 权限
_stars_ | integer | 收获的 __Star__ 数目
_replies_ | integer | 收获的 __评论__ 数目
locked | boolean | 是否不允许他人添加推荐 _（需要用于实现应用集等）_

> star

字段 | 类型 | 描述
:-- | :-- | :--
user | integer | __Star__ 的 __用户__
app | integer | 应用 __AID__

> category

字段 | 类型 | 描述
:-- | :-- | :--
id | integer | 分类 __SID__
name | varchar | 分类描述
parent | varchar | __父分类__ 描述（允许两层分类）

> recommend

字段 | 类型 | 描述
:-- | :-- | :--
user | integer | 推荐的 __用户__
app | integer | 在应用 _n_ 中
recommend | integer | 推荐了 _n_

> top

字段 | 类型 | 描述
:-- | :-- | :--
app | integer | 对应应用 __AID__
pinned | integer | 置顶评论 __CID__

+ Filter _category 最低AndroidAPI 你发布的？_
+ Sort _star replies created updated size_
+ 检索 _应用名 别名 包名 描述_

## 评论

字段 | 类型 | 描述
:-- | :-- | :--
id | integer | 回复唯一 __CID__
user | integer | 发布 __用户__
target | integer | 回复到的 __应用__
ctime | datetime | 创建时间
mtime | datetime | 更新时间
reply | integer | 回复到
content | varchar | _Markdown_ 内容
_stars_ | integer | __Star__ 数目
_replies_ | integer | __回复__ 数目
_likes_ | integer | 喜欢数

> like

字段 | 类型 | 描述
:-- | :-- | :--
user | integer | like 的 __用户__
comment | integer | 评论 __CID__

> comment_star

字段 | 类型 | 描述
:-- | :-- | :--
user | integer | star 的 __用户__
comment | integer | 评论 __CID__

+ Filter _应用目标 发布用户_
+ Sort _star like reply created updated_
+ Search _内容_

## 收件箱

字段 | 类型 | 描述
:-- | :-- | :--
to | integer | 谁的邮件？
from | integer | 谁发的？
type | intger | 类型？
data | integer | 数据
ignore | boolean | 已经阅读
time | datetime | 发送时间

+ Sort _发送时间_
+ Filter _类型 谁发送的？ 已经阅读？_

## Private Table

字段 | 类型 | 描述
:-- | :-- | :--
uid | integer | 这是谁的私有表记录？
id | integer | 用户私有表记录的 ID
type | integer | 类型
accessable | integer | 谁可以访问这个信息？
text | varchar | 消息
ctime | datetime | 创建时间
mtime | datetime | 修改时间

+ Sort _创建时间 修改时间_
+ Filter _谁可以访问这条消息 我可以访问哪条他人的消息_

## Timeline

字段 | 类型 | 描述
:-- | :-- | :--
uid | integer | 谁发表了这个时间线？
time | datetime | 什么时间？
type | integer | ~~什么情况~~
data | integer | 额外数据信息

+ Sort _时间_
+ Filter _UID 一组UID 我所有Following的UID type_