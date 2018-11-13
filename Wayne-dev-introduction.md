## Wayne 是什么？

Wayne是一个通用的、基于Web的 [Kubernetes](https://kubernetes.io) 多集群管理平台。允许用户同时运行和管理多个Kubernetes集群的应用，同时支持json和yaml两种模式编辑模版。并且具有完整的权限管理系统，适应多租户场景。

![](https://github.com/Qihoo360/wayne.wiki/image/dashboard-ui.png?classes=border,shadow)

## 架构图

整体采用前后端分离的方案，其中前端采用Angular框架进行数据交互和展示，使用Ace编辑器进行Kubernetes资源模版编辑。后端采用Beego框架做数据接口处理，使用Client-go与Kubernetes进行交互，数据使用MySQL存储。

![](https://github.com/Qihoo360/wayne.wiki/image/architecture.png?classes=border,shadow)

## Features

- RBAC（Role based access control）：用户通过角色与部门和项目关联，拥有部门角色允许操作部门资源，拥有项目角色允许操作项目资源，更加适合多租户场景。

- Json/Yaml支持：同时支持Json和Yaml两种编辑模式。

- LDAP/OAuth2/DB多种登录模式支持：集成企业级LDAP登录及数据库登录模式，同时还可以实现插件实现OAuth2登录。

- 支持同时管理多集群：可以同时管理多个Kubernetes集群，更方便的多集群管理。

- 完整审计：每次操作都会有完整的审计功能，追踪用于操作历史。

- 开放平台：支持APIKey开放平台，用户可自主申请相关APIKey并管理自己的项目。

- 基于Web图形界面：相对于命令行管理集群更加直观和简便。


## 文档

Wayne文档包含以下四类文档：

[概述文档](introduction)：入门级别的概览

[开发文档](develop)：开发环境准备，开发部署等

[配置文档](admin)：指导、安装、访问等

[使用文档](portal)：用户使用说明

