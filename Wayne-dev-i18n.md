# 国际化 i18n

> 为了使 Wayne 实现多语言使用，我们将进行国际化（i18n）开发。

## 开发流程

- 在 [frontend/src/assets/i18n](https://github.com/Qihoo360/wayne/tree/master/src/frontend/src/assets/i18n) 目录下添加语言 json 文件，目前支持到中文简体和英文俩种语言

| 语言 | ID |
| :-------: | :------: |
| 中文简体 | zh-Hans |
| 英语 | en |

- 在 zh-Hans.json 文件中添加翻译对应的字段
``` json
{
  "BUTTON": {
    "ADD": "添加"
  }
}
````

- 将以上添加的字段添加到 html 文本中, 就可以得到一个文案是添加的按钮
``` ts
<button> {{ 'BUTTON.ADD' | translate }} </button>
```

- 更多细节可参考 [ng-translate](https://github.com/ngx-translate/core)

### 开发脚本使用

我们在 frontend 目录下提供了 lang.js 脚本文件。

#### 1. 同步中文字段到英文文件
``` bash
$ node lang.js fill
```

#### 2. 格式化中英文间隙
``` bash
$ node lang.js format zh-Hans
```

## 开发规范

#### 开发说明

目前翻译字段定义依据俩个标准来规范：
- 常用模块，如 button，表格 title，列表 title，我们归为通用模块，符合原则是不受业务模块限制
- 业务模块，如部署（DEPLOYMENT）, 状态副本集（STATEFULSET），我们提取出单独模块，并且后台字段符合后台业务加上 _ADMIN 命名方式，即（DEPLOYMENT_ADMIN）

更多命名规范请参考文档[名词解释](Wayne-dev-concept)