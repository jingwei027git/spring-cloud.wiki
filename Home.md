Welcome to the spring-cloud wiki!

![LoginPage](https://drive.google.com/open?id=0B-2luXxvLOiJb25xYy15WTZTTUk)

## Boot Sequence ###
1. Eureka Server
1. Config Server
1. Zuul Gateway
1. Domain-service or Web-action

## Universal username and password ##
1. username `softpower`
1. password `************3`

## Install MySql and create database ###
1. name `spring-cloud`
1. collation `utf8mb4_general_ci`

## Install rabbitmq (spring cloud bus):
```
>> rabbitmqctl add_user softpower ************3
>> rabbitmqctl set_user_tags softpower monitoring policymaker **(ignore this line)**
>> rabbitmqctl set_permissions softpower ".*" ".*" ".*"
>> rabbitmqctl list_user_permissions softpower
```

## Install redis (spring session):
```
(1) redis.windows.conf (windows) : uncomment # requirepass ==> requirepass ************3
(2) C:\Program Files\Redis>redis-cli -h localhost -p 6379 -a ************3
(3) localhost:6379> config set requirepass "************3"
(4) localhost:6379> auth ************3
(5) OK
```

```
spring.redis.host=localhost
spring.redis.password=************3
spring.redis.port=6379
```

## spring-session with spring-boot-starter-data
```
http://www.infoq.com/cn/articles/Next-Generation-Session-Management-with-Spring-Session
```


## spring-web
```
(1) Before launch spring web, EUREKA server and CONFIG server should boot ready.
(2) Account is admin / admin123
(3) For developer should run "npm install" at <your_path>/cloud-web-action/src/main/resources/templates on first time.
```