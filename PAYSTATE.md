# 결제 요청
```
  POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/request
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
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

# 결제 승인

```
  POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/12345/confirm
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

  {
    "sellerId": "1",
    "orderId": "orderId",
    "paymentId": "835ae266-be82-4f3b-b89f-9fb3aafdeae7",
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


# 결제 취소

```
  PUT http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/12345/cancel
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

  {
    "sellerId": "1",
    "paymentId": "835ae266-be82-4f3b-b89f-9fb3aafdeae7",
    "transactionId": "987e6543-e89b-12d3-a456-426614174111",
    "type": "CARD"
  }

```


# 결제 환불

```
  PUT http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/12345/reject
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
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

# 카드 리스트 확인 (개발 예정)

```
    GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/cards
    Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
    X-Api-Key-State: TEST
    X-Client-Id: 1
    Content-Type: application/json
```


# 상점 결제 리스트 확인

```

  GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/seller/1
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

```

# 결제 정보 확인

```
  GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/seller/1/detail/835ae266-be82-4f3b-b89f-9fb3aafdeae7
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d
  X-Api-Key-State: TEST
  X-Client-Id: 1
  Content-Type: application/json

```


# 거래 정보 확인 - 결제 API 개발 필요 


```

  GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:5555/payment/transaction/67890`
  Authorization: Bearer test_872f7cba2bbb4baa8df5bd4a300dc38d`
  X-Api-Key-State: TEST`
  X-Client-Id: 1`
  Content-Type: application/json

```