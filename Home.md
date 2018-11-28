Welcome to the leadlet-api wiki!
## Api Doc
Start backend with below command:
```
./mvnw -P dev,swagger
```
Browse `http://localhost:8080/swagger-ui.html` to see documentation.

## Authentication
Leadlet provides basic authentication.

```
curl -X POST "http://localhost:8080/api/authenticate" -H "accept: */*" -H "Content-Type: aplication/json" -d '{ "password": "test", "username": "bfurmonger0@xinhuanet.com"}'

{
  "id" : 10,
  "login" : "bfurmonger0@xinhuanet.com",
  "firstName" : "Bartie",
  "lastName" : "Furmonger",
  "imageUrl" : "",
  "activated" : true,
  "langKey" : "en",
  "createdBy" : null,
  "createdDate" : null,
  "lastModifiedBy" : null,
  "lastModifiedDate" : null,
  "authorities" : [ {
    "name" : "ROLE_MANAGER"
  } ],
  "jwt" : "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJiZnVybW9uZ2VyMEB4aW5odWFuZXQuY29tIiwiYXV0aCI6IlJPTEVfTUFOQUdFUiIsImFjY291bnQiOjEsImV4cCI6MTU0MzUyMTI1Mn0.esymg6voBWXcaupgHeFxiKQsg9BH8VUujC54kAuVT_bBAqJ1fEqLt4JDB7CvOjvQBa6gwMRWowmNwxD4Sr10UA"
}

```

## Pagination
Requests that return multiple items will be paginated to 20 items by default. You can specify further pages with the ?page parameter. For some resources, you can also set a custom page size up to 100 with the ?size parameter. 

```
curl 'https://api.github.com/user/repos?page=2&per_page=100'
```
