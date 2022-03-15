# StarRating 컴포넌트
```
interface IRatingProps {
  rating: number;
  readOnly: boolean;
  setRating?: Dispatch<SetStateAction<number>>;
}
```
- `rating`: 별점.
- `readOnly`: 별점이 단순 표시 용도인지 리뷰 작성 시 입력 용도인지 정하는 속성.
- `setRating`: 클릭 시 별점을 정하는 onClick 이벤트 핸들러 함수. 해당 컴포넌트를 사용하는 컴포넌트나 페이지에서 useState 훅으로 setState 함수를 만들어서 props로 전달해야함.

## 용례

StarRating 컴포넌트는 Fragment로 감싼 채 반환되므로 별도의 Wrapper를 만들어서 레이아웃 할 것을 권장함.

### 별점 표시용
```
<Styled.RateWrapper>
  <StarRating rating={3} readOnly />
</Styled.RateWrapper>       
```

![image](https://user-images.githubusercontent.com/60649092/158438807-22512556-2e16-4021-850b-fd2d5031a125.png)

### 별점 입력용

```
<Styled.RateWrapper>
  <StarRating
    rating={rating}
    readOnly={false}
    setRating={setRating}
  />
</Styled.RateWrapper>
```

![starRating](https://user-images.githubusercontent.com/60649092/158439924-fb9c3178-b229-4d45-9315-e691402f2b9a.gif)

- hover 시, hover 된 위치의 별까지 점등.
- 클릭 시, 클릭한 별까지 표시되고 별점 지정.
- 클릭 후, hover 시 hover 된 별까지 점등.
- hover 벗어날 시, 초기 별점(0 or 초기값)으로 회귀.
- 클릭 후, 해당 별점의 별을 다시 클릭하면 별점 0으로 초기화.