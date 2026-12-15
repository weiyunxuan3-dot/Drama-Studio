# 微短剧剧本管理系统（Drama Studio）

## 一、项目简介

本项目是广东外语外贸大学软件工程辅修专业《软件工程综合实践》课程设计项目，面向微短剧创作过程中的剧本、人物及分集内容管理需求，采用前后端分离架构，实现相关数据的集中管理与维护。

## 二、主要功能

- 首页概览：剧本数量、人物数量及分集数量统计。
- 剧本管理：剧本查询、关键词搜索、新增、编辑及删除。
- 人物管理：人物信息查询、新增、编辑及删除。
- 分集管理：分集剧情查询、新增、编辑及删除。
- 辅助功能：表单校验、删除确认及操作结果提示。

## 三、技术栈

| 类别 | 技术 |
|---|---|
| 后端框架 | Spring Boot |
| 持久层框架 | MyBatis-Plus |
| 数据库 | MySQL 8.0 |
| 前端框架 | Vue 3 |
| UI组件库 | Element Plus |
| HTTP请求 | Axios |
| 接口文档 | Swagger / OpenAPI |
| 接口测试 | Postman |
| 项目构建 | Maven |
| 开发工具 | IntelliJ IDEA |

## 四、项目结构

- drama-manager：后端项目源代码
- drama-frontend：前端项目源代码
- drama_db.sql：数据库结构及初始数据

## 五、项目运行说明

1. 将 drama_db.sql 导入 MySQL 数据库。
2. 修改后端项目配置文件中的数据库连接地址、端口、用户名及密码。
3. 使用 IntelliJ IDEA 打开 drama-manager 项目，加载 Maven 依赖并启动 Spring Boot。
4. 使用浏览器打开前端项目中的 index.html 页面，确保前端能够访问后端接口。

后端服务地址：http://localhost:8080

Swagger接口文档：http://localhost:8080/v3/api-docs

## 六、项目特点

本系统采用REST风格进行接口设计，通过统一响应体规范接口返回结果，使用Lombok简化实体类代码，并通过Swagger生成接口文档、Postman进行接口测试。前端通过Axios与后端进行数据交互，实现完整的剧本、人物及分集管理功能。

