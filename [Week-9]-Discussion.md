## 언어 매칭 시 보여주는 코드

song
- Swift 
- JavaScript
- Kotlin
- Ruby
- Php

seok
- Python
- C++
- Java
- C
- C#

## To Do List
- [ ] 에러처리 (seok)
- [x] 언어 매칭 코드 (한 언어당 5개)
- [x] 게임오버 시 열받는 메시지
- [x] 게임 난이도 조정
- [x] 앱아이콘, 런치스크린 (song)
- [x] 트랜지션 (song)
- [x] How To (메인 Setting 옆에 Button seok) -> 뷰 손보기
- [x] 타임바 차오르는 애니메이션 (song)
- [x] 피버모드 딜레이 개선(song)
- [x] 배너 광고 (song)
- [ ] 인디케이터 iOS 버전 호환 (seok)
- [x] 폰트 크기 조정

## 게임오버 메시지
### 점수 기준 정하기
- -2000 : C
- 2000-4000: B
- 4000-7000: A
- 7000-: S


### 난이도 낮추기

```swift
func isTimeToLevelUp(afterRaiseCountBy amount: Int) -> Bool {
    raiseAnswerCount(by: amount)
    
    guard memberCount < GameSetting.maxUnitCount else { return false }
    
    switch memberCount {
    case 2:
        return answerCount >= memberCount * 30
    case 3:
        return answerCount >= memberCount * 45
    case 4:
        return answerCount >= memberCount * 60
    default:
        return answerCount >= memberCount * 75
    }
}
```