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
  password: 'abcd1234!',
  userName: '임준홍',
  nickname: 'wannareact',
  phone: '010-1234-5678',
  email: 'react@gamil.com'
});
```
```js
const data = await api.put('/user/6236dea599406ec647d1819d', {
  userName: '홍준임',
  nickname: 'wannavue'
});
```
```js
const data = await api.delete('/user/6236dea599406ec647d1819d');

// delete 요청에 body를 실어보내야 하는 경우에는 아래와 같은 문법으로 작성하여야 합니다.
const data = await api.delete(
  '/cart/6236dea599406ec647d1819d',
  { data: { id: '6236dea599406ec647d1819f' } }
);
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
    password: String,
    userName: String,
    nickname: String,
    phone: String,
    email: String,
    image: String,
    money: Number,
    cart: [
      {
        _id: ObjectId,
        product: Objectid,
        count: Number
      }
    ],
    orders: ObjectId[],
    reviews: ObjectId[],
    inquiries: ObjectId[],
    wishList: ObjectId[]
  }
}
```

## [POST] /user
회원 정보 등록
### Request Body
```js
{
  userId: String, // 4 ~ 16자, 숫자 또는 알파벳 소문자
  password: String,
  userName: String, // 2 ~ 8자, 한글
  nickname: String, // 2 ~ 8자, 숫자 또는 알파벳 또는 한글
  phone: String, // 휴대전화 번호 형식
  email: String, // 이메일 형식
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    userId: String,
    password: String,
    userName: String,
    nickname: String,
    phone: String,
    email: String,
    image: String,
    money: Number,
    cart: [
      {
        _id: ObjectId,
        product: Objectid,
        count: Number
      }
    ],
    orders: ObjectId[],
    reviews: ObjectId[],
    inquiries: ObjectId[],
    wishList: ObjectId[]
  }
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

## [GET] /user/id?email=이메일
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

## [GET] /user/unique?id=아이디
아이디 중복 여부 조회
### Response
```js
{
  success: Boolean,
  data: {
    isUnique: Boolean
  }
}
```

<br></br>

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
    categories: String[],
    description: String,
    reviews: ObjectId[],
    inquiries: ObjectId[]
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
  success: Boolean,
  data: {
    _id: ObjectId,
    productName: String,
    price: Number,
    discount: String,
    stock: Number,
    categories: String[],
    description: String,
    reviews: ObjectId[],
    inquiries: ObjectId[]
  }
}
```

## [GET] /product/:id
상품ID로 특정 상품 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    productName: String,
    price: Number,
    discount: String,
    stock: Number,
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

## [PUT] /product/:id
상품ID로 특정 상품 정보 수정
### Request Body
```js
{
  productName: String,
  price: Number,
  discount: String,
  stock: Number,
}
```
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
    categories: String[],
    description: String,
    reviews: ObjectId[],
    inquiries: ObjectId[]
  }
}
```

## [DELETE] /product/:id
상품ID로 특정 상품 정보 삭제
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
    categories: String[],
    description: String,
    reviews: ObjectId[],
    inquiries: ObjectId[]
  }
}
```

<br></br>

# 3. 리뷰 정보
## [GET] /review
모든 리뷰 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    userId: ObjectId,
    rating: Number,
    content: String,
    comments: ObjectId[]
  }
}
```

## [POST] /review
리뷰 등록
### Request Body
```js
{
  productId: ObjectId,
  userId: ObjectId,
  rating: Number, // 1 ~ 5 정수
  content: String, // 10 ~ 1000자
}
```
### Response
```js
{
  success: Boolean
}
```

## [GET] /review/:id
리뷰ID로 특정 리뷰 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    productId: ObjectId,
    userId: ObjectId,
    rating: Number,
    content: String,
    comments: [
      {
        _id: ObjectId,
        reviewId: ObjectId,
        userId: ObjectId,
        content: String
      },
      // ...
    ]
  }
}
```

## [PUT] /review/:id
리뷰ID로 특정 리뷰 정보 수정
### Request Body
```js
{
  productId: ObjectId,
  userId: ObjectId,
  rating: Number,
  content: String,
}
```
### Response
```js
{
  success: Boolean
}
```

## [DELETE] /review/:id
리뷰ID로 특정 리뷰 정보 삭제
### Response
```js
{
  success: Boolean
}
```

<br></br>

# 4. 댓글 정보
## [GET] /comment
모든 댓글 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    reviewId: ObjectId,
    userId: ObjectId,
    content: String
  }
}
```

## [POST] /comment
댓글 등록
### Request Body
```js
{
  reviewId: ObjectId,
  userId: ObjectId,
  content: String // 10 ~ 150자
}
```
### Response
```js
{
  success: Boolean
}
```

## [GET] /comment/:id
댓글ID로 특정 댓글 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    reviewId: ObjectId,
    userId: ObjectId,
    content: String
  }
}
```

## [PUT] /comment/:id
댓글ID로 특정 댓글 정보 수정
### Request Body
```js
{
  reviewId: ObjectId,
  userId: ObjectId,
  content: String
}
```
### Response
```js
{
  success: Boolean
}
```

## [DELETE] /comment/:id
댓글ID로 특정 댓글 정보 삭제
### Response
```js
{
  success: Boolean
}
```

<br></br>

# 5. 문의 정보
## [GET] /inquiry
모든 문의 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    userId: ObjectId,
    content: String,
    answer: String
  }
}
```

