# 集装箱堆场管理系统 ER 图

> Mermaid 源码，可直接在支持 Mermaid 的 Markdown 查看器（VS Code / GitHub / Typora）渲染。
> 也可以用 <https://mermaid.live> 导出 PNG 贴进课程设计报告。

## 一、实体关系图（概念模型）

```mermaid
erDiagram
    CUSTOMER_TYPE ||--o{ CUSTOMER : "分类"
    CUSTOMER ||--o{ CONTAINER : "当前归属"
    CONTAINER_CATEGORY ||--o{ CONTAINER : "箱型"
    CUSTOMER ||--o{ CONTAINER_ORDER : "提箱"
    CONTAINER ||--o{ CONTAINER_ORDER : "被提"
    ADMIN ||--o{ CONTAINER_ORDER : "提箱经办"
    ADMIN ||--o{ CONTAINER_ORDER : "还箱经办"
    CONTAINER ||--o{ CONTAINER_STATUS_LOG : "状态变更"

    CUSTOMER_TYPE {
        bigint id PK
        varchar type_code UK "VIP/NORMAL"
        varchar type_name
        varchar description
    }

    CUSTOMER {
        bigint id PK
        varchar customer_code UK
        varchar customer_name
        bigint type_id FK
        varchar contact_person
        varchar phone
        varchar email
        varchar address
        tinyint status "1正常 0停用"
    }

    CONTAINER_CATEGORY {
        bigint id PK
        varchar category_code UK "20GP/40HQ"
        varchar category_name
        tinyint size_ft "20/40/45"
        decimal teu "1/2/2.25"
        decimal max_weight_kg
    }

    CONTAINER {
        bigint id PK
        varchar container_no UK "ISO 6346"
        bigint category_id FK
        bigint customer_id FK "可空：空箱"
        enum status "IN/OUT/MAINTENANCE/SCRAPPED"
        varchar yard_position
        date manufacture_date
    }

    ADMIN {
        bigint id PK
        varchar username UK
        varchar password_hash
        varchar real_name
        enum role "ADMIN/OPERATOR"
        tinyint status
        datetime last_login_at
    }

    CONTAINER_ORDER {
        bigint id PK
        varchar order_no UK "PK+日期+序号"
        bigint container_id FK
        bigint customer_id FK
        bigint pickup_admin_id FK
        bigint return_admin_id FK "可空"
        datetime pickup_time
        datetime planned_return_time
        datetime return_time "空=未还"
        enum status "PICKED/RETURNED/CANCELLED"
        tinyint active_flag "生成列：未还=1，已还=NULL"
    }

    CONTAINER_STATUS_LOG {
        bigint id PK
        bigint container_id FK
        bigint order_id
        varchar old_status
        varchar new_status
        varchar operator
        datetime changed_at
    }
```

## 二、联系说明

| 联系 | 基数 | 说明 |
|---|---|---|
| 客户类别 — 客户 | 1 : N | 一个类别下有多个客户；删除类别前必须无客户（RESTRICT） |
| 客户 — 集装箱 | 1 : N | 箱子当前归属一个客户，空箱允许 `customer_id IS NULL` |
| 集装箱类别 — 集装箱 | 1 : N | 箱型决定尺寸与 TEU 折算，删除箱型前必须无箱 |
| 客户 — 提还箱单 | 1 : N | 一个客户可以有多张历史单据 |
| 集装箱 — 提还箱单 | 1 : N | 一个箱有多次提还历史，但**同时最多一张未还单**（`uk_container_active`） |
| 管理员 — 提还箱单 | 1 : N | 提箱与还箱可以是不同经办人 |
| 集装箱 — 状态流水 | 1 : N | 每次状态变更由触发器写一条，`ON DELETE CASCADE` |

## 三、状态机

```mermaid
stateDiagram-v2
    [*] --> IN
    IN --> OUT : 提箱
    OUT --> IN : 还箱
    IN --> MAINTENANCE : 送修
    OUT --> MAINTENANCE : 提走期间送修（异常场景）
    MAINTENANCE --> IN : 维修完成
    IN --> SCRAPPED : 报废
    OUT --> SCRAPPED : 报废
    MAINTENANCE --> SCRAPPED : 报废
    SCRAPPED --> [*]
```

> 合法迁移共 8 条，由 `trg_container_before_update` 在数据库层校验，非法迁移直接 `SIGNAL SQLSTATE '45000'` 并回滚整个事务。
