## USER API
|api|method|status|response(JSON)|
|---|---|---|---|
|/api/login|POST|![](https://rest.codes/flat/dark/200.svg)|{statusCode: Ok, errorMessage: null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{statusCode: EmailNotFound, errorMessage: "가입되지 않은 이메일입니다."}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{statusCode: InvalidPassword, errorMessage: "잘못된 비밀번호 입니다."}|
|/api/signup|POST|![](https://rest.codes/flat/dark/200.svg)|{statusCode: Ok, errorMessage: null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{statusCode: EmailExist, errorMessage: "이미 존재하는 이메일입니다."}|
|/logout|GET|![](https://rest.codes/flat/dark/200.svg)|"redirect:/"|

## Socket API
* Server socket : /websockethandler
* message to server : /app/hello
* broadcast : /topic/roomId  

(정리 중)