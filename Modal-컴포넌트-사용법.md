# Modal 사용법 
Modal을 사용할 컴포넌트에 isModal state를 하나 생성해주어야한다. 

* `isModal`: 모달창 display: block, none을 결정해주는 state(boolean)값
* `setIsModal`: isModal의 setter 함수
* `cancelText`: 아니오 버튼에 들어가는 Text 내용
* `checkText`: 예 버튼에 들어가는 Text 내용
* `onClick`: 예 버튼 클릭 시 진행될 콜백함수
* `children`: 모달창 Text 문구  (문구에서 줄바꿈은 `<br />`로 처리)


`const [ isModal, setIsModal ] = useState(false)` 로 지정
<br />
Modal을 띄우는 트리거가 될 요소에 클릭이벤트로 `setIsModal(prev=>!prev)` true값으로 전환

