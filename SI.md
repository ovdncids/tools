# SI (System Integration: 시스템 구축)

## DBSAFER
* `DBSAFER 계정`은 `DB 서버 Port`에 접속 가능한 권한을 준다.
* ❕ `DBSAFER 계정`과 DB 접속 `user / password`는 전혀 상관 없다.
* 개발 서버를 `원격 데스크톱`으로 접근 하는 기능도 `DBSAFER`에 존재 한다.

## curl
```sh
# SSL 인증서 없이 접속 하기 1
curl --ssl-no-revoke -fsSL https://....sh | sh

# SSL 인증서 없이 접속 하기 2
echo "ssl-revoke-best-effort" >> ~/.curlrc
curl -fsSL https://....sh | sh
```
