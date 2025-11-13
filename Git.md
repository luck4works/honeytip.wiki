## 사용 팁
### 깃 특성
* 깃은 폴더 안에 .git을 만들고, 해당 폴더 전체를 저장소로 사용한다.
* 깃헙 기본 설정은 순수 소스만 저장되고, 이클립스 프로젝트 설정 등이 없다.
* 해당 폴더(저장소) 안에 여러 개의 프로젝트가 생성된다(one repo many project)
* github 주소를 가지고 svn에서 가져다 쓰면 gradle native를 붙여서 동작이 가능하다 -> svn과 git의 혼용이 가능하다
* 이클립스 team synchronize의 fetch_head는 버그가 많은 것으로 보인다.(변경 사항이 제대로 반영되지 않고, 이클립스 재시작 후에 반영되는 것으로 보임)
* 이클립스에서 프로젝트 생성 후 로컬 저장소에 share 하면 프로젝트가 workspace -> 로컬 저장소 working tree로 이동하며, disconnect 해도 계속 남아있다.
### 저장소에서 부분(특정 폴더) 클론하기
```
// 먼저 로컬 저장소로 만들 위치로 이동 후 수행
$ git init // 해당 위치를 로컬 저장소로 만듬
$ git remote add -f origin [원격 저장소 URL] // 원격 저장소 등록, -f(fetch) 옵션이 필요한지는 모르겠음

$ git sparse-checkout init
$ git sparse-checkout set "[폴더명]" // 정확히 해당 폴더명만 적고, /folder/*, /folder, folder/ 이런 식으로는 사용하지 않음
$ git pull origin master

$ git sparse-checkout list //부분 클론 목록 확인
$ git remote -v //원격 저장소 확인
$ git config -l //설정 확인
```
## 사용 방법
### 사용 환경
* 이클립스 - 깃헙
### 로컬 프로젝트 생성 -> 깃헙
1. 깃헙에서 원격 저장소 생성
1. 이클립스에서 원격 저장소 clone(로컬 저장소 - 원격 저장소 연결)
1. 이클립스에서 프로젝트 생성 후 로컬 저장소에 share 한 다음 commit(프로젝트 - 로컬 저장소 연결)
1. 체크아웃은 마찬가지로 원격저장소 클론 후 워킹트리에서 체크아웃 한다
### 깃헙 -> 로컬 체크아웃
1. 깃헙 원격 저장소를 clone 받고 로컬 저장소를 지정
1. 이클립스 working tree에서 해당 프로젝트 checkout(정확히는 import project)
1. checkout 후 이클립스에서 gradle native 붙임

## Git 솔루션 별 간단 비교
### 깃랩
* 프로젝트=레파지토리
* web ide 지원(vscode)
* 소스 관리 기능만
### 깃헙
* 프로젝트 N:1 레파지토리, 프로젝트와 레파지토리는 별도
* web ide 지원(vscode)
* 프로젝트 관리기능 지원
### 비트버킷
* 프로젝트 1:N 레파지토리, 프로젝트 아래 레파지토리 생성
* 프로젝트는 레파지토리를 모아놓는 폴더 같은 느낌
* 프로젝트 관리는 Jira에서 완전히 별도로

## 간단 사용 전략
### 브랜치 사용
* 최종적으로 원격 main을 사용하여 배포
* 원격 main에서 로컬 main으로 클론 -> 로컬 main 에서 브랜치하여 기능 개발
* 이 로컬 브랜치는 로컬에서만 사용하고, 원격에는 올리지 않음
* 이 로컬 브랜치는 자주 커밋(특히 ai 코딩 작업 전에)
### commit/push 반복
1. 원격 main에서 로컬 main으로 fetch/pull 
2. 로컬 main에서 로컬 브랜치로 merge 
3. 충돌해결 후 커밋
4. 로컬 브랜치에서 로컬 main으로 squash merge
5. 로컬 main에서 원격 main으로 push
6. 로컬 브랜치 삭제