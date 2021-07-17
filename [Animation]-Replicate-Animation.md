## 2021-07-17

by `Song`

### Step 1 - View에 꽉차도록 이미지 반복 배치

> CAReplicatorLayer는 sublayer를 지정된 count만큼 복제하여 채운다
> - instanceCount: 반복 개수 설정 
> - instanceTransform: 반복 변화 값 설정

1. 가로 방향의 ReplicatorLayer 생성, `PAUSED` 텍스트 이미지를 sub로 추가하여 반복.
```swift
let horizontalCountInFloat = frame.width / imageSize.width + 1
horizontalReplicatorLayer.instanceCount = Int(horizontalCountInFloat)
horizontalReplicatorLayer.instanceTransform = CATransform3DMakeTranslation(imageSize.width, 0, 0)
horizontalReplicatorLayer.addSublayer(imageLayer)
```
2. 세로 방향의 ReplicatorLayer엔 가로 ReplicatorLayer를 sub로 추가하여 반복.
```swift
let verticalCountInFloat = frame.height / imageSize.height + 1
verticalReplicatorLayer.instanceCount = Int(verticalCountInFloat)
verticalReplicatorLayer.instanceTransform = CATransform3DMakeTranslation(0, imageSize.height, 0)
verticalReplicatorLayer.addSublayer(horizontalReplicatorLayer)
```

`결과`

<img src="https://user-images.githubusercontent.com/72188416/126029527-40c1add2-3800-4383-99fc-a9c2e13baa61.PNG" width=300>



### Step 2 - 이미지를 짝수/홀수 줄 마다 어긋나게 배치

- 짝수와 홀수 줄을 그리는 ReplicatorLayer를 각각 생성
- horizontalReplicatorLayer의 origin을 다르게 지정하여 반복시킴
- Row를 enum 타입으로 생성, 이후 짝/홀이 아닌 다른 패턴의 반복으로 수정이 용이하도록 작성

```swift
enum Row: CaseIterable {
    case even
    case odd
    
    func origin(imageSize: CGSize) -> CGPoint {
        switch self {
        case .even:
            return CGPoint(x: 0, y: 0)
        case .odd:
            return CGPoint(x: imageSize.width/2 * -1, y: imageSize.height)
        }
    }
}
```

- `CaseIterable`을 채택하여 손쉽게 사용

```swift
Row.allCases.forEach { replicates(for: $0) }
```

`결과`

<img src="https://user-images.githubusercontent.com/72188416/126029532-bbeded1d-cb78-4665-a65e-be995cae6d7b.PNG" width=300>


### Step 3 - 짝수/홀수 줄 반대 방향으로 움직이는 무한 애니메이션 생성

- 이미지 애니메이션 더하는 메소드의 인자로 Row를 전달
- 짝수와 홀수일 때 진행 방향을 반대로 설정
- `imageSize.width` 만큼 무한히 움직이도록 설정하여 연결 동작처럼 보이도록 함

```swift
let originalPosition = imageLayer.position
let finalPosition = CGPoint(x: originalPosition.x - imageSize.width, y: originalPosition.y)
animation.fromValue = row == .even ? originalPosition : finalPosition
animation.toValue = row == .even ? finalPosition : originalPosition
animation.repeatCount = .infinity
```


`결과`

<img src="https://user-images.githubusercontent.com/72188416/126030279-1649e580-062c-422c-8764-840d70412234.gif" width=300>


### Step 4 - 재사용성 고려

- 일시정지 화면, 게임오버 화면 등에서 반복적으로 사용되는 애니메이션
- ReplicateAnimationView 클래스 공통 사용, 설정하는 이미지와 한 줄 당 이미지 개수를 메소드 파라미터로 두어 재사용 용이하도록 함
- Image enum 구축 (ReplicateAnimationView name space)

```swift
enum Image {
    case paused
    case gameover
    
    var name: String {
        switch self {
        case .paused:
            return "text_paused"
        case .gameover:
            return "text_gameover"
        }
    }
}
```

- GameOverViewController에서 간단히 호출
```swift
backgroundView.draw(withImage: .gameover, countPerLine: 3.8)
```

`결과`

<img src="https://user-images.githubusercontent.com/72188416/126030539-5c1bdbee-6aac-4611-9d2c-47262edbeb98.gif" width=300>

