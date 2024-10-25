# 가맹점 등록
```
  GET http://localhost:2222/seller?sellerId=1&sellerName=12345
```
# 가맹점 조회
```
  GET http://localhost:2222/seller/{seller}?sellerId=1
```

# 가맹점 조회

```
  GET http://localhost:2222/seller/{seller}?sellerId=1234
```

# 가맹점 카드 등록
```
  POST http://localhost:2222/seller/card
  Content-Type: application/json

  {
    "sellerId": 1,
    "paymentMethod": ["CREDIT_CARD", "NAVER"],
    "cardCompany": ["NH", "KB"]
  }
```

# 키 검증

```
  GET http://localhost:2222/apikey?sellerId=1&apiKey=test_0c7cac3fcc40427582d2f5ca2c83d1c7&apiKeyState=TEST
```

# 키 발급
```
  POST http://localhost:2222/apikey
  Content-Type: application/json

  {
    "sellerId": 1,
    "apiKeyState": "TEST"
  }

```