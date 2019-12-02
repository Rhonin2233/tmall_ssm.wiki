# 项目总结
### 项目功能一览
![](https://github.com/Rhonin2233/image/blob/master/%E5%9B%BE%E7%89%871.png)
### 前台总结
前台页面设计参考网上模板，有参照写起来比较省心，使用BootStrap框架，异步数据处理是通过JQuery方式
### 首页
![](https://github.com/Rhonin2233/image/blob/master/%E5%9B%BE%E7%89%872.png)
![](https://github.com/Rhonin2233/image/blob/master/3.png)
首页动态包含三个公共页面，顶部用户状态页面，搜索页面，底部页面，中间是分类信息和各分类下部分产品展示
### 搜索页面
![](https://github.com/Rhonin2233/image/blob/master/4.png)
### 分类产品页面
![](https://github.com/Rhonin2233/image/blob/master/5.png)
显示该分类下的产品，加入了排序功能
### 产品详情页面
![](https://github.com/Rhonin2233/image/blob/master/6.png)
展示产品参数，图片和相关评价
### 注册页面
![](https://github.com/Rhonin2233/image/blob/master/zc.png)
### 登录页面
![](https://github.com/Rhonin2233/image/blob/master/7.png)

***
然后是需要登录后才能访问的页面,登录后购买的业务流程：
1. 立即购买/购物车结算
2. 生成订单并付款
3. 发货
4. 确认收货
5. 评价
### 购买页面
![](https://github.com/Rhonin2233/image/blob/master/8.png)
立即购买和购物车结算会跳到该页面，填入收货人相关信息
### 购物车页面
![](https://github.com/Rhonin2233/image/blob/master/9.png)
点击页面顶部购物车进入,可以删除已添加商品，调整商品数量
### 评价页面
![](https://github.com/Rhonin2233/image/blob/master/pj.png)
对该订单下所有商品进行评价
### 我的订单页面
![](https://github.com/Rhonin2233/image/blob/master/10.png)
查看所有订单，可以对订单状态进行分类查询，可以对订单执行确认收货，评价操作
### 确认收货页面
![](https://github.com/Rhonin2233/image/blob/master/sh.png)

***
### 后台总结
后台也是使用BootStrap框架，相比前台内容较少，复杂度不高
### 分类管理
![](https://github.com/Rhonin2233/image/blob/master/11.png)
对分类的添加，修改，删除操作，删除因为外键约束会先检查该分类下产品是否为空，才能进行该操作
### 产品管理
![](https://github.com/Rhonin2233/image/blob/master/22.png)
对产品的添加，修改，删除操作
### 产品图片管理
![](https://github.com/Rhonin2233/image/blob/master/33.png)
更改，删除产品图片
### 产品属性管理
![](https://github.com/Rhonin2233/image/blob/master/44.png)
使用异步处理方式，修改完自动保存到服务器
### 用户管理
![](https://github.com/Rhonin2233/image/blob/master/55.png)
### 订单代理
![](https://github.com/Rhonin2233/image/blob/master/66.png)
查看订单详情，执行发货操作
