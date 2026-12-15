# 基于SpringBoot+Vue的轻量化班级作业提交与反馈系统设计与实现

**项目编号** `A-202`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-202，基于SpringBoot+Vue的轻量化班级作业提交与反馈系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个面向高校班级的作业提交与反馈管理平台，采用前后端分离架构（Vue + Spring Boot + MySQL），包含 学生端、教师端、管理员端 三个角色，覆盖"作业发布→提交→批阅→反馈→统计"全流程。

线下作业普遍存在收发繁琐、批阅周期长、反馈不及时、统计困难等问题，难以支撑"以学生为中心"的过程化教学评价。

#### 适用角色

- **学生**　查看本人作业、提交作业、查看成绩与反馈、接收通知。
- **教师**　管理所教班级课程、发布/编辑作业、批阅评分、查看统计。
- **管理员**　最高权限，管理所有用户、审核注册、系统配置、数据统计。

#### 核心功能

**注册审核管理 ⭐（补充需求）**

- **学生注册审核**　学生提交注册申请后，管理员在后台审核，审核通过后学生方可登录使用系统。
- **教师注册审核**　教师提交注册申请后，管理员审核通过后方可使用系统。
- **审核操作包括**　通过、驳回（可填写驳回原因）。
- 提供待审核列表，支持按注册时间、角色类型筛选。

批量导入/导出学生和教师账号（支持 Excel）。

发布平台使用指南、维护通知、教学安排等全局性公告。

**日志与审计管理**

查看作业操作记录（提交、批改、重交）。操作日志支持按时间、用户、操作类型筛选。

**数据导出与报表**

支持按学期、班级、课程导出《作业完成情况汇总表》。支持导出《教师批阅工作量统计表》。

教师使用工号和密码进行注册。

**作业发布与管理（核心功能）**

在指定的班级-科目下发布作业 ⭐。创建并发布平时作业或考试试卷任务。

在作业未截止前，可修改已发布的作业内容。

查看班级各学生的作业提交状态（已交/未交/迟交）。

- **通知类型**　延期说明、重点提示、范例展示、考试安排等。

查看教师发布的课程大纲、考核方式、成绩构成等要求说明。

- **状态标识**　未提交 / 已提交 / 已批改 / 需重交 / 迟交。

查看是否超时、是否被退回等完整记录。

展示本学期各课程作业提交率、按时提交率、平均得分。

文件安全校验（防止恶意文件上传）。

作业发布/截止/批改完成自动触发通知。

**数据模型核心实体（参考）**

- **用户(User)**　id, 用户名, 密码, 角色(学生/教师/管理员), 审核状态, 联系方式。
- **作业(Homework)**　id, 标题, 内容, 截止时间, 班级id, 科目id, 教师id, 类型, 允许提交格式。
- **作业提交(Submission)**　id, 作业id, 学生id, 文本内容, 图片路径, 文件路径, 提交时间, 状态。
- **批阅记录(Review)**　id, 提交id, 分数, 评语, 等级, 是否打回。

#### 业务流程与规则

每次接口调用通过 v-loading 显示遮罩，避免重复点击。

**批阅业务规则**

- **教师可填写**　分数 score、评语 comment、等级 level、是否打回 is_returned、是否优秀 is_excellent。
- 打回 (is_returned=1) → submission 状态变为 RETURNED。否则变为 GRADED。
- 修改已批阅的成绩自动写入 grade_change_log，可追溯。

#### 系统设计

针对题库组卷模式，本系统实现了题型自适应自动评分。算法位于 SubmissionServiceImpl#autoGrade。

## 界面截图

[![流浪动物收藏模块效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/01.jpg)
[![浏览动物信息效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/02.jpg)

[![领养效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/03.jpg)
[![流浪动物花费效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/04.jpg)

[![个人信息效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/05.jpg)
[![动物助养效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/06.jpg)

[![动物助养效果图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-202/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
