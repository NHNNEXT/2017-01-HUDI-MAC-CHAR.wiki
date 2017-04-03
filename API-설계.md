## WEB API
|controller|api|method|role|
|---|---|---|---|
|Main|/|GET|index.html 리턴|
||/game|GET|game_room.html 리턴|
||/login|GET|login_page.html 리턴|
||/signup|GET|signup_page.html 리턴|
||/logout|GET|logout & redirect to /|
|Room|/rooms|GET|waiting_room.html 리턴|
||/rooms|POST|redirect:game_room.html?roomId 리턴|
||/rooms/{id}|GET|id로 room을 찾아 리턴|
