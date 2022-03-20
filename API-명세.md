# 1. 회원 정보
## [GET] /user
모든 회원 정보 조회
### Respond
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