# ROOM



### 방생성

- POST  /rooms

  - request

 ```json
  {
    "sender" : "suri",
    "receiver" : ["corgi", "gump"]
    "name" : "수코톡" (optional)
  }
 ```



- response
  - 201 (Created)
    - rooms/{id}

### 방목록

- GET members/{member_id}/rooms

### 방 입장

- POST /rooms/etner/{room_id}

 ```json
  {
  	"memberId" : 1				
  }
 ```

- response
 ```json
{
   [  
     "message" :  {
        "sender" : 1,
        "content" : "hi",
        "send_time" : 2021/05/20
      }, 
      "message" :  {
        "sender" : 1,
        "content" : "hi",
        "send_time" : 2021/05/25
      }
   ]
}
 ```





