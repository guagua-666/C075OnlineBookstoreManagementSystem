<p><h1 align="center">75.网上书店管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于springboot的网上书店管理系统：前端thymeleaf、js、layui，后端 maven、springmvc、spring、mybatis，集成书籍管理、分类管理、订单管理、图书浏览、购物车，在线购买等功能于一体的系统。

### 访问与账号

- 用户端登录地址：http://localhost:8080/login
- 管理端登录地址：http://localhost:8080/admin/login
- 用户：zhangsan 123456
- 管理员：admin 123456

### 技术实现

- 前端：Thymeleaf
- 后端：Spring Boot
- 数据访问：MyBatis
- 项目类型：Spring Boot Web 应用

### 核心代码模块

- 核心类：AdminRouterController、BookController、BookDisplayController、CategoryController、ClientRouterController、ImageUploadController、LoginRegisterController、OrderController、ShoppingCartController、UserCenterController、UserController、BookDisplayMapper
- 页面文件：details.html、index.html、login.html、register.html、shopping_cart.html、user_orders.html、_adminfragment.html、_fragment.html、add_book.html、books.html

### 主要功能

#### 用户

- 基本功能：登录，注册，退出
- 首页：全局图书搜索，图书分类列表
- 图书在线购买：图书详情，立即购买，加入购物车，购物车列表，收货信息填写，订单提交
- 我的订单：订单列表查询，订单详情查看，删除订单

#### 管理员

- 书籍管理：书籍信息的删改查，多条件搜索查询
- 分类管理：分类信息的增删改查，关键词查询
- 订单管理：订单列表，订单查看详情，订单信息编辑，订单删除，订单发货，多条件搜索查询
- 用户管理：用户信息的查询，编辑，删除
- 上架书籍：书籍信息的录入，录入信息需要提前配置好数据分类，书籍图片上传

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)

