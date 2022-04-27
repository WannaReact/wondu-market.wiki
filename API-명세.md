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

※ 페이지네이션은 page(현재 페이지)와 limit(한 페이지당 불러올 데이터 개수)를 쿼리로 넣어서 구현하시면 됩니다. page와 limit는 둘 다 생략이 가능하며, page의 기본값은 1이고 limit의 기본값은 10입니다.

※ 페이지네이션 쿼리가 있는 명세의 경우에는 목록을 createdAt을 기준으로 내림차순으로 정렬하여 가져옵니다.

<br></br>

# 1. 회원 정보
## [GET] /user
모든 회원 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      userId: String,
      password: String,
      userName: String,
      nickname: String,
      phone: String,
      email: String,
      address: {
        postalCode: Number,
        address1: String,
        address2: String
      },
      image: String,
      money: Number
    }
  ]
}
```

## [POST] /user
회원 정보 등록
### Request Body
```js
{
  userId: String, // [필수] [유일] 4 ~ 16자, 숫자 또는 알파벳 소문자
  password: String, // [필수]
  userName: String, // [필수] 2 ~ 8자, 한글
  nickname: String, // [필수] [유일] 2 ~ 8자, 숫자 또는 알파벳 또는 한글
  phone: String, // [필수] 휴대전화 번호 형식
  email: String, // [필수] [유일] 이메일 형식
}
```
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
    address: {
      postalCode: Number,
      address1: String,
      address2: String
    },
    image: String,
    money: Number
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
    address: {
      postalCode: Number,
      address1: String,
      address2: String
    },
    image: String,
    money: Number,
    createdAt: String
  }
}
```

## [PUT] /user/:id
회원ID로 특정 회원 정보 수정
### Request Body
```js
{
  password: String,
  userName: String, // 2 ~ 8자, 한글
  nickname: String, // [유일] 2 ~ 8자, 숫자 또는 알파벳 또는 한글
  phone: String, // 휴대전화 번호 형식
  email: String, // [유일] 이메일 형식
  address: {
    postalCode: Number,
    address1: String,
    address2: String
  },
  image: String // .jpg | .jpeg | .png | .gif로 끝나는 문자열
}
```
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
    address: {
      postalCode: Number,
      address1: String,
      address2: String
    },
    image: String,
    money: Number,
    createdAt: String
  }
}
```

## [DELETE] /user/:id
회원ID로 특정 회원 정보 삭제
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
    address: {
      postalCode: Number,
      address1: String,
      address2: String
    },
    image: String,
    money: Number,
    createdAt: String
  }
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

## [GET] /user/cart/:id?page=페이지&limit=최대목록개수
회원ID로 특정 회원의 장바구니 목록 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      product: {
        _id: ObjectId,
        productName: String,
        option: String,
        images: String[],
        price: Number,
        deliveryCharge: Number,
        discountRate: Number,
        categories: String[]
      },
      count: Number
    }
  ]
}
```

## [GET] /user/review/:id?page=페이지&limit=최대목록개수
회원ID로 특정 회원이 작성한 리뷰 목록 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      product: {
        _id: ObjectId,
        productName: String,
        option: String,
        images: String[]
      },
      rating: Number,
      content: String,
      images: String[],
      createdAt: String
    }
  ]
}
```

## [GET] /user/inquiry/:id?page=페이지&limit=최대목록개수
회원ID로 특정 회원이 작성한 문의 목록 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      product: {
        _id: ObjectId,
        productName: String,
        option: String,
        images: String[]
      },
      user: ObjectId,
      content: String,
      answer: String,
      createdAt: String
    }
  ]
}
```

## [GET] /user/order/:id?page=페이지&limit=최대목록개수
회원ID로 특정 회원의 주문 목록 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      orderGroup: {
        _id: ObjectId,
        orderNumber: Number
      },
      user: ObjectId,
      status: String,
      product: {
        _id: ObjectId,
        productName: String,
        option: String,
        images: String[]
      },
      count: Number,
      cost: Number,
      courier: String,
      invoice: Number,
      createdAt: String
    }
  ]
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
  data: [
    {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[],
      price: Number,
      deliveryCharge: Number,
      discountRate: Number,
      stock: Number,
      categories: String[],
      description: String,
      createdAt: String
    }
  ]
}
```

## [POST] /product
상품 정보 등록
### Request Body
```js
{
  productName: String, // [필수] [유일] 50자 이하
  option: String, // [필수] 20자 이하
  images: String[],
  price: Number, // [필수] 0 ~ 100,000,000 정수
  deliveryCharge: Number, // [필수] 0 ~ 99,999 정수
  discountRate: Number, // [필수] 0 ~ 100 정수
  stock: Number, // [필수] 0 ~ 100,000,000 정수
  categories: String[], // [필수] CATEGORY_ENUM 문자열, 1개 이상
  description: String // [필수] 10 ~ 2000자
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productName: String,
    option: String,
    images: String[],
    price: Number,
    deliveryCharge: Number,
    discountRate: Number,
    stock: Number,
    categories: String[],
    description: String,
    createdAt: String
  }
}
```

## [GET] /product/:id?page=페이지&limit=최대목록개수
상품ID로 특정 상품 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productName: String,
    option: String,
    images: String[],
    price: Number,
    deliveryCharge: Number,
    discountRate: Number,
    stock: Number,
    categories: String[],
    description: String,
    createdAt: String
  }
}
```

