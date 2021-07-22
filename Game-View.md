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

> UIProgressView 활용하기

- AutoLayout height constraints를 조정하여 progressView 높이 변경
- 모서리 눌림 현상 발생

<img width="362" alt="눌린 진행바" src="https://user-images.githubusercontent.com/72188416/125012033-752bdf80-e0a4-11eb-8ee8-c08003e9e700.png">

- progressView를 subclassing, layoutSubviews를 override하여 layer의 mask를 새로 그려주는 것으로 해결

```swift
override func layoutSubviews() {
    super.layoutSubviews()
  	let cornerRadius = self.bounds.height * 0.5 // 둥근 모서리
    let maskLayerPath = UIBezierPath(roundedRect: self.bounds, cornerRadius: cornerRadius)
    let maskLayer = CAShapeLayer()
    maskLayer.frame = self.bounds
    maskLayer.path = maskLayerPath.cgPath
    self.layer.mask = maskLayer
}
```
<img width="362" alt="모서리를 둥글게 둥글게" src="https://user-images.githubusercontent.com/72188416/125013802-76124080-e0a7-11eb-8e5c-542839bef71e.png">


## 2021-07-16

by `seok`

### Step 3
> 게임 난이도 조정
- 기존 고정 난이도 기준을, memberCount에 따라 동적으로 변경

```swift
func isTimeToLevelUp() -> Bool {
        
    guard memberCount < GameSetting.maxUnitCount else { return false }
        
    switch memberCount {

    case 2:
        return answerCount >= memberCount * 20
    case 3:
        return answerCount >= memberCount * 30
    case 4:
        return answerCount >= memberCount * 50
    default:
        return answerCount >= memberCount * 60
    }
}
```