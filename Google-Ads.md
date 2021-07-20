## 2021-07-20

by `Seok`

#### Step.1
> CocoaPods 추가 및 AppDelegate에서 광고 setup
- 구글 애드몹 계정생성
- Test App 등록
- GAD ID 발급
- Info.plist 등록

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    GADMobileAds.sharedInstance().start(completionHandler: nil)
}
```

#### Step.2
```swift
> 광고Setup -> 광고보기 -> reSetup
private func setupGoogleAds() {
    let request = GADRequest()
    // 하기 ID는 Test ID로 앱 베포시에 변경해야 함!
    GADRewardedAd.load(withAdUnitID: IdentiferAD.test, request: request) { ads, error in
        if let error = error {
            print(error.localizedDescription)
        } else {
            self.rewardedAd = ads
            print("Ad Loaded")
            self.rewardedAd?.fullScreenContentDelegate = self
        }
    }
}
```
- ShopViewController에서 Google 광고 Setup

```swift
func setupButton() {
    moveToAdsButton.rx.tap
        .subscribe(onNext: { [unowned self] in
            self.loadGoogleAds(rewardedAd)
        }).disposed(by: rx.disposeBag)
}

private func loadGoogleAds(_ status: GADRewardedAd?) {
    guard status != nil else { return }
    rewardedAd?.present(fromRootViewController: self) {
        print("Get Moeny")
    }
}
```
- 광고가 준비되면 버튼클릭 시 광고 보여주기

```swift
// MARK: Google Ads
extension ShopViewController: GADFullScreenContentDelegate {
    // swiftlint:disable:next identifier_name
    func adDidDismissFullScreenContent(_ ad: GADFullScreenPresentingAd) {
        print("Ads dismissed")
        setupGoogleAds()
    }
}
```
- 광고는 일회용이기 때문에, dismiss되면 광고 다시 setup