## [PUT] /product/:id
상품ID로 특정 상품 정보 수정
### Request Body
```js
{
  productName: String, // [필수] [유일] 50자 이하
  option: String, // [필수] 20자 이하
  images: String[],
  price: Number, // [필수] 0 ~ 100,000,000 정수
  deliveryCharge: Number, // [필수] 0 ~ 99,999 정수
  discountRate: Number, // [필수] 0 ~ 100 정수
  stock: Number, // [필수] 0 ~ 100,000,000 정수
  categories: String[], // [필수] CATEGORY_ENUM 문자열, 1개 이상
  description: String // [필수] 10 ~ 2000자
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    productName: String,
    option: String,
    images: String[],
    price: Number,
    deliveryCharge: Number,
    discountRate: Number,
    stock: Number,
    categories: String[],
    description: String,
    createdAt: String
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
    option: String,
    images: String[],
    price: Number,
    deliveryCharge: Number,
    discountRate: Number,
    stock: Number,
    categories: String[],
    description: String,
    createdAt: String
  }
}
```

## [GET] /product/review/:id?page=페이지&limit=최대목록개수
상품ID로 특정 상품의 리뷰 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      user: {
        _id: ObjectId,
        nickname: String,
        iamge: String
      },
      rating: Number,
      content: String,
      images: String[],
      createdAt: String
    }
  ]
}
```

## [GET] /product/inquiry/:id?page=페이지&limit=최대목록개수
상품ID로 특정 상품의 문의 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      user: {
        _id: ObjectId,
        nickname: String,
        iamge: String
      },
      content: String,
      answer: String
    }
  ]
}
```

<br></br>

# 3. 리뷰 정보
## [GET] /review?page=페이지&limit=최대목록개수
모든 리뷰 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      product: {
        _id: ObjectId,
        productName: String,
        option: String,
        images: String[]
      },
      user: {
        _id: ObjectId,
        nickname: String
      },
      rating: Number,
      content: String,
      createdAt: String
    }
  ]
}
```

## [POST] /review
리뷰 등록
### Request Body
```js
{
  product: ObjectId, // [필수]
  user: ObjectId, // [필수]
  rating: Number, // [필수] 1 ~ 5 정수
  content: String, // [필수] 10 ~ 1000자
  images: String[] // .jpg | .jpeg | .png | .gif로 끝나는 문자열
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    product: {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[]
    },
    user: {
      _id: ObjectId,
      nickname: String
    },
    rating: Number,
    content: String,
    createdAt: String
  }
}
```

## [GET] /review/:id
리뷰ID로 특정 리뷰 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    product: {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[]
    },
    user: {
      _id: ObjectId,
      nickname: String
    },
    rating: Number,
    content: String,
    createdAt: String
  }
}
```

## [PUT] /review/:id
리뷰ID로 특정 리뷰 정보 수정
### Request Body
```js
{
  rating: Number, // 1 ~ 5 정수
  content: String, // 10 ~ 1000자
  images: String[] // .jpg | .jpeg | .png | .gif로 끝나는 문자열
}
```
### Response
```js
{
  success: Boolean,
  data: {
    rating: Number,
    content: String,
    images: String[]
  }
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

## [GET] /review/comment/:id?page=페이지&limit=최대목록개수
리뷰ID로 특정 리뷰에 작성된 댓글 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      
    }
  ]
}
```

<br></br>

# 4. 댓글 정보
## [GET] /comment?page=페이지&limit=최대목록개수
모든 댓글 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      review: ObjectId,
      user: {
        _id: ObjectId,
        nickname: String,
        image: String
      },
      content: String
    }
  ]
}
```

## [POST] /comment
댓글 등록
### Request Body
```js
{
  review: Object, // [필수]
  user: Object, // [필수]
  content: String // [필수] 10 ~ 150자
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    review: ObjectId,
    user: {
      _id: ObjectId,
      nickname: String,
      image: String
    },
    content: String
  }
}
```

## [GET] /comment/:id
댓글ID로 특정 댓글 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    review: ObjectId,
    user: {
      _id: ObjectId,
      nickname: String,
      image: String
    },
    content: String
  }
}
```

## [PUT] /comment/:id
댓글ID로 특정 댓글 정보 수정
### Request Body
```js
{
  review: ObjectId,
  user: ObjectId,
  content: String // 10 ~ 150자
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    review: ObjectId,
    user: {
      _id: ObjectId,
      nickname: String,
      image: String
    },
    content: String
  }
}
```

## [DELETE] /comment/:id
댓글ID로 특정 댓글 정보 삭제
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    review: ObjectId,
    user: {
      _id: ObjectId,
      nickname: String,
      image: String
    },
    content: String
  }
}
```

<br></br>

# 5. 문의 정보
## [GET] /inquiry?page=페이지&limit=최대목록개수
모든 문의 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      product: {
        _id: ObjectId,
        productName: String,
        option: String,
        images: String[]
      },
      user: {
        _id: ObjectId,
        nickname: String
      },
      content: String,
      answer: String
    }
  ]
}
```

