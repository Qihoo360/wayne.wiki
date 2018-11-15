# Namespace（管理端） 

## 简介

命名空间配置主要说明如何在 Wayne 平台上创建和管理命名空间

## 创建命名空间

后台点击命名空间列表-> 创建命名空间

创建命名空间字段说明：

- 名称：命名空间名称。英文中划线分隔。

- MetaData ：元数据。

```
{
   // imagePullSecrets：默认增加的拉取镜像 Secret，如果是从私有仓库拉取镜像并且需要拉取权限，可以配置此选项。会覆盖 cluster 中配置的 imagePullSecrets
  "imagePullSecrets": [
    {
      "name": "wayne.cloud-secret"
    }
  ],
  // 允许当前命名空间允许访问的集群及集群配额
  "clusterMeta": {
    "k8s": {
      "resourcesLimit": {
        "cpu": 100,  // 单位，核 , 表示当前命名空间使用 k8s 集群的资源最大不允许超过 100 核。
        "memory": 100  // 单位，G
      }
    },
    "k8s-dev": {
      "resourcesLimit": {
        "cpu": 30,
        "memory": 80
      }
    }
  },
  // 对应的 kubernetes 的命名空间
  "namespace": "default",
  // env：默认增加的环境变量，默认为所有容器添加默认环境变量。会覆盖 cluster 中配置的 env
  "env": [
    {
      "name": "IDC_REGION",
      "value": "k8s-dev"
    }
  ]
}
```