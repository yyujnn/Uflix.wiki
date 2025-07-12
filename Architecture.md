# 🏛 Architecture

UFlix는 `MVVM + RxSwift` 아키텍처를 기반으로 설계되었습니다.

## 구조 요약

- **ViewController**  
  - UI 초기화, Input 이벤트 바인딩, Output 구독 담당  
- **ViewModel**  
  - Input/Output 정의, Network & CoreData 연동  
- **Model**  
  - `Movie`, `FavoriteMovie`, `VideoResponse` 등 도메인 데이터  
- **Service / Manager**  
  - 네트워크 (`MovieService`, `NetworkManager`), 검색이력 (`SearchHistoryManager`), 로컬DB (`CoreDataManager`)  
- **Common / Extensions**  
  - View 확장, 리소스, 유틸리티 등

## Data Flow

ViewController → (events) → ViewModel.Input
ViewModel → (Output.Driver/Signal) → ViewController UI

- 비동기 변경은 `Relay` → `Driver` 변환
- 모든 UI 연결은 `MainScheduler`에서 실행


- 비동기 변경은 `Relay` → `Driver` 변환
- 모든 UI 연결은 `MainScheduler`에서 실행

