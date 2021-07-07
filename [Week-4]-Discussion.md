## 안건

### 브랜치 머지 진행

- 머지 및 코드 리뷰
- 초반 리팩토링 함께 진행, 방향 맞춘 뒤 각자 진행 

### Swift Lint 적용

- 적용 후 룰에 따라 코드 스타일 수정
- `trailing_whitespace`, `line_length` 제외

### Deployment Target, 지원 디바이스 결정

- Deployment Target: 12.1 -> SceneDelegate 미사용으로 변경
- 지원 디바이스: iPhone 시리즈 전부 (4s ~ 12 pro max)


### MainViewController 논의

- 메뉴 카테고리: `Shop`, `Item`, `Ranking`
- 전부 풀스크린으로 표시, 뒤로가기 버튼 추가
 
### ItemViewController 논의

- 하단 가로 CollectionView에 모든 아이템 보여주고, 아이템 누를 시 상단 View에 업데이트 정보 추가

### GameView 논의
### 구현 내용 및 일정 정하기