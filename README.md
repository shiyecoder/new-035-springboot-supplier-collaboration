# 基于SpringBoot+Vue的婚庆策划流程与供应商协同系统

**项目编号** `NEW-035`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-035，基于SpringBoot+Vue的婚庆策划流程与供应商协同系统」。具体材料以回复为准。

## 项目简介

以婚礼项目为主线，管理筹备节点、供应商档期与合同、预算与付款、当天流程单，供应商在线确认档期，预算超支自动预警。

一场婚礼涉及酒店、摄影、化妆、花艺、主持五六个供应商，策划师用 Excel 排期，谁哪天有档期、定金付了没、现场物料清单是什么，全靠脑子记。

#### 适用角色

- **新人**　查看筹备进度、确认方案与预算、付款。
- **策划师**　建项目、排节点、对接供应商、出流程单。
- **供应商**　维护档期、确认接单、上传合同与报价。
- **店长**　供应商管理、毛利分析、异常处理。

#### 核心功能

**项目与节点**

- **项目建档**　日期、预算、风格、新人信息。
- **节点模板**　按婚礼日期自动倒排任务。
- **延期预警**　截止前 3 天未完成标红。

**供应商协同**

- **档期确认**　供应商确认当天可接。
- **合同与付款**　合同上传、定金与尾款计划。

**预算与执行**

- **流程单**　当天时间轴，各方确认。
- **结算与毛利**　尾款结算后算毛利。

#### 业务流程与规则

**核心业务流程**

策划师建婚礼项目，录入日期、预算、风格。按筹备节点拆解任务（定场地、定婚纱、试妆等）并设置截止日。向供应商询价，供应商确认档期并上传报价。签约付定金，合同与付款计划入库。婚礼前 7 天生成当天流程单，各方确认。婚礼结束结算尾款，项目归档并计算毛利。

**关键业务规则**

合同金额累计超过预算 10% 时自动预警并需店长确认。同一供应商同一日期只能确认一个婚礼项目。流程单每次修改版本号 +1，各方需重新确认。定金未付的合同不可标记为已签。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **婚礼项目**　相关记录包括项目号、新人姓名、婚礼日期、预算、风格、策划师、筹备中、待执行、已完成、已取消。
- **筹备节点**　相关记录包括项目、任务名、类别、截止日、负责人、待办、进行中、已完成、已延期。
- **供应商**　相关记录包括名称、类别、联系人、电话、评分、合作次数。
- **合同**　相关记录包括项目、供应商、合同金额、定金、合同文件、付款计划 JSON、待签、已签、已付清。
- **当天流程单**　相关记录包括项目、时间点与事项 JSON、各方是否确认、版本号。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用婚礼项目、筹备节点、供应商定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-035/10.jpg)

### 功能要点

- 项目与节点

- 供应商协同

- 预算与执行

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-035」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
