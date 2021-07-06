## 유닛 날아가는 애니메이션

### 고려사항

<img src=https://user-images.githubusercontent.com/72188416/124595511-1431bb00-de9c-11eb-90ee-bb457a08c6c3.png width=300>

- 왼쪽으로 보낼 경우 왼편, 오른쪽으로 보낼 경우 오른편 영역 중 어딘가로 날아가야 함
- 점수 등의 요소를 가리지 않도록 레이어 순서 조정 필요

#### 레이어 삭제 순서

- 애니메이션이 비동기적으로 처리되므로, 애니메이션이 끝나기 전 레이어를 superLayer에서 삭제하면 애니메이션이 실행되지 않는다.
- 애니메이션이 실행될 때까지 기다린 후 다음 동작을 실행하면, 애니메이션이 끝나기 전 추가된 사용자 동작으로 인해 버그 발생할 수 있음
- 따라서 다른 레이어들은 바로 삭제 처리
- 애니메이팅 할 레이어는 미리 빼놓은 뒤, CATransaction CompletionBlock을 통해 애니메이션 이후 삭제 처리

```swift
func removeFirstUnit(to direction: Direction) {
        let layerToAnimate = unitLayers.removeFirst()
        
        animate(layer: layerToAnimate, to: direction)
        
        unitLayers.forEach { layer in
            layer.removeFromSuperlayer()
        }
    }
    
    private func animate(layer: CALayer, to direction: Direction) {
        let currentLocation = layer.frame.origin
        
        CATransaction.setCompletionBlock {
            layer.removeFromSuperlayer()
        }
        //(애니메이션 코드 생략)
    }
```
