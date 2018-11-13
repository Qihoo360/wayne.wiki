## 简介

Wayne全局配置分为系统配置和数据库配置。

## 系统配置

系统配置为系统启动时app.conf的配置

**基本配置**

[参考beego配置](https://beego.me/docs/mvc/controller/config.md)

- appname: App名称 
- httpport: 应用监听端口
- runmode ：运行模式，开发模式（dev）或者生产模式（prod）
- autorender ：是否模板自动渲染，默认值为 true，对于 API 类型的应用，应用需要把该选项设置为 false，不需要渲染模板。
- copyrequestbody:是否允许在 HTTP 请求时，返回原始请求体数据字节，默认为 false （GET or HEAD or 上传文件请求除外）。
- EnableDocs：是否开启文档内置功能，默认是 false
- EnableAdmin：是否开启进程内监控模块，默认 false 关闭。            
- StaticDir：静态文件目录设置，此处设置为public:static
- ShowSql：Log是否记录SQL语句，默认false

**登录配置**

- EnableDBLogin：是否启用数据库登录
- RsaPrivateKey ： RsaPrivate文件路径，用于JWT Token加密。
- RsaPublicKey ：RsaPublicKey文件路径，用于JWT Token解密。
- TokenLifeTime：Token有效期，秒。

**数据库配置**

- DBTns ：数据库Tns，示例：tcp(127.0.0.1:3306)
- DBName = 数据库名称 示例： wayne
- DBUser ：数据库用户名，示例： root
- DBPasswd ：数据库密码，示例：root
- DBLoc：数据库Location，示例：Asia%2FShanghai
- DBConnTTL：数据库心跳时间，秒  示例：30

**Web Shell**

- appKey：生成Web Shell Token的Key，线上一定要修改此值

**Demo相关**

- DemoGroupId: 用于添加默认命名空间权限。 默认为 1，访客
- DemoNamespaceId：Demo命名空间ID，默认1

**日志相关**

- LogLevel：日志级别，示例: 4
- SentryEnable: 是否启用Sentry，如果启用Sentry，请设置此值为true
- SentryDSN : SentryDSN
- SentryLogLevel : 发送Sentry的日志级别

**Robin相关**

> Robin为手动管理PV和存储卷的组件，如果没有此组件，EnableRobin设置为false即可

- EnableRobin：是否启用Robin相关功能

**开放平台相关**

- EnableApiKeys ：是否启用开放平台相关功能

**Bus相关**

> Bus 组件负责处理 wayne 全部的 发布-订阅 模型的任务，例如账单、审计日志、webhook 等。

- BusEnable ：是否启用Bus。
- BusRabbitMQURL：RabbitMQURL地址，示例：amqp://guest:guest@rabbitmq:5672

**Webhook相关**

- EnableWebhook: 是否启用 webhook，如果启用，请设置为 true
- WebhookClientTimeout: webhook 回调的超时时间
- WebhookClientWindowSize: 允许同时回调的 webhook 窗口大小，额外的回调请求会放在等待队列中

**上线相关配置**

> 采用Canary/Production上线模式
  如果项目metaData 配置了{"mode":"beta"}，则点击项目详情跳转到beta域名

- BetaUrl ：https://beta.wayne.cloud
- AppUrl ：https://www.wayne.cloud

**OAuth2相关**

- RedirectUrl：于OAuth2授权登录模式回调, https://www.wayne.cloud

> 目前仅实现了qihoo的OAuth2如果需要实现自己的OAuth2登录，参考src/backend/oauth2/qihoo.go实现即可

配置示例如下：

```yaml
[auth.qihoo]
enabled = false
client_id = client
client_secret = secret
auth_url = https://example.com/oauth2/v1/authorize
token_url = https://example.com/oauth2/v1/token
api_url = https://example.com/oauth2/v1/userinfo
```


**LDAP相关**

```yaml
[auth.ldap]
enabled = false
ldap_url = ldap://127.0.0.1
ldap_search_dn = cn=admin,dc=example,dc=com
ldap_search_password = admin
ldap_base_dn = dc=example,dc=com
ldap_filter =
ldap_uid = cn
ldap_scope = 2
ldap_connection_timeout = 30
```

- enabled：是否启用LDAP登录,true or false
- ldap_url: The LDAP endpoint URL (e.g. ldaps://ldap.mydomain.com). 

- ldap_search_dn: The DN of a user who has the permission to search an LDAP/AD server (e.g. uid=admin,ou=people,dc=mydomain,dc=com).

- ldap_search_pwd: The password of the user specified by ldap_search_dn.

- ldap_base_dn: The base DN to look up a user, e.g. ou=people,dc=mydomain,dc=com. 

- ldap_filter:The search filter for looking up a user, e.g. (objectClass=person).

- ldap_uid: The attribute used to match a user during a LDAP search, it could be uid, cn, email or other attributes.

- ldap_scope: The scope to search for a user, 0-LDAP_SCOPE_BASE, 1-LDAP_SCOPE_ONELEVEL, 2-LDAP_SCOPE_SUBTREE. Default is 2.

- ldap_connection_timeout: max connection timeout second.

## 数据库配置

数据库配置作为配置文件配置的一种补充，可以实现热更新，支持的配置如下：

- system.title: 系统Nav显示的title

- system.image-prefix : Deployment,StatefulSet等允许的镜像前缀，适用于适用私有仓库并且仅允许从特定私有仓库拉取镜像的场景。使用正则，例如：^gcr.io/.* 表示仅允许拉取gcr.io/开头的镜像

- system.monitor-uri：系统监控地址，用于从平台直接跳转Grafana监控平台，不如为空则不显示跳转监控按钮。URL中的 {{app.name}} 将会自动替换为当前App名称。例如：此项配置为 https://github.com/{{app.name}} ，点击项目名称为wayne的查看监控按钮会自动跳转到 https://github.com/wayne

- system.api-name-generate-rule：资源名称生成规则，默认所有的资源名称都会自动拼接App名称，例如App名称为wayne，创建部署时部署名称会自动拼接wayne-前缀。可选值：join，none .join 表示自动拼接，none表示保持原来的值。