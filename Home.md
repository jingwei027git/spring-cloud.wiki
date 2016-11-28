Welcome to the spring-cloud wiki!

### spring-cloud-bus-rabbitmq Settings:
```
>> rabbitmqctl add_user david 2lduoijr
>> rabbitmqctl set_user_tags david monitoring policymaker
>> rabbitmqctl set_permissions david ".*" ".*" ".*"
>> rabbitmqctl list_user_permissions david
```