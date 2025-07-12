# 🧩 ViewModel Design

## Input / Output 구조

```swift
struct Input {
  let trigger: Observable<Void>
  let searchText: Observable<String>
  /* ... */
}
struct Output {
  let results: Driver<[Movie]>
  let isLoading: Driver<Bool>
  /* ... */
}
```
## 설계 기준
- Input: View에서 전달되는 이벤트, 외부 의존성 없음
- Output: Driver 또는 Signal, UI에 안전하게 바인딩 가능
- 내부 상태는 BehaviorRelay, PublishRelay로 관리
- ViewModel 내부는 순차적 transform(input:) 함수로 처리