## User Table
|id|email|password|nickname|
|---|---|---|---|
|bigint(20), PK|varchar(255)|varchar(255)|varchar(255)|
<br />

_Create Table Query_

CREATE TABLE User (

  **id** bigint(20) NOT NULL AUTO_INCREMENT,

  **email** varchar(255) NOT NULL,

  **password** varchar(255) NOT NULL,

  **nickname** varchar(255) NOT NULL,

  PRIMARY KEY (**id**)

);

## Test Records
|id|email|password|nickname|
|---|---|---|---|
|1|bbq9234@naver.com|1234|bbq923|
|2|yongjai@gmail.com|1234|yongjai|
|3|ljyhanll@gmail.com|1234|jbee|
|4|woohyeon@hanmail.com|1234|woohyeon|
|5|wlals822@naver.com|1234|wlals|
<br />

_Insert Query_
<br />

INSERT INTO User 

(email, password, nickname)

VALUES

("bbq9234@naver.com", "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4", "bbq923"),

("yongjai@gmail.com", "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4", "yongjai"),

("ljyhanll@gmail.com", "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4", "jbee"),

("woohyeon@hanmail.com", "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4", "woohyeon"),

("wlals822@naver.com", "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4", "wlals"); 
