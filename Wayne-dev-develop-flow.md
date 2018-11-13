## 环境准备

确保安装了以下软件并将其添加到$PATH变量中：

- Golang 1.9+([installation manual](https://golang.org/dl/))
- Docker 17.05+ ([installation manual](https://docs.docker.com/install))
- bee  ([installation manual](https://github.com/beego/bee))
- Node.js 8+ and npm 5+ ([installation with nvm](https://github.com/creationix/nvm#usage))
- MySQL 5.6+  (Wayne主要数据都存在Mysql中)
- RabbitMQ (事件消息通道,例如审计日志)

## 快速启动

### 开发环境准备（可选）
服务依赖MySQL/RabbitMQ，若没有可用实例，可通过Docker启动本地环境：
在根目录下创建 .env 文件,配置如下内容
``` bash
DEV_DB_PORT=3306
DEV_MQ_PORT=15672
```
使用以下命令启动：

```bash
docker-compose up -d mysql
docker-compose up -d rabbitmq
```

### 数据库升级迁移（仅升级系统版本时执行）

#### 确定升级的版本

首先确定要升级的系统版本，例如当前版本为0.19.0，要升级的目标版本为0.20.0，拷贝src/backend/database/migrations/v0.19.0_v0.20.0目录下的
go文件到src/backend/database/migrations目录，如果跨越多个版本，则将要升级的版本范围内的文件都拷贝到src/backend/database/migrations目录，然后执行迁移脚本命令。

#### 执行迁移脚本

```bash
cd src/backend && bee migrate -driver=mysql -conn="root:root@tcp(127.0.0.1:3306)/wayne"
```

> 数据库迁移使用bee提供的数据库迁移命令,注意替换数据库地址和验证信息。更多迁移命令参考[bee migrate](https://beego.me/docs/install/bee.md)

### 本地启动

克隆Wayne仓库到 **$GOPATH/src/qihoo.net/infra/wayne**

创建开发所需配置文件：

```bash
touch src/backend/conf/dev.conf
```

> 如果复制app.conf中的内容到dev.conf，必须去掉include "dev.conf"否则会出现循环引用导致内存溢出。

参考[全局配置](../config),正确配置系统启动所需参数。

> 在dev.conf中写入数据库等相关配置，dev.conf会覆盖app.conf中的配置

**启动后端服务：**

```bash
make run-backend
```

**启动前端服务：**

- 安装前端依赖

```bash
$ cd src/frontend && npm config set registry https://registry.npm.taobao.org && npm install
```

- 启动前端服务

```bash
make run-frontend
```

现在你可以通过 http://localhost:4200 访问Wayne服务了!

> 默认管理员账号admin:admin, 正式环境一定注意修改admin密码，详细配置参考使用文档[配置文档](../../admin)


## 构建Wayne镜像

**构建server和ui编译镜像**

``` bash
$ make build-server-image
$ make build-ui-image
```

**构建发布镜像**
``` bash
 make 
```

## Kubernetes集群中启动

在hack/kubernetes目录中配置好configmap.yaml，configmap.yaml为Wayne的配置。

```bash
kubectl apply -f hack/kubernetes
```

现在可以通过下面地址访问

```bash
http://yourip:NodePort
```

> 由于前后端使用JWT Token通信，生产环境一定要重新生成RSA文件，确保安全。生成rsa加密对命令如下：
```bash
ssh-keygen -t rsa -b 2048 -f jwtRS256.key
# Don't add passphrase
openssl rsa -in jwtRS256.key -pubout -outform PEM -out jwtRS256.key.pub
```