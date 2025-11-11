# Ferry 工单系统 - 数据库分析文档

## 目录
- [1. 数据库概述](#1-数据库概述)
- [2. 数据库配置](#2-数据库配置)
- [3. 数据库架构](#3-数据库架构)
- [4. 系统管理模块](#4-系统管理模块)
- [5. 流程中心模块](#5-流程中心模块)
- [6. 数据库关系](#6-数据库关系)
- [7. 关键技术点](#7-关键技术点)
- [8. 数据库迁移](#8-数据库迁移)

---

## 1. 数据库概述

Ferry 工单系统使用 **MySQL** 作为主要数据库，通过 **GORM** ORM 框架进行数据访问和管理。数据库设计分为两大核心模块：

- **系统管理模块**：负责用户、角色、权限、部门等基础数据管理
- **流程中心模块**：负责工单流程、模板、任务等业务数据管理

### 技术栈
- **数据库类型**: MySQL
- **ORM 框架**: GORM (github.com/jinzhu/gorm)
- **权限控制**: Casbin (基于 RBAC 模型)
- **字符集**: UTF-8
- **时区**: 本地时区 (Local)

---

## 2. 数据库配置

### 2.1 配置文件位置
- 主配置: `/config/settings.yml`
- 开发配置: `/config/settings.dev.yml`
- Casbin 模型: `/config/rbac_model.conf`

### 2.2 数据库连接配置

```yaml
settings:
  database:
    dbtype: mysql
    host: ferry_mysql
    port: 3306
    name: ferry
    username: root
    password: 123456
```

### 2.3 GORM 配置参数

```yaml
gorm:
  logmode: 0              # 是否开启详细日志，0-关闭，1-开启
  maxopenconn: 20000      # 最大打开连接数
  maxidleconn: 0          # 最大空闲连接数
```

### 2.4 连接字符串格式

```
{username}:{password}@tcp({host}:{port})/{database}?charset=utf8&parseTime=True&loc=Local&timeout=10000ms
```

代码位置: `database/mysql.go:61-82`

---

## 3. 数据库架构

### 3.1 模块结构

Ferry 数据库采用模块化设计，主要分为以下模块：

```
ferry/models/
├── base/              # 基础模型（公共字段定义）
├── gorm/              # GORM 自动迁移配置
├── system/            # 系统管理模块
│   ├── sysuser.go    # 用户表
│   ├── dept.go       # 部门表
│   ├── role.go       # 角色表
│   ├── menu.go       # 菜单表
│   ├── post.go       # 岗位表
│   ├── loginlog.go   # 登录日志表
│   └── casbinrule.go # Casbin 权限规则表
└── process/           # 流程中心模块
    ├── process.go     # 流程信息表
    ├── workOrder.go   # 工单表
    ├── tpl.go         # 模板表
    ├── task.go        # 任务表
    ├── classify.go    # 分类表
    └── history.go     # 历史记录表
```

### 3.2 基础模型定义

所有数据表继承自 `base.Model`，包含以下公共字段：

```go
type Model struct {
    Id        int                // 主键，自增
    CreatedAt jsonTime.JSONTime  // 创建时间
    UpdatedAt jsonTime.JSONTime  // 更新时间
    DeletedAt *jsonTime.JSONTime // 删除时间（软删除）
}
```

代码位置: `models/base/base.go`

---

## 4. 系统管理模块

### 4.1 用户表 (sys_user)

**表名**: `sys_user`
**说明**: 存储系统用户信息，包括用户基本信息、所属部门、角色等

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| user_id | int | 11 | 用户ID | 主键，自增 |
| username | varchar | 64 | 用户名 | 唯一，非空 |
| password | varchar | 128 | 密码（bcrypt加密） | 非空 |
| nick_name | varchar | 128 | 昵称 | - |
| phone | varchar | 11 | 手机号 | - |
| role_id | int | 11 | 角色ID | 外键 |
| salt | varchar | 255 | 密码盐值 | - |
| avatar | varchar | 255 | 头像地址 | - |
| sex | varchar | 255 | 性别 | - |
| email | varchar | 128 | 邮箱地址 | - |
| dept_id | int | 11 | 部门ID | 外键 |
| post_id | int | 11 | 岗位ID | 外键 |
| status | int | 1 | 状态 (0-禁用, 1-启用) | - |
| create_by | varchar | 128 | 创建者 | - |
| update_by | varchar | 128 | 更新者 | - |
| remark | varchar | 255 | 备注 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### 密码加密
使用 bcrypt 算法对密码进行加密存储，代码位置: `models/system/sysuser.go:236-248`

```go
func (e *SysUser) Encrypt() (err error) {
    if e.Password == "" {
        return
    }
    var hash []byte
    if hash, err = bcrypt.GenerateFromPassword([]byte(e.Password), bcrypt.DefaultCost); err != nil {
        return
    } else {
        e.Password = string(hash)
        return
    }
}
```

### 4.2 部门表 (sys_dept)

**表名**: `sys_dept`
**说明**: 存储组织架构的部门信息，支持树形结构

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| dept_id | int | 11 | 部门ID | 主键，自增 |
| parent_id | int | 11 | 上级部门ID | 外键（自关联） |
| dept_path | varchar | 255 | 部门路径 | - |
| dept_name | varchar | 128 | 部门名称 | 非空 |
| sort | int | 4 | 排序 | - |
| leader | int | 11 | 负责人ID | 外键 |
| phone | varchar | 11 | 联系电话 | - |
| email | varchar | 64 | 邮箱 | - |
| status | int | 1 | 状态 | - |
| create_by | varchar | 64 | 创建者 | - |
| update_by | varchar | 64 | 更新者 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### 部门路径规则
- 根部门: `/0/{dept_id}`
- 子部门: `{parent_dept_path}/{dept_id}`
- 示例: `/0/1/5/12` 表示该部门在第四层级

代码位置: `models/system/dept.go:41-65`

### 4.3 角色表 (sys_role)

**表名**: `sys_role`
**说明**: 存储系统角色信息，用于 RBAC 权限控制

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| role_id | int | 11 | 角色ID | 主键，自增 |
| role_name | varchar | 128 | 角色名称 | 唯一，非空 |
| role_key | varchar | 128 | 角色标识 | 唯一，非空 |
| role_sort | int | 4 | 角色排序 | - |
| status | int | 1 | 状态 | - |
| flag | varchar | 128 | 标志 | - |
| admin | char | 1 | 是否管理员 | - |
| create_by | varchar | 128 | 创建者 | - |
| update_by | varchar | 128 | 更新者 | - |
| remark | varchar | 255 | 备注 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

代码位置: `models/system/role.go`

### 4.4 菜单表 (sys_menu)

**表名**: `sys_menu`
**说明**: 存储系统菜单、按钮和API接口信息，支持树形结构

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| menu_id | int | 11 | 菜单ID | 主键，自增 |
| menu_name | varchar | 128 | 菜单名称 | - |
| title | varchar | 64 | 菜单标题 | - |
| icon | varchar | 128 | 图标 | - |
| path | varchar | 128 | 路由地址 | - |
| paths | varchar | 128 | 路径（树形结构） | - |
| menu_type | varchar | 1 | 菜单类型 (M-目录, C-菜单, F-按钮) | - |
| action | varchar | 16 | 请求方式 | - |
| permission | varchar | 32 | 权限标识 | - |
| parent_id | int | 11 | 父菜单ID | 外键（自关联） |
| no_cache | char | 1 | 是否缓存 | - |
| breadcrumb | varchar | 255 | 面包屑 | - |
| component | varchar | 255 | 组件路径 | - |
| sort | int | 4 | 排序 | - |
| visible | char | 1 | 是否可见 | - |
| is_frame | int | 1 | 是否外链 | 默认0 |
| create_by | varchar | 128 | 创建者 | - |
| update_by | varchar | 128 | 更新者 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### 菜单类型说明
- **M (Menu)**: 目录
- **C (Component)**: 菜单页面
- **F (Function)**: 按钮/功能

代码位置: `models/system/menu.go`

### 4.5 岗位表 (sys_post)

**表名**: `sys_post`
**说明**: 存储系统岗位信息

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| post_id | int | 11 | 岗位ID | 主键，自增 |
| post_name | varchar | 128 | 岗位名称 | 非空 |
| post_code | varchar | 128 | 岗位编码 | - |
| sort | int | 4 | 排序 | - |
| status | int | 1 | 状态 | - |
| remark | varchar | 255 | 备注 | - |
| create_by | varchar | 128 | 创建者 | - |
| update_by | varchar | 128 | 更新者 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

代码位置: `models/system/post.go`

### 4.6 角色菜单关联表 (sys_role_menu)

**表名**: `sys_role_menu`
**说明**: 角色和菜单的多对多关联表

#### 字段结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| role_id | int | 角色ID |
| menu_id | int | 菜单ID |

代码位置: `models/system/rolemenu.go`

### 4.7 角色部门关联表 (sys_role_dept)

**表名**: `sys_role_dept`
**说明**: 角色和部门的多对多关联表

#### 字段结构

| 字段名 | 类型 | 说明 |
|--------|------|------|
| role_id | int | 角色ID |
| dept_id | int | 部门ID |

代码位置: `models/system/roledept.go`

### 4.8 登录日志表 (sys_loginlog)

**表名**: `sys_loginlog`
**说明**: 记录用户登录日志信息

代码位置: `models/system/loginlog.go`

### 4.9 Casbin 权限规则表 (casbin_rule)

**表名**: `casbin_rule`
**说明**: Casbin 框架使用的权限规则存储表，用于 RBAC 权限控制

代码位置: `models/system/casbinrule.go`

### 4.10 系统设置表 (sys_settings)

**表名**: `sys_settings`
**说明**: 存储系统配置信息

代码位置: `models/system/settings.go`

---

## 5. 流程中心模块

### 5.1 流程信息表 (p_process_info)

**表名**: `p_process_info`
**说明**: 存储工单流程定义信息

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 流程ID | 主键，自增 |
| name | varchar | 128 | 流程名称 | 非空 |
| icon | varchar | 128 | 流程图标 | - |
| structure | json | - | 流程结构（JSON） | - |
| classify | int | 11 | 分类ID | 外键 |
| tpls | json | - | 模板信息（JSON） | - |
| task | json | - | 任务ID列表（JSON） | - |
| submit_count | int | 11 | 提交统计 | 默认0 |
| creator | int | 11 | 创建者ID | - |
| notice | json | - | 通知配置（JSON） | - |
| remarks | varchar | 1024 | 流程备注 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### JSON 字段说明

**structure**: 流程结构定义，包含节点、连线等流程设计信息

**tpls**: 流程使用的表单模板信息

**task**: 流程绑定的任务列表，可执行多个任务（如邮件通知）

**notice**: 通知配置，定义流程各节点的通知方式

代码位置: `models/process/process.go`

### 5.2 工单表 (p_work_order_info)

**表名**: `p_work_order_info`
**说明**: 存储工单实例信息

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 工单ID | 主键，自增 |
| title | varchar | 128 | 工单标题 | 非空 |
| priority | int | 11 | 优先级 (1-正常, 2-紧急, 3-非常紧急) | - |
| process | int | 11 | 流程ID | 外键 |
| classify | int | 11 | 分类ID | 外键 |
| is_end | int | 11 | 是否结束 (0-未结束, 1-已结束) | 默认0 |
| is_denied | int | 11 | 是否被拒绝 (0-否, 1-是) | 默认0 |
| state | json | - | 状态信息（JSON） | - |
| related_person | json | - | 相关处理人（JSON） | - |
| creator | int | 11 | 创建人ID | - |
| urge_count | int | 11 | 催办次数 | 默认0 |
| urge_last_time | int | 11 | 最后催办时间 | 默认0 |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### 工单优先级
- **1**: 正常
- **2**: 紧急
- **3**: 非常紧急

#### JSON 字段说明

**state**: 工单当前状态信息，包括当前节点、处理人等

**related_person**: 工单所有相关处理人列表

代码位置: `models/process/workOrder.go`

### 5.3 模板表 (p_tpl_info)

**表名**: `p_tpl_info`
**说明**: 存储工单表单模板信息

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 模板ID | 主键，自增 |
| name | varchar | 128 | 模板名称 | 必填 |
| form_structure | json | - | 表单结构（JSON） | 必填 |
| creator | int | 11 | 创建者ID | - |
| remarks | longtext | - | 备注 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### JSON 字段说明

**form_structure**: 表单结构定义，包含表单字段配置、校验规则等

代码位置: `models/process/tpl.go`

### 5.4 模板数据表 (p_tpl_data)

**表名**: `p_tpl_data`
**说明**: 存储工单提交的表单数据

代码位置: `models/process/tplData.go`

### 5.5 任务表 (p_task_info)

**表名**: `p_task_info`
**说明**: 存储流程任务配置信息

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 任务ID | 主键，自增 |
| name | varchar | 256 | 任务名称 | - |
| task_type | varchar | 45 | 任务类型 | - |
| content | longtext | - | 任务内容 | - |
| creator | int | 11 | 创建者ID | - |
| remarks | longtext | - | 备注 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### 任务类型
- **email**: 邮件通知
- **python**: Python 脚本
- **shell**: Shell 脚本
- 其他自定义任务类型

代码位置: `models/process/task.go`

### 5.6 任务执行历史表 (p_task_history)

**表名**: `p_task_history`
**说明**: 记录任务执行历史

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 记录ID | 主键，自增 |
| task | int | 11 | 任务ID | 外键 |
| name | varchar | 256 | 任务名称 | - |
| task_type | int | 11 | 任务类型 | - |
| execution_time | varchar | 128 | 执行时间 | - |
| result | longtext | - | 执行结果 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

代码位置: `models/process/history.go`

### 5.7 工单流转历史表 (p_work_order_circulation_history)

**表名**: `p_work_order_circulation_history`
**说明**: 记录工单流转历史，包括审批、转交等操作

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 记录ID | 主键，自增 |
| title | varchar | 128 | 工单标题 | - |
| work_order | int | 11 | 工单ID | 外键 |
| state | varchar | 128 | 工单状态 | - |
| source | varchar | 128 | 源节点ID | - |
| target | varchar | 128 | 目标节点ID | - |
| circulation | varchar | 128 | 流转ID | - |
| status | int | 11 | 流转状态 (1-同意, 0-拒绝, 2-其他) | - |
| processor | varchar | 45 | 处理人名称 | - |
| processor_id | int | 11 | 处理人ID | - |
| cost_duration | int | 11 | 处理时长（秒） | - |
| remarks | longtext | - | 备注 | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

#### 流转状态说明
- **1**: 同意/通过
- **0**: 拒绝
- **2**: 其他（如转交、加签等）

代码位置: `models/process/circulationHistory.go`

### 5.8 流程分类表 (p_process_classify)

**表名**: `p_process_classify`
**说明**: 存储流程分类信息

#### 字段结构

| 字段名 | 类型 | 长度 | 说明 | 约束 |
|--------|------|------|------|------|
| id | int | 11 | 分类ID | 主键，自增 |
| name | varchar | 128 | 分类名称 | - |
| creator | int | 11 | 创建者ID | - |
| create_time | datetime | - | 创建时间 | - |
| update_time | datetime | - | 更新时间 | - |
| delete_time | datetime | - | 删除时间 | 软删除 |

代码位置: `models/process/classify.go`

---

## 6. 数据库关系

### 6.1 系统管理模块关系图

```
sys_user (用户表)
    ├─ role_id → sys_role (角色表)
    ├─ dept_id → sys_dept (部门表)
    └─ post_id → sys_post (岗位表)

sys_role (角色表)
    ├─ sys_role_menu (角色菜单关联)
    │   └─ menu_id → sys_menu (菜单表)
    └─ sys_role_dept (角色部门关联)
        └─ dept_id → sys_dept (部门表)

sys_dept (部门表)
    └─ parent_id → sys_dept (自关联，形成树形结构)

sys_menu (菜单表)
    └─ parent_id → sys_menu (自关联，形成树形结构)
```

### 6.2 流程中心模块关系图

```
p_process_info (流程表)
    ├─ classify → p_process_classify (分类表)
    ├─ tpls (JSON) → p_tpl_info (模板表)
    └─ task (JSON) → p_task_info (任务表)

p_work_order_info (工单表)
    ├─ process → p_process_info (流程表)
    ├─ classify → p_process_classify (分类表)
    ├─ creator → sys_user (用户表)
    └─ related_person (JSON) → sys_user (用户表)

p_work_order_circulation_history (流转历史表)
    ├─ work_order → p_work_order_info (工单表)
    └─ processor_id → sys_user (用户表)

p_task_history (任务历史表)
    └─ task → p_task_info (任务表)
```

### 6.3 跨模块关系

```
流程中心 → 系统管理
    - p_process_info.creator → sys_user.user_id
    - p_work_order_info.creator → sys_user.user_id
    - p_work_order_circulation_history.processor_id → sys_user.user_id
    - p_tpl_info.creator → sys_user.user_id
    - p_task_info.creator → sys_user.user_id
```

---

## 7. 关键技术点

### 7.1 软删除机制

所有继承 `base.Model` 的表都支持软删除：

```go
DeletedAt *jsonTime.JSONTime `gorm:"column:delete_time" sql:"index" json:"-"`
```

- 删除记录时，只更新 `delete_time` 字段，不真正删除数据
- 查询时自动过滤 `delete_time IS NOT NULL` 的记录
- 可通过 `Unscoped()` 方法查询包括已删除的记录

### 7.2 时间字段处理

使用自定义的 `jsonTime.JSONTime` 类型处理时间字段：

```go
CreatedAt jsonTime.JSONTime  `gorm:"column:create_time"`
UpdatedAt jsonTime.JSONTime  `gorm:"column:update_time"`
```

这样可以在 JSON 序列化时自定义时间格式。

### 7.3 JSON 字段存储

部分复杂数据使用 JSON 格式存储：

```go
Structure   json.RawMessage `gorm:"column:structure; type:json"`
```

优点：
- 灵活的数据结构
- 无需创建额外的关联表
- 适合配置类数据

缺点：
- 不便于查询和索引
- 数据完整性难以保证

### 7.4 树形结构设计

部门表和菜单表采用路径枚举方式实现树形结构：

**部门路径示例**:
```
/0/1          # 一级部门
/0/1/5        # 二级部门
/0/1/5/12     # 三级部门
```

优点：
- 快速查询某个部门的所有子部门
- 便于判断部门层级关系

代码位置：
- 部门: `models/system/dept.go:41-65`
- 菜单: `models/system/menu.go:285-299`

### 7.5 RBAC 权限控制

使用 Casbin 框架实现基于角色的访问控制 (RBAC)：

```
用户 → 角色 → 权限（菜单/API）
```

配置文件: `/config/rbac_model.conf`

### 7.6 连接池配置

```go
// 设置最大打开连接数
orm.Eloquent.DB().SetMaxOpenConns(20000)

// 设置最大空闲连接数
orm.Eloquent.DB().SetMaxIdleConns(0)
```

代码位置: `database/mysql.go:48-51`

### 7.7 批量操作

支持批量删除操作：

```go
func (e *SysUser) BatchDelete(id []int) (Result bool, err error) {
    if err = orm.Eloquent.Table(e.TableName()).Where("user_id in (?)", id).Delete(&SysUser{}).Error; err != nil {
        return
    }
    Result = true
    return
}
```

### 7.8 关联查询

使用 GORM 的 Joins 方法进行关联查询：

```go
// 用户表关联角色表
table := orm.Eloquent.Table("sys_user").Select("sys_user.*, sys_role.role_name")
table = table.Joins("left join sys_role on sys_user.role_id=sys_role.role_id")
```

代码位置: `models/system/sysuser.go:98-99`

---

## 8. 数据库迁移

### 8.1 自动迁移

Ferry 使用 GORM 的 AutoMigrate 功能进行数据库表结构迁移：

```go
func AutoMigrate(db *gorm.DB) error {
    db.SingularTable(true)  // 使用单数表名
    return db.AutoMigrate(
        // 系统管理
        new(system.CasbinRule),
        new(system.Dept),
        new(system.Menu),
        new(system.LoginLog),
        new(system.RoleMenu),
        new(system.SysRoleDept),
        new(system.SysUser),
        new(system.SysRole),
        new(system.Post),
        new(system.Settings),

        // 流程中心
        new(process.Classify),
        new(process.TplInfo),
        new(process.TplData),
        new(process.WorkOrderInfo),
        new(process.TaskInfo),
        new(process.Info),
        new(process.History),
        new(process.CirculationHistory),
    ).Error
}
```

代码位置: `models/gorm/gorm.go`

### 8.2 初始化 SQL

项目提供了初始化 SQL 文件：

- `/config/db.sql` - 完整的数据库结构和初始数据
- `/config/ferry.sql` - 基础流程数据

### 8.3 数据库初始化流程

1. 创建数据库: `CREATE DATABASE ferry CHARACTER SET utf8mb4`
2. 导入基础结构: `source config/db.sql`
3. 启动应用，GORM 自动同步表结构
4. 导入初始数据（可选）: `source config/ferry.sql`

---

## 9. 性能优化建议

### 9.1 索引优化

建议为以下字段添加索引：

**用户表 (sys_user)**:
```sql
CREATE INDEX idx_username ON sys_user(username);
CREATE INDEX idx_dept_id ON sys_user(dept_id);
CREATE INDEX idx_role_id ON sys_user(role_id);
CREATE INDEX idx_delete_time ON sys_user(delete_time);
```

**工单表 (p_work_order_info)**:
```sql
CREATE INDEX idx_creator ON p_work_order_info(creator);
CREATE INDEX idx_process ON p_work_order_info(process);
CREATE INDEX idx_is_end ON p_work_order_info(is_end);
CREATE INDEX idx_create_time ON p_work_order_info(create_time);
```

**流转历史表 (p_work_order_circulation_history)**:
```sql
CREATE INDEX idx_work_order ON p_work_order_circulation_history(work_order);
CREATE INDEX idx_processor_id ON p_work_order_circulation_history(processor_id);
```

### 9.2 查询优化

1. **使用分页查询**：避免一次查询大量数据
2. **SELECT 指定字段**：避免 SELECT *
3. **合理使用关联查询**：减少 N+1 查询问题
4. **使用 COUNT 优化**：大表统计时考虑使用近似统计

### 9.3 连接池优化

根据实际并发量调整连接池参数：

```yaml
gorm:
  maxopenconn: 100      # 根据实际情况调整
  maxidleconn: 10       # 建议设置为 maxopenconn 的 10%
```

### 9.4 JSON 字段优化

对于频繁查询的 JSON 字段，考虑：
1. 拆分为独立字段
2. 使用 JSON 虚拟列创建索引 (MySQL 5.7+)
3. 使用缓存存储热点数据

---

## 10. 数据备份与恢复

### 10.1 备份策略

**全量备份**:
```bash
mysqldump -u root -p ferry > ferry_backup_$(date +%Y%m%d).sql
```

**增量备份**:
启用 MySQL binlog，定期备份 binlog 文件

### 10.2 恢复数据

```bash
mysql -u root -p ferry < ferry_backup_20240101.sql
```

### 10.3 建议

1. 每日凌晨执行全量备份
2. 保留最近 7 天的备份文件
3. 每周将备份文件归档到远程存储
4. 定期进行恢复测试

---

## 11. 附录

### 11.1 相关文件路径

| 功能 | 文件路径 |
|------|----------|
| 数据库配置 | `/config/settings.yml` |
| 数据库初始化 | `/database/initialize.go` |
| MySQL 连接 | `/database/mysql.go` |
| 基础模型 | `/models/base/base.go` |
| 自动迁移 | `/models/gorm/gorm.go` |
| 系统模型 | `/models/system/*.go` |
| 流程模型 | `/models/process/*.go` |
| 初始化 SQL | `/config/db.sql` |
| 流程数据 SQL | `/config/ferry.sql` |

### 11.2 数据库工具

- **ORM**: GORM v1.x
- **权限**: Casbin
- **迁移**: GORM AutoMigrate
- **驱动**: github.com/go-sql-driver/mysql

### 11.3 数据库命名规范

- **表名**: 小写字母 + 下划线，使用单数形式
- **系统表**: `sys_` 前缀
- **流程表**: `p_` 前缀
- **字段名**: 小写字母 + 下划线
- **主键**: 统一使用 `id` 或 `{表名}_id`
- **时间字段**: `create_time`, `update_time`, `delete_time`

---

## 12. 总结

Ferry 工单系统的数据库设计具有以下特点：

**优点**:
1. ✅ 模块化设计，职责清晰
2. ✅ 支持软删除，数据可追溯
3. ✅ 使用 ORM，开发效率高
4. ✅ 树形结构设计合理
5. ✅ 基于 Casbin 的权限控制灵活
6. ✅ JSON 字段适合存储配置数据

**改进建议**:
1. 📌 为关键字段添加数据库索引
2. 📌 对于大表考虑分表策略
3. 📌 部分 JSON 字段可以拆分为独立表
4. 📌 增加数据库约束（外键、唯一索引等）
5. 📌 完善数据备份和恢复策略
6. 📌 添加数据库监控和告警

---

**文档版本**: v1.0
**最后更新**: 2024-11-11
**维护者**: Claude Code
**项目**: Ferry 工单系统
