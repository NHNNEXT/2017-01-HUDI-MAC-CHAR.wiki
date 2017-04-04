## WEB API
|controller|api|method|role|
|---|---|---|---|
|Main|/|GET|index.html 리턴|
||/game|GET|game_room.html 리턴|
||/login|GET|login_page.html 리턴|
||/signup|GET|signup_page.html 리턴|
||/logout|GET|logout & redirect to /|
|Room|/rooms|GET|대기실 화면|
||/rooms|POST|room을 생성하고 입장|
||/rooms/{id}|GET|id로 room을 찾아 입장|
||/rooms/{id}|DELETE|입장해있던 room에서 나가기|
