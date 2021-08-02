## 2021-08-02

by `Song`

### Step 1 - Audio Session 활성화
> App Delegate 메소드를 통한 Audio Session 활성화

- `didFinishLaunchingWithOptions` 메소드를 통해 AudioSession 설정
- 배경음과 효과음을 한번에 플레이할 수 있도록 하기 위해 Category는 ambient로 설정

```swift
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    setAudioSession()
    // 기타 코드 생략
}

private func setAudioSession() {
    try? AVAudioSession.sharedInstance().setCategory(AVAudioSession.Category.ambient)
    try? AVAudioSession.sharedInstance().setActive(true)
}
```

