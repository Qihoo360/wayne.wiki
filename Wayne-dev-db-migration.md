# 数据库迁移

### 数据库升级迁移（仅升级系统版本时执行）

#### 克隆代码仓库

```bash
$ go get github.com/Qihoo360/wayne
```

#### 创建配置文件

```bash
$ cd src/backend/conf && touch dev.conf
```

- 写入数据库相关配置（请修改为要升级的数据库实际地址）

```bash
DBName = wayne
DBTns = tcp(127.0.0.1:3306)
DBUser = root
DBPasswd = root
```

#### 同步数据库表结构

```bash
make syncdb
```

