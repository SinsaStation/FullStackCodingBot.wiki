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