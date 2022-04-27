GlobalNavBar의 설정을 변경하려면 `getStaticProps`에서 props로 gnb 옵션을 설정할 수 있습니다.

GlobalNavBar를 숨기고 싶으면 `active: false`로 설정하면 됩니다.

메뉴(를 숨기고 해당 페이지 타이틀을 로고 우측에 넣으려면 `title`을 설정하면 됩니다.

```js
import { GetStaticProps } from 'next';

function Component {
  //...
}

export const getStaticProps: GetStaticProps = () => {
  return {
    props: {
      gnb: {
        active: true,
        title: '관리자 페이지'
      }
    }
  };
};

export default Component;
```

![image](https://user-images.githubusercontent.com/67459853/165439097-9e788273-76f3-4a9b-8d7e-27a23b4d9d22.png)

아무런 설정도 하지 않았을 경우

![image](https://user-images.githubusercontent.com/67459853/165439152-099f7630-e041-4789-aee7-3ffb09dc5544.png)

