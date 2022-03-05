# Buttons 컴포넌트

> Buttons 컴포넌트는 세종류로 나뉘며, 모든 버튼에 적용되는 공통 인터페이스가 존재함.

```
interface IButtonProps {
  children: ReactNode;
  onClick?: MouseEventHandler<HTMLButtonElement>;
}
```
## Custom

> 특수한 목적이나 한정적인 용도를 지니는 버튼을 제외한, 범용적으로 쓰이는 버튼들을 묶어둔 컴포넌트.

```
interface ICustomButtonProps extends IButtonProps {
  width: number;
  height: 3 | 4 | 5 | 5.4 | 6 | 6.8;
  fontSize: number;
  color: 'green' | 'dark' | 'white';
  disabled: boolean;
}
```

- `width`: 디자인 된 버튼을 전수조사한 결과, 12가지나 되어서 `width` 설정을 자유롭게 하도록 함.
- `height`: 상대적으로 적은 6가지이므로 넣을 수 있는 값을 정해둠. 
- `font-weight`: `font-size`가 `1.8rem` 이상이면 `700`, 미만이면 `500` 적용되도록 함.
- `padding`: 상하 `0`, 좌우는 `height`에서 `font-size`를 뺸 값을 2로 나눈 뒤, 반올림한 정수값으로 함.
- `display`: 내부에 텍스트를 제외한 다른 요소가 들어갈 경우를 대비해 `display`를 `inline-flex`로 함.  
요소에 별도로 `margin` 값을 주지 않아도 일정한 간격을 두고 정렬될 수 있도록 `justify-content`를 `space-around`로 함.

### 용례

```
<Buttons.Custom
  width={22}
  height={6.8}
  fontSize={2.4}
  color="green"
  disabled={false}
  onClick={onClick}
>
  버튼
</Buttons.Custom>
```

![image](https://user-images.githubusercontent.com/60649092/156894910-c5154d24-0a6f-40f1-9433-ae106777fe7a.png)

## Tab

> 상품 디테일 페이지에서 한정적으로 쓰이는 버튼 컴포넌트.

```
interface ITabButtonProps extends IButtonProps {
  isActive: boolean;
}
```

- `isActive` 여부에 따라 `color`와 `border-bottom`의 색이 변경됨.

### 용례

```
<Buttons.Tab isActive>버튼</Buttons.Tab>
<Buttons.Tab isActive={false}>버튼</Buttons.Tab>
```

![image](https://user-images.githubusercontent.com/60649092/156894154-92b7d078-4947-46b6-97c6-91e86088c6cf.png)

## Menu

> 마이 페이지와 관리자 페이지의 좌측 사이드바에서 한정적으로 쓰이는 버튼 컴포넌트.

```
interface IMenuButtonProps extends IButtonProps {
  isActive: boolean;
  badgeCount: number | undefined;
}
```

- `isActive` 여부에 따라 `color`와 `background-color`가 변경됨.
- `isActive`가 false 일 때, `hover` 된다면 `background-color`가 `lightGreen`으로 변경됨.
- `badgeCount`가 `0`을 초과하면 `badge`가 표시됨.

### 용례

```
<Buttons.Menu isActive={false} badgeCount={0}>
  판매중인 상품
</Buttons.Menu>
<Buttons.Menu isActive={false} badgeCount={3}>
  판매중인 상품
</Buttons.Menu>
<Buttons.Menu isActive badgeCount={100}>
  판매중인 상품
</Buttons.Menu>
```

![image](https://user-images.githubusercontent.com/60649092/156894438-33921e8a-4764-4bea-9848-b4d106187fff.png)
