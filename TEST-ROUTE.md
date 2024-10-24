



----


# Default Senario 

* ADMIN 페이지를 통한 회원가입
* 회원 가입 이후 TEST / LIVE KEY 발급
* KEY를 통한 결제 요청


## 상점 가입

* 현재 회원과 상점은 1:1 관계에 있음
* 이에 따라 회원 가입 프로세스가 필요하나, 현재 상점 가입과 회원 가입이 매핑되어 있지 않은 상태
* 상점 가입으로 회원 가입 진행 필요


# 결제 등록

```

Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
X-Api-Key-State: TEST
X-Client-Id: 1

```


* 해당 KEY를 헤더에 넣어 결제 요청
* Authorization : 상점에서 발급받은 키 
* X-Api-Key-State: 상점에서 발급받은 키의 종류
* X-Client-Id: 해당 클라이언트 상점 키
