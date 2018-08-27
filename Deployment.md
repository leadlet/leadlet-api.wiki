## Heroku Deploy

```
> mvn -DskipTests package
> heroku login
> heroku config:set SPRING_PROFILES_ACTIVE=prod
> heroku deploy:jar target/leadlet-api-0.0.1-SNAPSHOT.war --app demo-leadlet
> heroku logs --tail -a demo-leadlet
```