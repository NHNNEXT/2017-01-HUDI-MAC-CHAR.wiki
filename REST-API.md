# REST API(Ver 1.1.4)
First, running and open http://localhost:8080/swagger-ui.html on browswer

## USER API
|api|method|status|response(JSON)|
|---|---|---|---|
|/api/login|POST|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: null, user: user}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: EmailNotFound, msg: "가입되지 않은 이메일입니다.", user: null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: InvalidPassword, msg: "잘못된 비밀번호입니다.", user: null}|
|/api/signup|POST|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: EmailExist, msg: "이미 가입된 이메일입니다."}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: NicknameExist, msg: "이미 사용중인 닉네임입니다."}|
|/logout|GET|![](https://rest.codes/flat/dark/200.svg)|"redirect:/"|

## LOBBY API
|api|method|status|response(JSON)|
|---|---|---|---|
|/api/lobby|GET|![](https://rest.codes/flat/dark/200.svg)|{status: "OK", msg: "Success to get room list", rooms: [ {users, id, title, userCount, secretMode, empty, full} ]}|
|/api/lobby|GET|![](https://rest.codes/flat/dark/200.svg)|{status: "Invalid Access", msg: "Invalid Access", rooms: null}|

## ROOM API
|api|method|status|response(JSON)|
|---|---|---|---|
|/api/room/{id}|GET|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: "Success to enter the room", roomId: {id}}|
|/api/room/{id}|GET|![](https://rest.codes/flat/dark/200.svg)|{status: ENTER_FAILED, msg: "Invalid Access", roomId: {id}}|
|/api/room/{id}|GET|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: "The room is full", roomId: {id}}|
|/api/room|POST|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: "Success to create the room", roomId: {id}}|
|/api/room|DELETE|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: "Success to out the room", roomId: {id}}|


## Socket API
|api|role|response(JSON)|
|---|---|---|
|/websockethandler|Server socket||
|/to/chat/{roomId}|send chat msg||
|/from/chat/{roomId}|broadcast chat msg|{userName: "메시지 보낸 유저의 닉네임", content: "메시지 내용"}|
|/to/ready/{roomId}|send ready||
|/from/ready/{roomId}|broadcast ready|{userName: "Ready 버튼을 클릭한 유저의 닉네임", startTimer: "true/false"}|
|/to/access/{roomId}|send user enter/exit||
|/from/access/{roomId}|broadcast user enter/exit|{userName: "Room에 들어오거나 나간 유저의 닉네임", access: "enter/exit", users: [{id, email, password, nickname, status, enteredRoomId},...]|
|/to/gameStart/{roomId}/{userName}|send userName||
|/from/gameStart/{roomId}/{userName}|broadcast each player's role|"player의 역할"|
|/to/vote/{roomId}|send voteMessage||
|/from/vote/{roomId}|broadcast vote result|{msg: "투표의 결과로 사망한 플레이어 이름 or 승/패 메시지", isFinished: "게임이 종료되었는지 여부, true/false", completedVote: "투표가 끝났는지 여부, true/false"}|
|/to/invest/{roomId}/{userName}|send the voted user's nickname||
|/from/invest/{roomId}/{userName}|broadcast investigation result|"선택한 player의 역할"|

(정리 중)

#### Update history 
* 04.04) @Jbee (1.0.1) 
  * statusCode --> status, errorMsg --> msg 
* 04.09) @Jbee (1.0.2) 
  * /app/hello --> /app/roomId 
  * /topic/roomId --> /topic/{roomId} 
* 04.09) @Jbee (1.1.0) 
  * Add Lobby, Room API 
* 04.09) @bbq923 (1.1.1) 
  * login.ok API modified 
* 04.09) @Jbee (1.1.2) 
  * /room/{roomId} --> /to/chat/{roomId} 
  * /topic/{roomId} --> /from/chat/{roomId}
* 04.14) @bbq923 (1.1.3)
  * Add ready, access Socket API
* 05.07) @Jbee (1.1.4)
  * Add Swagger link
* 05.29) @bbq923 (1.1.5)
  * Add gameStart, vote, invest Socket API