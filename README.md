# 民宿房态与保洁协同管理系统

**项目编号** `044`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 044，民宿房态与保洁协同管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

面向单店或小型连锁民宿，解决房间日历、客户预订、入住退房、保洁派工、客房检查、维修停房和线下财务台账之间信息不同步的问题。系统突出房态与员工任务协同，不对接第三方 OTA 和在线支付平台。

#### 适用角色

- **住客/预订人**　查询房型、提交预订、查看入住须知和提交服务评价。
- **前台人员**　处理预订、入住、续住、换房、退房、收退款和发票信息登记。
- **维修人员**　处理客房故障、记录维修过程和恢复可售时间。
- **店长/管理员**　维护门店资源、审核异常、查看经营数据和系统配置。

#### 核心功能

**门店与房型展示**

展示门店信息、房型介绍、设施服务、入住规则、交通说明和图片。支持按门店、日期、入住人数、房型和可订状态查询。房型详情展示床型、面积、标准人数、加客规则和剩余房量。

**房间与房态管理**

维护门店、楼层、房号、房型、设施、基础价格和启停状态。房态包括空闲可售、已预订、已入住、待保洁、待检查、维修中和停用。

支持待确认、已确认、已取消、已入住、已完成和爽约状态。

**入住服务管理**

为已确认预订分配具体房间并登记入住人和紧急联系人。支持续住、提前退房、换房、加客和特殊需求记录。换房时检查目标房状态并保留原房、新房和操作人记录。

**保洁任务管理**

退房后自动生成退房保洁任务，也可创建日常保洁和加急任务。店长或前台分配保洁人员、计划完成时间和检查标准。保洁人员记录开始、完成时间，上传清洁后照片和异常说明。

记录布草送洗、回收以及一次性用品领用和房间消耗。

维修期间自动锁定房间，禁止产生新预订。

**费用与线下结算**

记录房费、加客费、用品赔偿、维修赔偿、优惠、押金和退款。支持现金、微信、支付宝等线下方式登记，不连接在线支付接口。生成预订费用明细、日结汇总和经办人交班记录。

**评价与服务反馈**

住客退房后对卫生、设施、服务和位置进行评价。店长可回复评价并为低评分创建跟进任务。统计常见问题、房间低评分次数和服务改进完成情况。

保洁与维修人员只能查看分配给本人或所属门店的任务。

**数据统计需求**

首页展示今日入住、今日退房、在住房、待保洁、维修房和当月收入。图表包括入住率趋势、房型收入占比、预订来源、保洁及时率、维修类型和评分趋势。

#### 业务流程与规则

**关键业务流程与规则**

房间维护 → 日期查询 → 预订确认 → 分房入住 → 退房 → 保洁 → 检查 → 恢复可售。有效预订和维修停房均占用房量，任何日期不得超售。费用冲减、退款和房态强制修改必须记录原因与审批人。

- **主流程**　预订确认→待入住→入住中→待退房→待保洁→检查完成→可售。

#### 系统设计

**技术与运行要求**

数据库使用 MySQL 8。开发运行环境为 JDK 17、Node.js 18、Maven 3.9。统一接口响应、分页、异常处理、时间格式、权限校验和数据字典。所有列表分页，菜单按角色动态获取，关键业务操作保留审计日志。

#### 可演示的业务场景

**验收范围**

完成房态、预订、入住、换房、退房、保洁、检查、维修、结算和评价闭环。测试数据覆盖多门店、跨日入住、续住、换房、维修停房和保洁退回。不要求第三方 OTA 对接、在线支付、公安住宿接口和智能门锁控制。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/044/10.jpg)

### 功能要点

- 门店与房型展示

- 房间与房态管理

- 预订管理

- 入住服务管理

- 保洁任务管理

- 客房检查与用品管理

- 维修与停房管理

- 费用与线下结算

### 演示视频

原项目包含演示视频。联系时发送「购买项目 044」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
