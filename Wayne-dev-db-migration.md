# 数据库迁移

### 数据库升级迁移（仅升级系统版本时执行）

#### 确定升级的版本

首先确定要升级的系统版本，例如当前版本为 0.19.0，要升级的目标版本为 0.20.0，拷贝 src/backend/database/migrations/v0.19.0_v0.20.0 目录下的
go 文件到 src/backend/database/migrations 目录，如果跨越多个版本，则将要升级的版本范围内的文件都拷贝到 src/backend/database/migrations 目录，然后执行迁移脚本命令。

#### 执行迁移脚本

```bash
$ cd src/backend && bee migrate -driver=mysql -conn="root:root@tcp(127.0.0.1:3306)/wayne"
```