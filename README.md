# 基于SpringBoot+Vue的在线陪诊预约系统的设计与实现

**项目编号** `A-092`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-092，基于SpringBoot+Vue的在线陪诊预约系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于SpringBoot+Vue3的在线陪诊预约平台，旨在通过信息化手段整合陪诊服务资源，实现陪诊预约、资质审核、订单跟踪、服务评价的全流程线上化管理。系统覆盖患者、陪诊师、系统管理员三类核心角色。

为管理员提供预约、菜单、Announcement、文件、部门、医院等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- 分配菜单权限（树形菜单勾选）。

#### 核心功能

**系统管理员**

- **登录**　通过专属账号登录后台管理系统。
- **用户管理**　查看所有用户列表（分页），新增/编辑/删除/禁用启用用户，审核陪诊师资质。
- **角色管理**　角色的增删改查，为角色分配菜单权限。
- **菜单管理**　菜单的增删改查（该菜单项在菜单管理和分配菜单中隐藏）。
- **医院管理**　医院信息的增删改查（分页），包括名称、地址、电话、等级、图片、描述。
- **科室管理**　科室信息的增删改查（分页），关联所属医院。
- **陪诊师管理**　查看所有陪诊师（分页），审核资质，查看详情，冻结/解冻账号。
- **订单管理**　查看全平台订单（分页），处理订单，查看详情。
- **评价管理**　查看所有评价（分页），删除违规评价。
- **公告管理**　发布/编辑/删除/查看公告（分页）。
- **投诉管理**　查看/处理投诉（分页），填写处理结果。
- **个人中心**　修改个人信息、密码、上传头像（头像同步右上角显示）。

**患者**

- **注册**　填写用户名、密码、手机号等信息完成注册。
- **登录**　通过账号密码登录系统。
- **首页**　展示个人订单统计、最新公告等。
- **陪诊师浏览**　查看陪诊师列表（分页），按服务区域、评分、价格筛选。
- **陪诊预约**　选择医院、科室、陪诊师、预约日期时间、填写需求，提交预约。
- **我的订单**　查看个人订单列表（分页），支持取消订单、评价操作。
- **我的评价**　查看已发表的评价（分页）。
- **我的收藏**　收藏/取消收藏陪诊师，查看收藏列表（分页）。
- **我的投诉**　提交投诉，查看投诉进度（分页）。
- **公告列表**　查看系统公告（分页）。

**陪诊师**

- **注册**　填写个人信息及资质证明完成注册，等待平台审核。
- **我的档案**　维护个人服务信息：简介、服务区域、资质证明、服务价格。
- **待接订单**　查看待接预约订单（分页），接受/拒绝订单。
- **我的订单**　查看已接订单列表（分页），更新订单状态（开始服务/完成服务）。
- **我的评价**　查看收到的评价（分页），可回复评价。

- **双布局体系**　管理员与陪诊师使用侧边栏管理布局，患者使用顶部导航门户布局，体验差异化。

左侧为品牌展示区域，包含系统名称"COMPANION CARE"和系统简介。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

- **校验预约时间段是否合法（限定为08**　00-10:00、10:00-12:00、13:00-15:00、15:00-17:00）。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/01.jpg)
[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/02.jpg)

[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/03.jpg)
[![演示视频 00:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/04.jpg)

[![演示视频 00:48](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/05.jpg)
[![用户注册页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/06.jpg)

[![陪诊师浏览页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/07.jpg)
[![陪诊预约页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/08.jpg)

[![患者端我的订单页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/09.jpg)
[![陪诊师审核页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-092/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-092」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
