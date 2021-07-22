```swift
private func setupAppleGameCenterLogin() {
    GKLocalPlayer.local.authenticateHandler = { gcViewController, error in
        guard error == nil else { return }
            
        if GKLocalPlayer.local.isAuthenticated {
            GameCenterAuthProvider.getCredential { credential, error in
                guard error == nil else { return }
                    
                Auth.auth().signIn(with: credential!) { [unowned self] user, error in
                    guard error == nil else { return }
                        
                    if let user = user {
                        self.viewModel.getUserInformation(from: user.user.uid)
                    }
                }
            }
        } else if let gcViewController = gcViewController {
            print(gcViewController)
        }
    }
}
```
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