1. Create runnable jar
```
mvn clean install
```
2. Install mysql and create a database named `leadlet_api`
3. Create a user for this database and set username and password to environment
```
export MYSQL_USERNAME=myusername
export MYSQL_PASSWORD=mypassword
```
4. Update datasource url for mysql in this [line](https://github.com/leadlet/leadlet-api/blob/master/src/main/resources/config/application-prod.yml#L34)
5. Install Elasticsearch
6. Put Elasticsearch username and password to environment
```
export ES_USERNAME=esuser
export ES_PASSWORD=espassword
```
7. Update host for Elasticsearch in this [file](https://github.com/leadlet/leadlet-api/blob/master/src/main/resources/config/application-prod.yml#L65)
8. Run app 
```
java -jar target/leadlet.xyx.jar

```