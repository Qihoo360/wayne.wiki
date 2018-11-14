## Wayne 是什么？

Wayne 是一个开源的、通用的、基于 Web 的 [Kubernetes](https://kubernetes.io) 多集群管理平台。允许用户同时运行和管理多个 Kubernetes 集群的应用，同时支持 json 和 yaml 两种模式编辑 kubernetes 模版，并且具有完整的权限管理系统，适应多租户场景。

![](image/dashboard-ui.png?classes=border,shadow)

## 架构图

整体采用前后端分离的方案，其中前端采用 Angular 框架进行数据交互和展示，使用Ace编辑器进行 Kubernetes 资源模版编辑。后端采用 Beego 框架做数据接口处理，使用 Client-go 与 Kubernetes 进行交互，数据使用 MySQL 存储。

![](image/architecture.png?classes=border,shadow)


## Features

- RBAC（Role based access control）：用户通过角色与部门和项目关联，拥有部门角色允许操作部门资源，拥有项目角色允许操作项目资源，更加适合多租户场景。
- Json/Yaml 支持：同时支持 Json 和 Yaml 两种编辑模式。
- LDAP/OAuth2/DB 多种登录模式支持：集成企业级 LDAP 登录及 DB 登录模式，同时还可以实现 OAuth2 登录。
- 支持同时管理多集群：可以同时管理多个 Kubernetes 集群，更方便的多集群管理。
- 完整审计：每次操作都会有完整的审计功能，追踪用于操作历史，同时支持用户自定义 webhook。
- 开放平台：支持 APIKey 开放平台，用户可自主申请相关 APIKey 并管理自己的项目。
- 基于 Web 图形界面：相对于命令行管理集群更加直观和简便，并提供形式多样的资源使用图形报表。

## 组件

- Web UI: 提供完整的业务开发和平台运维功能体验。
- Worker: 扩展一系列基于消息队列的功能，例如 audit 和 webhook 等审计组件。

> 各组件部署方式请参照 [开发流程](Wayne-dev-develop-flow)

## 文档

Wayne文档包含以下三类文档：

- 概述：包含 Wayne 的整体介绍，并包含本项目开发、部署、发版等流程规范和约定，供 Wayne 开发者使用。
- 管理员后台指南：指导 kubernetes 集群运维团队将线上集群和 Wayne 集成起来，并介绍相关管理功能。
- 业务开发者使用指南： 指导上云业务开发者如何使用 Wayne 部署自己开发的业务到 kubernetes 集群中。

