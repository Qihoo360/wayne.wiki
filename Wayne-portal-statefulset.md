# Statefulset（用户端）

## 定义：

StatefulSet(状态副本集）对应于 kubernetes 中的 StatefulSet，相对于Deployment（部署），StatefulSet更适合有状态的业务，每个实例（Pod）都是按顺序启动，并且Pod的名称都是规律的。
例如StatefulSet的名称为infra-wayne，则使用StatefulSet发布的实例名称为infra-wayne-n，n为从0到replicas-1的正整数。

## 操作
基本操作参考

[部署管理](Wayne-portal-deployment)