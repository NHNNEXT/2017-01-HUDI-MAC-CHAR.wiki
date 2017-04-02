## USER API
|api|method|status|response(JSON)|
|---|---|---|---|
|/api/login|POST|![](https://rest.codes/flat/dark/200.svg)|{Ok, null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{EmailNotFound, "가입되지 않은 이메일입니다."}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{InvalidPassword, "잘못된 비밀번호 입니다."}|
|/api/signup|POST|![](https://rest.codes/flat/dark/200.svg)|{Ok, null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{EmailExist, "이미 존재하는 이메일입니다."}|
|/logout|GET|![](https://rest.codes/flat/dark/200.svg)|"redirect:/"|

## Socket API
* Server socket : /websockethandler
* message to server : /app/hello
* broadcast : /topic/roomId  
|api|method|status|response(JSON)|
|---|---|---|---|
| | | | |

(정리 중)