## [POST] /inquiry
문의 등록
### Request Body
```js
{
  productId: ObjectId,
  userId: ObjectId,
  content: String // 10 ~ 500자
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    userId: ObjectId,
    content: String,
    answer: String
  }
}
```

## [GET] /inquiry/:id
문의ID로 특정 문의 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    content: String,
    answer: String,
    user: {
      _id: ObjectId,
      userId: String,
      password: String,
      userName: String,
      nickname: String,
      phone: String,
      email: String,
      image: String,
      money: Number,
      cart: [
        {
          _id: ObjectId,
          product: Objectid,
          count: Number
        }
      ],
      orders: ObjectId[],
      reviews: ObjectId[],
      inquiries: ObjectId[],
      wishList: ObjectId[]
    }
  }
}
```

## [PUT] /inquiry/:id
문의ID로 특정 문의 정보 수정
### Request Body
```js
{
  content: String
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    userId: ObjectId,
    content: String,
    answer: String
  }
}
```

## [DELETE] /inquiry/:id
문의ID로 특정 문의 정보 삭제
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    userId: ObjectId,
    content: String,
    answer: String
  }
}
```

## [PUT] /inquiry/answer/:id
문의ID로 특정 문의에 답변 추가/수정
### Request Body
```js
{
  answer: String
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productId: ObjectId,
    userId: ObjectId,
    content: String,
    answer: String
  }
}
```

<br></br>

# 6. 장바구니 목록
## [GET] /cart/:id
회원ID로 특정 회원의 장바구니 목록 조회
### Response
```js
{
  success: Boolean,
  data: {
    cart: [
      {
        _id: ObjectId,
        product: Objectid,
        count: Number
      }
    ]
  }
}
```

## [POST] /cart/:id
회원ID로 특정 회원의 장바구니 목록 추가
### Request Body
```js
{
  product: ObjectId,
  count: Number // 1 이상 99 이하의 자연수
}
```
### Response
```js
{
  success: Boolean,
  data: {
    cart: [
      {
        _id: ObjectId,
        product: Objectid,
        count: Number
      }
    ]
  }
}
```

## [PUT] /cart/:id
회원ID와 장바구니 목록ID(itemId)로 특정 회원의 장바구니 목록 수정
### Request Body
```js
{
  product: ObjectId,
  count: Number,
  itemId: ObjectId
}
```
### Response
```js
{
  success: Boolean,
  data: {
    cart: [
      {
        _id: ObjectId,
        product: Objectid,
        count: Number
      }
    ]
  }
}
```

## [DELETE] /cart/:id
회원ID와 장바구니 목록ID로 특정 회원의 장바구니 목록 삭제
### Request Body
DELETE 요청에 payload body를 보낼 때 상단의 API 호출 방법을 확인하시기 바랍니다.
```js
{
  itemId: ObjectId
}
```
### Response
```js
{
  success: Boolean,
  data: {
    cart: [
      {
        _id: ObjectId,
        product: Objectid,
        count: Number
      }
    ]
  }
}
```

<br></br>

# 7. 주문 정보
## [GET] /order
모든 주문 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    orderNumber: Number,
    status: String,
    productId: ObjectId,
    userId: ObjectId,
    count: Number,
    cost: Number,
    courier: String,
    invoice: Number,
    addressee: String
  }
}
```

## [POST] /order
주문 등록
### Request Body
```js
{
  productId: ObjectId,
  userId: ObjectId,
  count: Number, // 1 이상 99 이하 자연수
  cost: Number, // 0 이상 100,000,000 이하 자연수
  courier: String, // CJ대한통운 | 롯데글로벌로지스 | 한진택배 | 우체국택배 | 로젠택배
  addressee: String // 2 ~ 8자, 한글
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    orderNumber: Number,
    status: String,
    productId: ObjectId,
    userId: ObjectId,
    count: Number,
    cost: Number,
    courier: String,
    invoice: Number,
    addressee: String
  }
}
```

## [GET] /order/:id
주문ID로 특정 주문 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    orderNumber: Number,
    status: String,
    count: Number,
    cost: Number,
    courier: String,
    invoice: Number,
    addressee: String,
    product: {
      _id: ObjectId,
      productName: String,
      price: Number,
      discount: String,
      stock: Number,
      categories: String[],
      description: String,
      reviews: ObjectId[],
      inquiries: ObjectId[]
    },
    user: {
      _id: ObjectId,
      userId: String,
      password: String,
      userName: String,
      nickname: String,
      phone: String,
      email: String,
      image: String,
      money: Number,
      cart: [
        {
          _id: ObjectId,
          product: Objectid,
          count: Number
        }
      ],
      orders: ObjectId[],
      reviews: ObjectId[],
      inquiries: ObjectId[],
      wishList: ObjectId[]
    }
  }
}
```

## [PUT] /order/:id
주문ID로 특정 주문 정보 수정
### Request Body
```js
{
  status: String, // 결제완료 | 발송대기 | 배송중 | 배송완료 |
                  // 구매확정 | 취소요청 | 반품요청 | 교환요청
  courier: String,
  invoice: Nubmer
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    orderNumber: Number,
    status: String,
    productId: ObjectId,
    userId: ObjectId,
    count: Number,
    cost: Number,
    courier: String,
    invoice: Number,
    addressee: String
  }
}
```

## [DELETE] /order/:id
주문ID로 특정 주문 정보 삭제
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    orderNumber: Number,
    status: String,
    productId: ObjectId,
    userId: ObjectId,
    count: Number,
    cost: Number,
    courier: String,
    invoice: Number,
    addressee: String
  }
}
```