# 基于SpringBoot+Vue的房屋租赁系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向城市租房场景的房屋租赁管理平台，针对传统租房市场虚假房源泛滥、线下约看协调耗时、纸质合同不透明以及租后报修响应慢等痛点，将房源真伪审核、多维精选找房、预约看房、电子合同签署、退租结算、故障报修与 AI 租房助手整合于统一系统，构建“房源审核—看房签约—租期维保—退租评价”的租赁服务闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 JWT 与路由守卫实现普通租客、认证房东与系统管理员三角色权限隔离；内置房东资质与房源上架双审核、预约看房状态流转、合同在租房态联动及租后报修工单闭环等核心规则，辅以双端数据看板，适合作为毕业设计、课程设计与房产信息化参考。

## 主要功能模块

- **多角色认证与房东入驻**：支持普通租客、认证房东与管理员登录注册，租客可在门户提交实名资料申请升级为平台认证房东
- **精选房源与求租广场**：门户支持按商圈区域、房源分类、租金区间与户型筛选精选房源，支持收藏房源并发布个人求租需求
- **AI租房助手咨询**：门户内置智能租房助手组件，可根据租客预算、通勤与户型偏好提供找房建议并解答常见租赁政策问题
- **预约看房与进度追踪**：租客可在线提交看房时段预约并跟踪确认进度，房东在工作台审核看房申请并安排线下实地带看
- **房源资产与租客台账**：房东可发布维护房源基础信息、配套设施与实景图片，查看经营概览并统一管理名下在租租客名册
- **电子合同与退租财务**：支持房东创建与管理电子租赁合同，记录押金租金流水、合同到期续签或退租验房结算状态
- **在线报修与口碑评价**：租客入住后可提交房屋设施故障报修工单并对房源服务打分评价，房东在工作台受理派修与回复口碑
- **双审核监管与字典维护**：管理员负责审核新入驻房东资质与待上架房源真实性，并统一维护房源分类、商圈区域与配套设施字典
- **运营数据看板与公告管理**：基于 ECharts 构建平台运营数据看板，实时监控房源规模与交易走势，并支持用户与公告海报维护

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3.5 + Vue Router + Pinia + Element Plus + Vite 5 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E7%B2%BE%E9%80%89%E6%88%BF%E6%BA%90.png" alt="精选房源" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E6%88%91%E7%9A%84%E9%A2%84%E7%BA%A6%E7%9C%8B%E6%88%BF.png" alt="我的预约看房" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E6%88%BF%E4%B8%9C%E7%BB%8F%E8%90%A5%E6%A6%82%E8%A7%88.png" alt="房东经营概览" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E6%88%BF%E6%BA%90%E8%B5%84%E4%BA%A7%E7%AE%A1%E7%90%86.png" alt="房源资产管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E6%95%B0%E6%8D%AE%E8%BF%90%E8%90%A5%E7%9C%8B%E6%9D%BF.png" alt="数据运营看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E6%88%BF%E6%BA%90%E4%B8%8A%E6%9E%B6%E5%AE%A1%E6%A0%B8.png" alt="房源上架审核" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/houserental/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
