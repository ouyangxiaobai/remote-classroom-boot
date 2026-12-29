# 疫情期间网课与课程表管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/53882) · [GitHub](https://github.com/ouyangxiaobai/remote-classroom-boot) · [Gitee](https://gitee.com/asdfasdasdfe/remote-classroom-boot)

课程按分类和班级组织，教师维护授课内容，学生可查看课表并参与讨论。BanjiController、JiaoshiController 和 KechengbiaoController 分别管理班级、教师和课表。此版与另一份网课资料共用 springboot38dw8 上下文，数据库独立。并行运行请修改 server.port 和对应前端请求地址。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 课程门户

![课程门户](docs/1.png)

### 课程内容

![课程内容](docs/2.png)

### 教学资料编辑

![教学资料编辑](docs/3.png)

### 课程信息维护

![课程信息维护](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 16 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE yqqjwkgl CHARACTER SET utf8mb4;
USE yqqjwkgl;
SOURCE schema.sql;
~~~

## 部署应用

修改 [数据源](src/main/resources/application.yml)，使用 JDK 8 和 Maven 启动 com.SpringbootSchemaApplication。上下文为 `/springboot38dw8`，默认端口 8080。前台页面从 [index.html](src/main/resources/front/front/index.html) 进入。在 [管理端](src/main/resources/admin/admin/package.json) 所在目录执行 `npm install` 和 `npm run serve`。核对前端请求前缀与后端上下文。 重置口令采用随机值，测试前请自行配置口令发放流程。

请勿将本机数据库口令提交到仓库。

## 功能检查

新建测试班级和教师，安排一节课程，再从课表核对授课时间。发布一条课堂讨论，检查学生侧的显示。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
