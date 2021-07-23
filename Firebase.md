## 2021-07-22

by `Seok`

#### Step.1
> Firebase관리 객체 생성
- 첫 로그인 유저(!snapshot.exists())의 경우 default values 넣어주는 메서드 추가
- 화면에 보여줄 정보 firebase에서 가져오는 메서드 추가

```swift
import Foundation
import RxSwift
import Firebase

final class DatabaseManager: DatabaseManagerType {
    
    private var ref: DatabaseReference
    let data = [Unit]()
    
    init(_ ref: DatabaseReference) {
        self.ref = ref
    }
    
    func initializeDatabase(_ uuid: String) {
        ref.child("users").child(uuid).getData { [unowned self] error, snapshot in
            guard error == nil else { return }
            
            if !snapshot.exists() {
                let jsonString = FirebaseDataManager.transformToString(uuid)
                self.ref.child("users").child(uuid).setValue(["units": jsonString])
            }
        }
    }
    
    @discardableResult
    func getFirebaseData(_ uuid: String) -> Observable<[Unit]> {
        Observable.create { [unowned self] observer in
            self.ref.child("users").child(uuid).getData { error, snapshot in
                if let error = error {
                    observer.onError(error)
                }
                
                if let data = snapshot.value as? [String: Any] {
                    observer.onNext(FirebaseDataManager.transformToStruct(data))
                }
            }
            return Disposables.create()
        }
    }
}
```

> Firebase와 통신하기 위한 Data 형식을 바꿔주는 객체 생성
- Firebase에 객체 저장을 위해 특정형태로(NSString, NSDictionary ...) 변경필요
- Firebase에서 가져온 데이터를 필요한 객체(Unit)으로 변경필요

```swift
import Foundation
import Firebase

struct Units: Decodable {
    let units: String
}

final class FirebaseDataManager {
    
    static func transformToStruct(_ data: [String: Any]) -> [Unit] {
        
        do {
            let jsonData = try JSONSerialization.data(withJSONObject: data, options: [])
            let units = try JSONDecoder().decode(Units.self, from: jsonData)
            let unit = try JSONDecoder().decode([Unit].self, from: Data(units.units.utf8))
            return unit
        } catch let error {
            print(error)
        }
        
        return []
    }
    
    static func transformToString(_ uuid: String) -> String? {
        let data = Unit.initialValues()
        
        do {
            let encodedData = try JSONEncoder().encode(data)
            let storedData = String(data: encodedData, encoding: .utf8)
            return storedData
        } catch let error {
            print(error)
        }
        
        return ""
    }
}
```
## 2021-07-23

by `Seok`

#### Step.2
> Storage 구조 수정
- Storage 데이터 불러오는 속도 개선을 위한 구조 수정
- 앱 서비스 안정성(네트워크 불안정 등으로 부터)을 위한 구조 수정
- DB I/O 최소화를 위한 구조 수정
- 하기 구조를 바탕으로 기존 코드 수정 필요

<img width="951" alt="스크린샷 2021-07-23 오후 12 47 58" src="https://user-images.githubusercontent.com/74946802/126735334-b1ab0632-ac7d-4732-b84e-9ac8994d6ea3.png">