# Service backend


Is [Play!](https://www.playframework.com/) application in version 2.4.

## Usage

is used as microservice in [play-main-microservice-app](https://github.com/peterszatmary/play-main-microservice-app/wiki/Play!-reactive-microservices-example) project.

You can use this project also standalone or with other two

- [play-service-one](https://github.com/peterszatmary/play-service-one)
- [play-main-microservice-app](https://github.com/peterszatmary/play-main-microservice-app/)

### Application.selectOneFriend(id : Long)
- GET  /backend/friend/:id  
- select one friend by id from mysql database
- check with ```curl -N -X GET http://localhost:{port here, probably 9000}/backend/friend/{id number}``` or with browser

```java
  public F.Promise<Result> selectOneFriend(long id) {
        return F.Promise.promise(() -> dao.selectOneFriend(id) ,jpaExecContext) // non-blocking with F.Promise.promise
                .map((x) -> x == null ? "" : x, jpaExecContext)
                .map(Json::toJson, jpaExecContext)
                .map(jsonResponse -> (Result) ok(jsonResponse), jpaExecContext)
                .recover(t -> badRequest(t.getMessage() + "\n"), jpaExecContext);
    }
```

### Application.deleteOneFriend(id : Long)
- DELETE        /backend/friend/:id    
- delete one friend with id from mysql database
- check with ```curl -N -X DELETE http://localhost:{port here, probably 9000}/backend/friend/{id number}```

```java
public F.Promise<Result> deleteOneFriend(long id) {
        return F.Promise.promise(
                () -> dao.deleteOneFriend(id) // Promise<Boolean>
                ,jpaExecContext
        ) // non-blocking with F.Promise.promise
                .map(x -> {
                    Map<String, Boolean> data = new HashMap<>();
                    data.put("result", x);
                    return data;
                }) // Map<String, Boolean>
                .map(Json::toJson) // JsonNode
                .map(jsonResponse -> (Result) ok(jsonResponse))
                .recover(t -> badRequest(t.getMessage() + "\n"));
    }
```

### Application.selectAllFriends()
- GET           /backend/friends        
- select all friends from mysql database
- check with ```curl -N -X GET http://localhost:{port here, probably 9000}/backend/friends``` or with browser

```java
  public F.Promise<Result> selectAllFriends() {
        return F.Promise.promise(() -> dao.selectAllFriends(),jpaExecContext) // non-blocking with F.Promise.promise
                .map(Json::toJson)
                .map(jsonResponse -> (Result) ok(jsonResponse))
                .recover(t -> badRequest(t.getMessage()  + "\n"));
    }
```

### Application.addOneFriend(id : Long)
- PUT           /backend/friend/:id
- add (create) one friend with id in mysql database
- check with ```curl -N -X PUT http://localhost:{port here, probably 9000}/backend/friend/{id number}```

```java
    public F.Promise<Result> addOneFriend(long id) {
        return F.Promise.promise(
                () -> dao.addOneFriend(new Friend(id)) // Promise<Boolean>
                ,jpaExecContext
        ) // non-blocking with F.Promise.promise
                .map(x -> {
                    Map<String, Boolean> data = new HashMap<>();
                    data.put("result", x);
                    return data;
                }) // Map<String, Boolean>
                .map(Json::toJson) // JsonNode
                .map(jsonResponse -> (Result) ok(jsonResponse))
                .recover(t -> badRequest(t.getMessage()  + "\n"));
    }
```



## Before you start

- you need to install database vendor , for example Mysql
- you need to change than in file **conf/application.conf** at lest your credentials (username, password) and if you doesnt want to use Mysql than also driver and url.

```shell
db.micro_play_example.driver=
db.micro_play_example.url=
db.micro_play_example.username=
db.micro_play_example.password=
```

- than create database named **micro_play_example**
- in next step you can run your app. Play! has something called [Evolution](https://playframework.com/documentation/2.3.x/Evolutions) that creates and fill for you table which the application needs.

- If the evolution dont work please insert data to your database manually. You can see some dummy data for inserting in **[conf/evolution/micro_play_example/2.sql](https://github.com/peterszatmary/play-service-backend/blob/master/conf/evolutions/micro_play_example/2.sql)**


## Deployment

```shell
./activator stage
```

or with other projects

```shell
./activator stage -Dhttp.port=9002
```

or in development mode

```shell
./activator run
```

or with other projects

```shell
./activator run -Dhttp.port=9002
```


## Configuration

See **conf/mock.conf.**

```java
selectOne.delay=2000
selectOne.exception=true
selectAll.delay=4000
selectAll.exception=false
addOne.delay=6000
addOne.exception=false
deleteOne.delay=8000
deleteOne.exception=false 
```

As you see you can here change the delays for every single crud operation and also tell if ends with error or not.