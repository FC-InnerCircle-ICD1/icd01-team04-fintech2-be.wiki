### 결제 요청
POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/quote
Content-Type: application/json
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7
X-Api-Key-State: TEST
X-Client-Id: 12345

{
  "sellerId": "12345",
  "amount": 10000,
  "expiredAt": "2024-12-31T23:59:59"
}

### 결제 승인
POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/approve
Content-Type: application/json
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7
X-Api-Key-State: TEST
X-Client-Id: 12345

{
  "paymentId": "cd79a03d-ade8-4384-bae8-b09fee1dd830"
}

### 결제 확정
POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/confirm
Content-Type: application/json
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7
X-Api-Key-State: TEST
X-Client-Id: 12345

{
  "paymentId": "cd79a03d-ade8-4384-bae8-b09fee1dd830"
}

### 결제 취소
POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/cancel
Content-Type: application/json
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7
X-Api-Key-State: TEST
X-Client-Id: 12345

{
  "paymentId": "cd79a03d-ade8-4384-bae8-b09fee1dd830"
}

### 결제 거절
POST http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/reject
Content-Type: application/json
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7
X-Api-Key-State: TEST
X-Client-Id: 12345

{
  "paymentId": "cd79a03d-ade8-4384-bae8-b09fee1dd830"
}

### 결제 목록 조회
GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/seller/12345/list
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7

### 결제 상세 정보 조회
GET http://ec2-43-202-59-167.ap-northeast-2.compute.amazonaws.com:1111/payment/seller/12345/detail/67890
Authorization: Bearer test_d506aa6b8ec7471c89a155949eb163f7
