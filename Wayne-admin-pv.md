# PV（管理端）

## 简介

PersistentVolume配置主要说明如何在Wayne平台上创建和管理PersistentVolume，适合于需要手动管理PV的场景。

## 创建

PV仅允许管理员在后台创建和编辑PersistentVolume。

后台点击PV->列表->创建持久化存储 

目前表单支持的PV类型为RBD和Cephfs， 表单不支持的类型可以在高级配置中配置。

> 注意：如果Cluster中配置了rbd和cephfs默认配置，会自动覆盖PV类型为rbd或者cephfs的配置。详见[集群配置](/admin/cluster)