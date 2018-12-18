## Local Deploy

### Backend

```
> docker-compose -f dependencies.yml down
> docker-compose -f dependencies.yml up -d
> ./mvnw -P dev
```
### Frontend
```
> export PORT=3000 
> yarn start
```

## Production Deploy



## Swagger
Start backend with below command:
```
./mvnw -P dev,swagger
```
Browse `http://ns344214.ip-188-165-194.eu:8080/swagger-ui.html` to see documentation.

