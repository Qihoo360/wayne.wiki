# 部署文档

## 使用Kubernetes部署

> 生产环境中推荐使用 kubernetes 部署

```bash
$ git clone https://github.com/Qihoo360/wayne
```

在 hack/kubernetes/configmap.yaml中按照[配置文档](Wayne-admin-cluster)配置好相关的配置（例如数据库链接等信息）

> 一定要按照配置文档正确配置所有信息，否则可能会导致服务无法启动

```bash
$ kubectl apply -f hack/kubernetes
```

现在可以通过下面地址访问:

```bash
$ http://yourip:NodePort
```
