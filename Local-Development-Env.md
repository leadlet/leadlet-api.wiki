## Local Deploy

### Backend

```
> docker-compose -f src/main/docker/mysql.yml down
> # continue if says default network not found
> docker-compose -f src/main/docker/mysql.yml up -d
> docker-compose -f src/main/docker/elasticsearch.yml up -d
> export PORT=8080 
> ./mvnw -P dev
```
### Frontend
```
> export PORT=3000 
> yarn start
```

## Production Deploy

