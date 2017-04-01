## USER API
|api|method|status|response|description|
|---|---|---|---|---|
|/api/login|POST|![](https://rest.codes/flat/dark/<code>.svg)|{Ok, null}|user login|
| |POST|200|{EmailNotFound, "가입되지 않은 이메일입니다."}|user login failed case 1|
| |POST|200|{InvalidPassword, "잘못된 비밀번호 입니다."}|user login failed case 2|
|/api/signup|POST|200|{Ok, null}|signup success|
| |POST|200|{EmailExist, "이미 존재하는 이메일입니다."}|signup failed|
|/logout|GET|200|"redirect:/"|아직 rest api 없음|