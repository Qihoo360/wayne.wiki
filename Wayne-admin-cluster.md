# 集群配置（管理端） 

## 简介

集群配置主要说明如何在Wayne平台上创建和管理集群

## 创建集群

后台点击集群列表->创建集群

创建集群字段说明：

- 名称：集群名称，英文简写，后续会使用此名称作为集群调用参数，例如K8S

- Master : Kubernetes Apiserver地址

- kubeConfig: 链接Apiserver的配置文件。配置示例：
 
 ``` json
 {
   "kind": "Config",
   "apiVersion": "v1",
   "preferences": {},
   "clusters": [
     {
       "name": "k8s-dev",
       "cluster": {
         "server": "https://10.10.10.10",
         "certificate-authority-data": "base64encode"
       }
     }
   ],
   "users": [
     {
       "name": "admin",
       "user": {
         "client-certificate-data": "base64encode",
         "client-key-data": "base64encode"
       }
     }
   ],
   "contexts": [
     {
       "name": "k8s-dev-context",
       "context": {
         "cluster": "k8s-dev",
         "user": "admin",
         "namespace": "default"
       }
     }
   ],
   "current-context": "k8s-dev-context"
 }
 
 ``` 
 
 参考 [Kubernetes文档](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
 
 - 集群状态：目前有两种状态，在线和维护中。集群需要临时维护时，可以把集群状态设置为维护中，避免用户误操作影响维护中的集群。
 
 - Robin IP：Robin组件的IP
 
 - MetaData：集群元数据。配置示例
 
 ```json
{
   "robin": {
		"token": "robin token",
		"url":"http://10.10.10.10:8080",
		"sftpPort": 2022,
		"passwordDesKey": "Dhg4YuMn"   // change one or more character，the length must be 8.
  },
  // 系统集成了Kubernetes Dashboard方便查看Kubernetes资源。
  // 此地址schema必须与平台一致，例如平台使用https部署，则kubernetesDashboard地址也必须为https
  "kubernetesDashboard": "http://10.10.10.10",
  // rbd:可选。 如果配置了此选项，则当前集群创建PV时如果类型为RBD会自动替换此配置，避免了每次重复填写rbd配置
  "rbd": {
    "monitors": [
      "xxx"
    ],
    "fsType": "xfs",
    "pool": "k8s_pool",
    "user": "xxx",
    "keyring": "xxx"
  },
  // cephfs:可选。如果配置了此选项，则当前集群创建PV时如果类型为cephfs会自动替换此配置，避免了每次重复填写cephfs配置
  "cephfs": {
    "monitors": [
      "xxx"
    ],
    "user": "xxx",
    "secret": "xxx"
  },
  // env：默认增加的环境变量，默认为所有容器添加默认环境变量，如IDC等信息。
  "env": [
    {
      "name": "WAYNE_IDC",
      "value": "k8s"
    }
  ],
  // imagePullSecrets：默认增加的拉取镜像Secret，如果是从私有仓库拉取镜像并且需要拉取权限，可以配置此选项。
  "imagePullSecrets": [
    {
      "name": "wayne.cloud-secret"
    }
  ]
}
```