
# 현재 

## 요청 가능 키

* sellerId: 1
* Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
* X-Api-Key-State: TEST
* X-Client-Id: 1


> 하단 API를 통한 임시 추가 가능 


## 결제 요청 

```

  POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/request
  Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

  {
    "sellerId": "1",
    "orderId": "orderId",
    "price": 770,
    "type": "CARD",
    "successUrl": "http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/success",
    "failUrl": "http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/fail",
    "paymentMethodDetails": {
        "cardNumber": "1234-1234-1234-1234",
        "cvc": "123",
        "expireDate": "02/27",
        "cardCompany": "030"
    }
  }

```

## 결제 승인

```
  POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/12345/confirm
  Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

  {
    "sellerId": "1",
    "orderId": "orderId",
    "paymentId": "a967c230-2410-4b0c-abce-5d804b432dbc",
    "transactionId": "34f20c99-fe06-4629-b70b-6122f1785925",
    "type": "CARD",
    "paymentApproveDetails": {
      "installmentPeriod": 3,
      "price": 10000,
      "cardIdentityCertifyNumber": "cert1234"
    },
    "paymentMethodDetails" :{
      "cardNumber": "1234-5678-9012-3456",
      "cvc": "123",
      "expireDate": "12/26",
      "cardCompany": "030"
    }
  }


```

## 결제 취소

```

  PUT http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/1/reject
  Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

  {
    "sellerId": "1",
    "paymentId": "ef39e203-9ce2-4c93-b6fd-70deffd10527",
    "transactionId": "987e6543-e89b-12d3-a456-426614174111",
    "type": "CARD"
  }


```



## 결제 환불



```
  PUT http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/1/reject
  Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

  {
    "sellerId": "1",
    "paymentId": "ef39e203-9ce2-4c93-b6fd-70deffd10527",
    "transactionId": "987e6543-e89b-12d3-a456-426614174111",
    "type": "CARD"
  }

```



## 상점 추가 필요 시 

* 상점 등록 (임시) 

* 원래 ADMIN 페이지로 가입해야 함
* 개발 인원 및 시간 부족으로 인한 일시 프로세스 감소
* 변경 예정

```

    GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/seller?sellerId=1&sellerName=12345

```

* 상점 1은 등록이 되어 있는 상태
* sellerId: 원하는 상점 ID
* sellerName: 원하는 상점 이름


## 상점 카드 추가 필요 시 

* 원래 ADMIN 페이지 내부 호출되어야 함 
* 개발 인원 및 시간 부족으로 인한 일시 프로세스 감소
* 변경 예정


```

  POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/seller/card
  Content-Type: application/json

  {
    "sellerId": 1,
    "paymentMethod": ["CREDIT_CARD", "NAVER"],
    "cardCompany": ["NH", "KB"]
  }

```

* sellerId: 등록된 상점 ID
* paymentMethod: 현재 하기 결제 수단 등록 가능 
* cardCompany: 현재 하기 카드 등록 가능 


> paymentMethod

* CREDIT_CARD("신용/체크 카드")
* NAVER("네이버")
* KAKAO("카카오")
* TOSS("토스")
* PAYCO("페이코")

> cardCompany

* NH("농협카드")
* SH("신한카드")
* KB("국민카드")
* LOTTE("롯데카드")
* HD("현대카드")

## 카드 리스트 확인


* 미 개발 상태 
* 임시 더미 데이터 반환 


```

  GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/cards
  Authorization: Bearer test_25098e1ab1374b45a3bd19c92718f976
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

```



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
