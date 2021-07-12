## 2021-07-12

by `Song`

### ViewController 흐름도

<img width="900" alt="게임 씬 흐름도" src="https://user-images.githubusercontent.com/72188416/125280526-1b4f4200-e350-11eb-8c06-590ec8f7203e.png">

- 새로운 게임 / 현재 게임 재개 시 ViewController가 취해야하는 동작이 다름
  - 예컨대, 새로운 게임이라면 ImageView로 이뤄진 UnitStack의 이미지들을 리셋시켜야 한다.
  - 그러나 이미 진행되고 있던 게임이라면 리셋할 필요가 없다.
- 일시정지 화면에선 유저가 두 경우 모두를 선택할 수 있으므로 판단할 수 있는 로직이 필요하다.

### GameStatus 타입 생성

```swift
enum GameStatus {
    case new
    case pause
    case resume
}
```

- 상태들을 나열한 `GameStatus` 생성
- 게임오버의 경우 new와 동작 차이가 없으므로 따로 생성하지 않았다 

```swift
private(set) var newGameStatus = BehaviorRelay<GameStatus>(value: .new)
```

- GameViewModel은 GameStatus 값을 방출하는 BehaviorRelay를 가지고 있다
- 그리고 PauseViewModel과 GameOverViewModel을 초기화할 때 이 릴레이를 넘겨주도록 했다

```swift
viewModel.newGameStatus
    .subscribe(onNext: { [weak self] gameStatus in
        guard let self = self else { return }
        switch gameStatus {
        case .new:
            // view 리셋
        case .pause:
            // view 리셋하지 않음
        case .resume:
            // view 리셋하지 않음
        }
}).disposed(by: rx.disposeBag)
```
- 각 GameViewController의 버튼을 누르게 되면 릴레이로 GameStatus를 보내어 GameViewController가 알맞게 동작한다

