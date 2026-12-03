# ExpressShop

基于 Node.js、Express 和 MongoDB 开发的商城后端系统，为微信小程序商城及 Web 管理端提供 RESTful API。

## 功能模块

- 用户认证：微信小程序登录、JWT 身份认证
- 商品管理：商品维护、分页查询、分类筛选、图片上传
- 分类管理：商品分类增删改查
- 购物车：商品添加、数量修改、选中状态管理
- 订单管理：订单创建、查询、状态更新及删除
- 收货地址：地址维护、默认地址设置
- 内容管理：轮播图管理、视频上传
- 管理员管理：账号注册、登录、密码修改

## 技术栈

| 技术 | 用途 |
| --- | --- |
| Node.js | 服务端运行环境 |
| Express | Web 服务框架 |
| MongoDB | 数据存储 |
| Mongoose | 数据模型与数据库操作 |
| JWT | 用户身份认证 |
| bcrypt | 密码哈希 |
| Formidable | 文件上传 |
| Morgan | 请求日志 |

## 项目结构

```text
expressshop/
├── bin/             # 服务启动入口
├── config/          # 配置文件
├── controllers/     # 业务逻辑
├── db/              # 数据库连接
├── middlewares/     # 中间件
├── models/          # 数据模型
├── public/          # 静态资源
├── routes/          # 接口路由
│   ├── web/         # Web 管理端
│   └── wx/          # 微信小程序端
├── utils/           # 通用工具
├── app.js           # 应用入口
└── package.json
```

## 快速开始

### 安装依赖

```bash
git clone https://github.com/marineyulxl/expressshop.git
cd expressshop
npm install
```

### 配置数据库

安装并启动 MongoDB，修改 `config/config.js`：

```js
module.exports = {
  DBHOST: '127.0.0.1',
  DBPORT: 27017,
  DBNAME: 'shop'
}
```

使用微信小程序登录前，需要配置自己的小程序凭据。

### 启动项目

```bash
npm start
```

默认访问地址：http://localhost:3000

## 项目特点

- 采用路由、控制器、数据模型分层架构
- 基于 RESTful API 实现前后端分离
- 支持 JWT 身份认证
- 支持商品分页、筛选及排序查询
- 支持图片与视频文件上传
- 同时支持微信小程序端和 Web 管理端
