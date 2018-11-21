1. Create runnable jar
```
mvn clean install
```
1. Install mysql and create a database named `leadlet_api`
1. Create a user for this database and set username and password to environment
```
export MYSQL_USERNAME=myusername
export MYSQL_PASSWORD=mypassword
```
1. Update datasource url for mysql in this [line](https://github.com/leadlet/leadlet-api/blob/master/src/main/resources/config/application-prod.yml#L34)
1. Install Elasticsearch
1. Put Elasticsearch username and password to environment
```
export ES_USERNAME=esuser
export ES_PASSWORD=espassword
```
1. Update host for Elasticsearch in this [file](https://github.com/leadlet/leadlet-api/blob/master/src/main/resources/config/application-prod.yml#L65)
1. Run app 
```
java -jar target/leadlet.xyx.jar

```