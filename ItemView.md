## 2021-07-06

by `Seok`

#### Step.1
> ItemViewModel, Storage 생성
- Protocol로 메서드 구현하여 테스트에 용이하도록 구현
- Dummy Data 만들어서 추후 View에 bind예정
- 추후 필요시 Delete 메서드 추가
- 임의로 3개의 unit data 특정 시간마다 변경 로직 필요

```swift
import Foundation
import RxSwift

class ItemStorage: ItemStorageType {
    
    private var storage:[Unit] = [
        //Dummy Data
        Unit(uuid: 0, image: .cPlusPlus, level: 1, count: 1),
        Unit(uuid: 1, image: .java, level: 1, count: 1),
        Unit(uuid: 2, image: .kotlin, level: 1, count: 1),
        Unit(uuid: 3, image: .swift, level: 1, count: 1)
    ]
    
    private lazy var unitStorage = BehaviorSubject(value: storage)
    
    @discardableResult
    func create(item: Unit) -> Observable<Unit> {
        storage.append(item)
        unitStorage.onNext(storage)
        return Observable.just(item)
    }
    
    @discardableResult
    func list() -> Observable<[Unit]> {
        return unitStorage.asObservable()
    }
    
    @discardableResult
    func update(previous: Unit, new: Unit) -> Observable<Unit> {
        if let index = storage.firstIndex(where: { $0.uuid == previous.uuid}) {
            storage.remove(at: index)
            storage.insert(new, at: index)
        }
        unitStorage.onNext(storage)
        return Observable.just(new)
    }
}
```