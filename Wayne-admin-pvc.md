# PVC（管理端）

## 简介

拥有PVC_CREATE权限的用户可以在前台自助创建PersistentVolumeClaim，管理员用户也可以在后台创建和编辑PersistentVolumeClaim。

## 创建

进入项目详情点击PVC，填写容量，访问模式等信息，创建相应的PVC。PVC会根据Label绑定合适的PV，如果未绑定成功，管理员在后台创建相应的PV即可。
