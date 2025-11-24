## 잇슈 안드로이드 팀 협업 컨벤션
<br>

## I. Github 컨벤션

### 1. 이슈는 한 페이지 이상 넘어가지 않게 한다.
- 한 페이지는 25개의 이슈를 올릴 수 있다.


### 2. 개인당 PR은 2개 이상 한번에 올리지 않는다.
- 3인 * 2개 = open PR 6개

### 3. 작업 시작 전에 어느 부분 작업하려고 한다고 슬랙에 공유한다.
- 최대한 같은 파일을 만지지 않게 한다.

<br><br>

## Ⅱ. Code 컨벤션

### 1. ViewModel 상태 관리 컨벤션

#### 1) UiState 구성 원칙
- UI에서 관찰해야 하는 값만 UiState에 포함한다.
- ViewModel 내부 로직에서만 사용되는 값(비교, 임시 저장 등)은 UiState가 아닌 ViewModel 내부의 private 변수로 관리한다.
 

<br><br>
## 다른 컨벤션 보러가기 
- [Android convention 바로가기](https://github.com/EAT-SSU/Android/wiki/Android-convention)
- [Git convention 바로가기](https://github.com/EAT-SSU/Android/wiki/Git-convention)