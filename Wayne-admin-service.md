# Service（管理端）

## 简介

Service配置主要说明如何在Wayne平台上创建和管理Service

## 创建

拥有SERVICE_CREATE权限的用户可以在前台自助创建Service，管理员用户也可以在后台创建和编辑Service。

元数据说明：

```json
{     // 当前Service可发布集群
      // 创建时自动生成
	  "clusters": [
          "K8S"
        ]
}
```