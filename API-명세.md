# API 호출 방법
api 호출은 utils/api.ts에서 유틸 함수를 불러와서 사용하면 됩니다.

```js
import api from 'utils/api';
```
```js
const data = await api.get('/user');
```
```js
const data = await api.post('/user', {
  userId: 'tesseract',
  userName: '임준홍',
  nickname: 'wannareact',
  phone: '010-1234-5678',
  email: 'react@gamil.com'
});
```
api 함수 내부에서 axios를 사용하고 있습니다.

※ 대부분의 Response의 data에는 createdAt, updatedAt가 포함되어 있으며, 아래 명세에서는 생략하였습니다.
<br></br>

# 1. 회원 정보
## [GET] /user
모든 회원 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    userId: String,
    userName: String,
    nickname: String,
    phone: String,
    email: String,
    reviews: ObjectId[]
  }
}
```

## [POST] /user
회원 정보 등록
### Request Body
```js
{
  userId: String, // 4 ~ 16자, 숫자 또는 알파벳 소문자
  userName: String, // 2 ~ 8자, 한글
  nickname: String, // 2 ~ 8자, 숫자 또는 알파벳 또는 한글
  phone: String, // 휴대전화 번호 형식
  email: String, // 이메일 형식
}
```
### Response
```js
{
  success: Boolean
}
```

## [GET] /user/:id
회원ID(ObjectId)로 특정 회원 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    userId: String,
    userName: String,
    nickname: String,
    phone: String,
    email: String,
    reviews: [
      {
        _id: ObjectId,
        productId: ObjectId,
        userId: ObjectId,
        rating: Number,
        content: String
      },
      // ...
    ]
  }
}
```

## [PUT] /user/:id
회원ID로 특정 회원 정보 수정
### Request Body
```js
// 프로퍼티 일부를 생략해도 무방함
{
  userName: String,
  nickname: String,
  phone: String,
  email: String,
}
```
### Response
```js
{
  success: Boolean
}
```

## [DELETE] /user/:id
회원ID로 특정 회원 정보 삭제
### Response
```js
{
  success: Boolean
}
```

## [GET] /user/id?email=email
이메일로 아이디 조회
### Response
```js
{
  success: Boolean,
  data: {
    userId: String
  }
}
```

# 2. 상품 정보
## [GET] /product
모든 상품 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productName: String,
    price: Number,
    discount: String,
    stock: Number,
    reviews: ObjectId[]
  }
}
```

## [POST] /product
상품 정보 등록
### Request Body
```js
{
  productName: String,
  price: Number,
  discount: String, // 0 이상의 정수 또는 100 이하 정수% ex) 1000, 3000, 10%, 15%
  stock: Number,
}
```
### Response
```js
{
  success: Boolean
}
```