## [POST] /inquiry
문의 등록
### Request Body
```js
{
  product: ObjectId, // [필수]
  user: ObjectId, // [필수]
  content: String // [필수] 10 ~ 500자
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    product: {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[]
    },
    user: {
      _id: ObjectId,
      nickname: String
    },
    content: String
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

## [DELETE] /inquiry/answer/:id
문의ID로 특정 문의에 답변 삭제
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

# 7. 주문 정보
## [GET] /order?page=페이지&limit=최대목록개수
모든 주문 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      orderGroup: {
        _id: ObjectId,
        orderNumber: Number,
        orderer: String,
        addressee: String
      },
      status: String,
      courier: String,
      invoice: Number,
      createdAt: String
    }
  ]
}
```

## [POST] /order
주문 등록
### Request Body
```js
{
  user: ObjectId, // [필수]
  orderer: String, // [필수] 2 ~ 8자, 한글
  addressee: String, // [필수] 2 ~ 8자, 한글
  address: { // [필수]
    postalCode: Number,
    address1: String,
    address2: String
  },
  products: [ // [필수]
    {
      product: ObjectId,
      count: Number, // 1 이상 99 이하 자연수
      cost: Number // 0 이상 100,000,000 이하 자연수
    }
  ]
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    orderNumber: Number,
    orderer: String,
    addressee: String,
    address: {
      postalCode: Number,
      address1: String,
      address2: String
    },
    deliveryCharge: Number,
    orders: [
      {
        _id: ObjectId,
        orderGroup: ObjectId,
        status: String,
        count: Number,
        cost: Number,
        createdAt: String
      }
    ],
    createdAt: String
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
    orderGroup: {
      _id: ObjectId,
      orderNumber: Number,
      orderer: String,
      addressee: String,
      address: {
        postalCode: Number,
        address1: String,
        address2: String
      },
      deliveryCharge: Number
    },
    status: String,
    courier: String,
    invoice: Number,
    createdAt: String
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
    orderGroup: {
      _id: ObjectId,
      orderNumber: Number,
      orderer: String,
      addressee: String,
      address: {
        postalCode: Number,
        address1: String,
        address2: String
      },
      deliveryCharge: Number
    },
    status: String,
    courier: String,
    invoice: Number,
    createdAt: String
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
    orderGroup: {
      _id: ObjectId,
      orderNumber: Number,
      orderer: String,
      addressee: String,
      address: {
        postalCode: Number,
        address1: String,
        address2: String
      },
      deliveryCharge: Number
    },
    status: String,
    courier: String,
    invoice: Number,
    createdAt: String
  }
}
```

<br></br>

# 8. 장바구니 목록 정보
## [GET] /cart
모든 장바구니 목록 정보 조회
### Response
```js
{
  success: Boolean,
  data: [
    {
      _id: ObjectId,
      user: ObjectId,
      product: ObjectId,
      count: Number,
      createdAt: String
    }
  ]
}
```

## [POST] /cart
장바구니 목록 등록
### Request Body
```js
{
  user: ObjectId, // [필수]
  product: ObjectId, // [필수]
  count: Number, // [필수] 1 이상 99 이하 자연수
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    user: ObjectId,
    product: ObjectId,
    count: Number,
    createdAt: String
  }
}
```

## [GET] /cart/:id
장바구니 목록ID로 특정 장바구니 목록 정보 조회
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    user: ObjectId,
    product: {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[],
      price: Number,
      deliveryCharge: Number,
      discountRate: Number,
      categories: String[]
    },
    count: Number,
    createdAt: String
  }
}
```

## [PUT] /cart/:id
장바구니 목록ID로 특정 장바구니 목록 정보 수정
### Request Body
```js
{
  count: Number // 1 이상 99 이하 자연수
}
```
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    user: ObjectId,
    product: {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[],
      price: Number,
      deliveryCharge: Number,
      discountRate: Number,
      categories: String[]
    },
    count: Number,
    createdAt: String
  }
}
```

## [DELETE] /cart/:id
장바구니 목록ID로 특정 장바구니 목록 정보 삭제
### Response
```js
{
  success: Boolean,
  data: {
    _id: ObjectId,
    user: ObjectId,
    product: {
      _id: ObjectId,
      productName: String,
      option: String,
      images: String[],
      price: Number,
      deliveryCharge: Number,
      discountRate: Number,
      categories: String[]
    },
    count: Number,
    createdAt: String
  }
}
```

<br></br>

# 9. 페이지 정보
## [GET] /myPage?id=회원ID
구매확정되지 않은 주문 개수 조회
### Response
```js
{
  success: Boolean,
  data: {
    order: Number
  }
}
```

## [GET] /sellerPage
결제완료 상태의 주문 개수, 답변이 달리지 않은 문의 개수 조회
### Response
```js
{
  success: Boolean,
  data: {
    order: Number,
    inquiry: Number
  }
}
```