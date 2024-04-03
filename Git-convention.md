# Git-Flow

- feature
- develop
- release
- production (=main =master)
- hotfix


## git-flow 참고 자료
- https://techblog.woowahan.com/2553/
- https://medium.com/corca/%EC%8B%A4%EB%AC%B4%EC%97%90%EC%84%9C-%EC%82%AC%EC%9A%A9%EB%90%98%EB%8A%94-git-flow-%EC%82%AC%EC%9A%A9%EB%B2%95-aka-app%EA%B0%9C%EB%B0%9C%EC%97%90-%EC%93%B0%EC%9D%B4%EB%8A%94-git-flow-%EB%B8%8C%EB%9E%9C%EC%B9%AD-%EC%A0%84%EB%9E%B5-9e860d7ce771
- https://icerabbit.tistory.com/55



## Basic
1. 작은 기능 하나 구현 할 때 마다 커밋하기  
2. 선 issue 발행 / 후 feature 브랜치에서 작업
3. PR은 작업 분량으로 정상작동 내용이 있다면 머지하는 식으로 작은 단위의 작업
4. PR은 작업이 끝나서 리뷰를 받을 수 있는 상황 / 아닐 시에는 draft PR 

## Branch name
`feature/{구현 기능}` ex) feature/review, feature/login, feature/main ...

브랜치를 새로 생성할 때에는 develop 브랜치를 기점으로 생성하기

### Commit Message
`작업유형: 작업내용` ex) add: login 파일 추가

- 작업 유형
  - 파일 추가 : add
  - 버그 수정 : fix
  - 리팩터링 : refactor
  - 파일 삭제 : remove
  - 기능 추가 : feat
  - 문서 수정 : docs
  - 주석 추가 : comment  

- 작업 내용은 한국어/영어 상관 없음
- 작은 기능 하나 구현 할 때 마다 커밋하기

## Issue
`[작업유형] 작업내용`
ex) [Feat] 리뷰 목록 

## PR
`[작업유형/#이슈번호] 작업내용`
ex) [Feat/#59] 리뷰 쓰기 구현 완료  

