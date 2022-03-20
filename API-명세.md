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
  nickname: 'wanna_react',
  phone: '010-1234-5678',
  email: 'react@gamil.com'
});
```
api 함수 내부에서 axios를 사용하고 있습니다.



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

## [POST] /user
회원 정보 등록
### Request