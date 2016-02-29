# Service backend

...

## Usage

is used as microservice in ... TODO ... project.

You can use this project also standalone or with other two

- play-service-one 
- play-main-microservice-arch


GET           /backend/friend/:id        @controllers.Application.selectOneFriend(id : Long)
DELETE        /backend/friend/:id        @controllers.Application.deleteOneFriend(id : Long)
GET           /backend/friends           @controllers.Application.selectAllFriends()
PUT           /backend/friend/:id        @controllers.Application.addOneFriend(id : Long)


you can try with curl.

images here .... TODO ....


## Deployment

./activator stage

or with other projects

./activator stage -Dhttp.port=9002

or in development mode

./activator run

or with other projects

./activator run -Dhttp.port=9002


TODO ... mysql ... data ...



