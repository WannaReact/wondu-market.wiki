# TextInput
라벨이 없고 border는 bottom만 있는 text 타입의 input

- `width`: Input 컴포넌트의 길이
- `maxLength`: input의 maxLengnth 어트리뷰트
- `placeholder`: input의 placeholder 어트리뷰트

# TextInputBox
라벨이 존재하고, 테두리가 있는 input

- `width`: Input 컴포넌트의 길이
- `maxLength`: input의 maxLengnth 어트리뷰트
- `labelName`: 라벨에 들어갈 텍스트
- `placeholder`: input의 placeholder 어트리뷰트
- `option`: input의 우측에 추가 정보 표시
  - `limit`: "(현재 글자수)/(최대 글자수)"를 표시함
  - `password`: 유효성 검사 통과 여부를 이미지로 표시함. 그리고 option을 password로 설정하면 input의 type 어트리뷰트의 값이 password가 된다.
  - `unit`: 돈 또는 상품의 단위를 표시함. 단위 이름은 `unit` props에 별도로 작성해야 한다.
- `type`: input의 type을 명시적으로 설정
- `unit`: option이 unit일 때, 단위 이름을 설정