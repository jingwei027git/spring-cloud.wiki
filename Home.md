Welcome to the spring-cloud wiki!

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

### spring-cloud-bus-rabbitmq Settings:
```
>> rabbitmqctl add_user david 2lduoijr
>> rabbitmqctl set_user_tags david monitoring policymaker
>> rabbitmqctl set_permissions david ".*" ".*" ".*"
>> rabbitmqctl list_user_permissions david
```

### spring-boot-starter-data-redis Settings:
```
(1) redis.windows.conf (windows) : uncomment # requirepass ==> requirepass 12345678
(2) C:\Program Files\Redis>redis-cli -h localhost -p 6379 -a 12345678
(3) localhost:6379> config set requirepass "12345"
(4) localhost:6379> auth 12345
(5) OK
```

```
spring.redis.host=localhost
spring.redis.password=12345
spring.redis.port=6379
```

### spring-session with spring-boot-starter-data
```
http://www.infoq.com/cn/articles/Next-Generation-Session-Management-with-Spring-Session
```
