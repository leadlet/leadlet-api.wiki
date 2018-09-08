## Local Deploy

### Backend

```
> docker-compose -f src/main/docker/mysql.yml down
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

```
> mvn -DskipTests package
> heroku login
> heroku config:set SPRING_PROFILES_ACTIVE=prod
> heroku deploy:jar target/leadlet-api-0.0.1-SNAPSHOT.war --app demo-leadlet
> heroku logs --tail -a demo-leadlet
```