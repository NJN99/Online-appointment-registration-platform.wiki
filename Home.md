# 组件配置
* clone `Online-appointment-registration-platform`项目
> `cd ~ && git clone https://github.com/behappy-project/behappy-docker-application.git`
* 创建mysql，并初始化一些表结构和数据
> `cd behappy-docker-application/ && docker-compose -f mysql/docker-compose.yml up -d`
* 启动其他组件
> `docker-compose -f redis/docker-compose.yml up -d && docker-compose -f mongo/docker-compose.yml up -d && docker-compose -f rabbitmq/docker-compose.yaml up -d && docker-compose -f nacos/docker-compose.yml up -d && docker-compose -f sentinel/docker-compose.yml up -d && docker-compose -f xxl-job-admin/docker-compose.yml up -d && docker-compose -f canal/docker-compose.yml up -d && docker-compose -f seata/docker-compose.yml up -d`
* docker-compose方式启动seata
> `docker-compose -f seata/docker-compose.yml up -d`

***

# 服务配置+启动
* 先后端项目，必须启动的模块

`BehappyCmnApplication`

`BehappyGatewayApplication`

`BehappyHospApplication`

`ehappyManagerApplicatio`

`BehappyMsmApplication`

`BehappyOrderApplication`

`BehappyUserApplication`

* 后前端项目

`npm install && npm run dev`

***

# 各服务地址一览
behappy-hospital-user

地址：http://localhost:3000/

behappy-hospital-admin

地址：http://localhost:9528/

医院接口模拟管理系统

地址：http://localhost:9998/

Nacos控制台

地址：http://192.168.56.100:8848/nacos

账户：nacos

密码：nacos

sentinel dashboard

地址：http://192.168.56.100:8858/

账户：sentinel

密码：sentinel

druid控制台

地址：[http://localhost:{服务端口}/druid/login.html](http://localhost:%7B%E6%9C%8D%E5%8A%A1%E7%AB%AF%E5%8F%A3%7D/druid/login.html)

账户：admin

密码：admin

spring doc地址

地址：http://localhost:8088/swagger-ui.html

xxl job admin

地址：http://192.168.56.100:8080/xxl-job-admin/

账户：admin

密码：123456

spring boot admin

地址：http://localhost:8203/

账户：root

密码：root

canal manager

地址：http://192.168.56.100:8089/

账户：admin

密码：123456

rabbitMQ manager

地址：http://192.168.56.100:15672/

账户：root

密码：root
