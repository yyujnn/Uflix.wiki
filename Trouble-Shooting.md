# 🔧 Trouble-Shooting

개발 중 발생했던 주요 이슈와 해결 방법을 정리합니다.

---

## 🔄 ViewModel Input/Output 구조 설계 시 혼란

### 🚨 문제점
- RxSwift 도입 초기에 ViewModel 내부 바인딩과 상태 흐름이 복잡하게 뒤섞임
- ViewController가 어떤 이벤트를 주고받아야 하는지 불명확

### 💡 해결 방법
- `Input` / `Output` 구조로 책임 분리
- 외부 출력은 `Driver`, 내부 상태는 `Relay` 사용
- ViewController는 바인딩과 구독만 담당하도록 설계

---

## ⏱ 검색 UX와 추천 키워드 충돌

### 🚨 문제점
- 타이핑할 때마다 API 호출 → 네트워크 과부하
- 동일 검색어 중복 저장 및 UI 혼선

### 💡 해결 방법
- `debounce`, `distinctUntilChanged` 적용
- 검색 버튼 전용 이벤트 분리
- 추천/히스토리 UI 분리

---

## 📦 CoreData 기반 찜 목록 동기화 문제

### 🚨 문제점
- 찜 추가/삭제 시 UI 반영 누락
- 정렬 기준 일관성 없음
- 편집 모드에서 emptyView 갱신 누락

### 💡 해결 방법
- CoreData 변경 시 `PublishRelay<Void>` 사용해 UI 업데이트 트리거 발행
- `savedDate` 기준 정렬 로직 통합
- 비어있을 경우 emptyView 갱신 처리

---

## 🧩 UICollectionView 선택 UI 불일치

### 🚨 문제점
- 편집 모드에서 체크박스 UI와 실제 선택 상태 불일치

### 💡 해결 방법
- `combineLatest`로 상태 동기화
- `cell.configure(...)` 재호출로 일관성 유지
