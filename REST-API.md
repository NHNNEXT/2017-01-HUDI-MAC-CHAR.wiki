## USER API
|api|method|status|response(JSON)|description|
|---|---|---|---|---|
|/api/login|POST|![](https://rest.codes/flat/dark/200.svg)|{Ok, null}|user login|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{EmailNotFound, "가입되지 않은 이메일입니다."}|user login failed case 1|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{InvalidPassword, "잘못된 비밀번호 입니다."}|user login failed case 2|
|/api/signup|POST|![](https://rest.codes/flat/dark/200.svg)|{Ok, null}|signup success|
| |POST|![](https://rest.codes/flat/dark/200.svg)|{EmailExist, "이미 존재하는 이메일입니다."}|signup failed|
|/logout|GET|![](https://rest.codes/flat/dark/200.svg)|"redirect:/"|아직 rest api 없음|