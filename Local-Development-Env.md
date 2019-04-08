## Local Deploy

### Backend

```
> docker-compose -f dependencies.yml down
> docker-compose -f dependencies.yml up -d
> ./mvnw -P dev
```
### Frontend
```
> yarn start
```

### Login Info

user: manager@test.com
pass: test

user:agent@test.com
pass: test


## Production Deploy



## Swagger
Start backend with below command:
```
./mvnw -P dev,swagger
```
Browse `http://ns344214.ip-188-165-194.eu:8080/swagger-ui.html` to see documentation.
