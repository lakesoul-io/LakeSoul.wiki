## Language
|[English](https://github.com/meta-soul/LakeSoul/wiki/Home)     | [中文（简体）](https://github.com/meta-soul/LakeSoul/wiki/Home-zh-CN)     |
|------|-----|

## LakeSoul 文档

### 一、[特性介绍](https://github.com/meta-soul/LakeSoul/wiki/Home-zh-CN)

### 二、 [和其他数据湖框架对比](https://github.com/meta-soul/LakeSoul/wiki/和其他数据湖框架对比)

### 三、 [快速开始](https://github.com/meta-soul/LakeSoul/wiki/快速开始)

### 四、 [使用文档](https://github.com/meta-soul/LakeSoul/wiki/使用文档)
- [在你的 Spark 项目中引入依赖](https://github.com/meta-soul/LakeSoul/wiki/使用文档#在你的-spark-项目中引入依赖)
- [使用文档](https://github.com/meta-soul/LakeSoul/wiki/使用文档#使用文档)
  - [1. 创建和写入 LakeSoulTable](https://github.com/meta-soul/LakeSoul/wiki/使用文档#1-创建和写入-lakesoultable)
    - [1.1 Table Name](https://github.com/meta-soul/LakeSoul/wiki/使用文档#11-table-name)
    - [1.2 元数据管理](https://github.com/meta-soul/LakeSoul/wiki/使用文档#12-元数据管理)
    - [1.3 Partition](https://github.com/meta-soul/LakeSoul/wiki/使用文档#13-partition)
    - [1.4 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#14-代码示例)
  - [2. Read LakeSoulTable](https://github.com/meta-soul/LakeSoul/wiki/使用文档#2-read-lakesoultable)
    - [2.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#21-代码示例)
  - [3. Upsert LakeSoulTable](https://github.com/meta-soul/LakeSoul/wiki/使用文档#3-upsert-lakesoultable)
    - [3.1 Batch](https://github.com/meta-soul/LakeSoul/wiki/使用文档#31-batch)
      - [3.1.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#311-代码示例)
    - [3.2 Streaming 支持](https://github.com/meta-soul/LakeSoul/wiki/使用文档#32-streaming-支持)
  - [4. Update LakeSoulTable](https://github.com/meta-soul/LakeSoul/wiki/使用文档#4-update-lakesoultable)
    - [4.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#41-代码示例)
  - [5. Delete Data](https://github.com/meta-soul/LakeSoul/wiki/使用文档#5-delete-data)
    - [5.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#51-代码示例)
  - [6. Compaction](https://github.com/meta-soul/LakeSoul/wiki/使用文档#6-compaction)
    - [6.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#61-代码示例)
  - [7. 使用 Spark SQL 操作 LakeSoulTable](https://github.com/meta-soul/LakeSoul/wiki/使用文档#7-使用-spark-sql-操作-lakesoultable)
    - [7.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#71-代码示例)
  - [8. Operator on Hash Primary Keys](https://github.com/meta-soul/LakeSoul/wiki/使用文档#8-operator-on-hash-primary-keys)
    - [8.1 Join on Hash Keys](https://github.com/meta-soul/LakeSoul/wiki/使用文档#81-join-on-hash-keys)
    - [8.2 Intersect/Except on Hash Keys](https://github.com/meta-soul/LakeSoul/wiki/使用文档#82-intersectexcept-on-hash-keys)
    - [8.3 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#83-代码示例)
  - [9. Schema 演进](https://github.com/meta-soul/LakeSoul/wiki/使用文档#9-schema-演进)
    - [9.1 Merge Schema](https://github.com/meta-soul/LakeSoul/wiki/使用文档#91-merge-schema)
    - [9.2 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#92-代码示例)
  - [10. Drop Partition](https://github.com/meta-soul/LakeSoul/wiki/使用文档#10-drop-partition)
    - [10.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#101-代码示例)
  - [11. Drop Table](https://github.com/meta-soul/LakeSoul/wiki/使用文档#11-drop-table)
    - [11.1 代码示例](https://github.com/meta-soul/LakeSoul/wiki/使用文档#111-代码示例)