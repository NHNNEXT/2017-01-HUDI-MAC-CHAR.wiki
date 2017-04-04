## USER API (Ver 1.0.1)
|api|method|status|response(JSON)|
|---|---|---|---|
|/api/login|POST|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: EmailNotFound, msg: "가입되지 않은 이메일입니다."}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: InvalidPassword, msg: "잘못된 비밀번호입니다."}|
|/api/signup|POST|![](https://rest.codes/flat/dark/200.svg)|{status: Ok, msg: null}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: EmailExist, msg: "이미 가입된 이메일입니다."}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: NicknameExist, msg: "이미 사용중인 닉네임입니다."}|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{status: Error, msg: "알 수 없는 오류가 발생했습니다."}|
|/logout|GET|![](https://rest.codes/flat/dark/200.svg)|"redirect:/"|

## Socket API
* Server socket : /websockethandler
* message to server : /app/hello
* broadcast : /topic/roomId  

(정리 중)

#### Update history
* 04.04) Jbee (1.0.1)
  * statusCode --> status, errorMsg --> msg  
