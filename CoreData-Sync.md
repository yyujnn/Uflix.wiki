# 💾 CoreData Sync Strategy

찜 목록 데이터를 CoreData에 저장하고, UI와 동기화하는 방식입니다.

## 🔄 데이터 흐름

1. ViewModel이 CoreDataManager를 통해 `fetchFavorites()` 호출
2. `BehaviorRelay<[FavoriteMovie]>`에 저장
3. ViewController는 `relay.asDriver()`를 받아 컬렉션뷰 바인딩

## ✅ 삭제 / 추가 동기화

- 찜 추가/삭제 시 CoreDataManager 수정 후 relay 갱신:  
  `allMoviesRelay.accept(updatedArray)`
- relay 구독으로 UI는 자동 업데이트

## 🧹 편집 모드 Empty 상태 처리

- Relay 변경 시 `emptyView.isHidden = !movies.isEmpty`
- 삭제 후 영화가 없으면 Empty 상태 표시

