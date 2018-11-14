# StatefulSet（管理端）

## 简介

StatefulSet配置主要说明如何在Wayne平台上创建和管理StatefulSet

## 创建

拥有STATEFULSET_CREATE权限的用户可以在前台自助创建StatefulSet，管理员用户也可以在后台创建和编辑StatefulSet。

元数据说明：

```json
{
      // 保存集群默认发布份数，避免每次输入份数
      // 创建时自动生成
	  "replicas": {
	    "k8s": 3
	  },
	  // 可选，要使用特权模式的容器名称,为了安全，用户端高级模式编辑的特权模式相关配置会被自动覆盖
	  "privileged":{"nginx":true},
	  // 可选，亲和性相关配置，会自动覆盖用户端高级模式编辑的亲和性
	  "affinity": {
	    "podAntiAffinity": {
	      "requiredDuringSchedulingIgnoredDuringExecution": [
	        {
	          "labelSelector": {
	            "matchExpressions": [
	              {
	                "operator": "In",
	                "values": [
	                  "xxx"
	                ],
	                "key": "app"
	              }
	            ]
	          },
	          "topologyKey": "kubernetes.io/hostname"
	        }
	      ]
	    }
	  },
	  // 资源使用相关
	  "resources":{
			"cpuRequestLimitPercent": "50%", // cpu request和limit百分比，默认50%
			"memoryRequestLimitPercent": "100%", // memory request和limit百分比，默认100%
			"cpuLimit":"12",  // cpu限制，默认12个核
			"memoryLimit":"64" // 内存限制，默认64G
			"replicaLimit":"32" // 份数限制，默认32份
	  }
	}
```