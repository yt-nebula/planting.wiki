## Planting Base API
### Machine类
###### 类描述
> 定义机器

###### 构造参数

| 参数 | 类型 | 必选 | 说明 |
| ip | string | true | 主机地址 |
| user| string | false | 用户名 |
| password| string | false | 密码 |

### Machine.network
**1\. Machine.network.process**
###### 接口功能
> 获取指定进程状态

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| process | list | true | 查询进程列表 |

###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |
| state | dict | 返回各进程状态 |

**2\. planting.network.port**
###### 接口功能
> 获取指定端口状态

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true |  |
| -- password| string | false |  |
| -- name| string | false |  |
| port | list | true | 查询端口号列表 |

###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |
| state | dict | 返回各端口状态 |

### Planting.operations
**1\. planting.operations.download**
###### 接口功能
> 下载文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| src | string | true | 下载文件所在地址 |
| workspace | string | true | 目标地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**2\. planting.operations.unarchiver**
###### 接口功能
> 解压文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| target | string | true | 压缩包所在地址 |
| workspace | string | true | 解压目标地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**3\. planting.operations.move**
###### 接口功能
> 移动文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| target | string | true | 文件所在地址 |
| workspace | string | true | 文件目标地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**4\. planting.operations.remove**
###### 接口功能
> 删除文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| target | string | true | 文件所在地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**5\. planting.operations.createfile**
###### 接口功能
> 创建文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| file | string | true | 文件名 |
| workspace | string | true | 创建位置 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**6\. planting.operations.createdir**
###### 接口功能
> 创建文件夹

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| dir | string | true | 文件夹名 |
| workspace | string | true | 创建位置 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**7\. planting.operations.shell**
###### 接口功能
> 执行脚本文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| path | string | true | 可执行文件地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |
**7\. planting.operations.config**
###### 接口功能
> 修改远程config文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| path | string | true | 可执行文件地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |
| src | json | 返回远程可修改的config文件 |
**8\. planting.operations.rsync**
###### 接口功能
> 远程传输文件

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| local | string | true | 本地文件地址 |
| remote | string | true | 远程传输地址 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |

**9\. planting.operations.command**
###### 接口功能
> 执行bash指令

###### 请求参数

| 参数 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| hosts | dict | true | 主机信息 |
| -- ip | string | true | 主机地址 |
| -- password| string | false | 密码 |
| -- name| string | false | 用户名 |
| command | string | true | 可执行bash指令 |


###### 返回字段

| 返回字段 | 类型 | 说明 |
| --- | --- | --- |
| result | bool | 返回是否执行成功 |