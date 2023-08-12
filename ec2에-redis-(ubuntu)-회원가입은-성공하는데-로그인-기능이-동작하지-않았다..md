## 1. 문제점

보안그룹 : 6379 포트 열어 주기고 0.0.0.0 으로 회원가입은 성공하는데 로그인 기능이 동작하지 않았다.

## 2. 문제원인 조사하기

redis가 원격서버가 아닌 로컬서버를 bind하고 있었기 때문에 redis가 존재하지 않았던 상황

## 3. 해결책

`sudo vim etc/redis/redis.conf`

- **바인딩 127.0.0.1 ::1로 시작하는 라인을 찾고 127.0.0.1을 0.0.0.0으로 바꿉니다.**
    - /n bind 하면 vim편집기가 해당단어가 있는 라인을 찾아준다.
- redis.conf를 적용하기 위해서 redis 재실행

`sudo systemctl restart redis-server`
