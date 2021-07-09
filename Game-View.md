## 2021-07-08

by `Song`

### Step 1 - 모든 iPhone 기종에 대응하는 오토레이아웃

<img width="750" alt="오토레이아웃" src="https://user-images.githubusercontent.com/72188416/124876600-2713cf00-e005-11eb-86e3-eafe255cc4c2.png">

- 기기에 따라 가장 가변적인 window `height`를 기준으로 View들의 크기를 잡음
  - Game View (PerspectiveView, Time Bar View, Unit Stacks 포함): 전체 View 대비 0.46만큼의 높이
  - Direction Buttons: 전체 View 대비 0.15만큼의 높이
  - Score Label: 전체 View 대비 0.15만큼의 높이
- 각 요소가 가지는 높이에 대비하여 너비 설정 (Aspect Ratio 활용)

## 2021-07-09

### Step 2 - 남은 시간을 나타내는 time bar 만들기 

> `고려한 방식`
> 1. UIProgressBar 활용하기
> 2. UIVIew + CALayer를 통해 커스텀 구현



