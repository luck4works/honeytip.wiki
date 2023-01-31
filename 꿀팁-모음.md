꿀팁

<프로젝트 생성 관련>
1. 스프링 스타터 웹페이지와 이클립스 스타터 도구는 내용이 같다
2. 웹페이지의 경우 이클립스 환경설정 파일이 없다
3. 다음은 이클립스 환경설정 파일이다
.classpath
.project
build
.gradle
.settings
bin
4. 이걸 제외하면 순수 소스가 되는데, 이려면 svn checkout 시에 피곤해진다
5. 이클립스에서 svn 싱크는 java or workspace 둘중 하나만 맞추면 되는듯 하다
6. 완전 편법으로 순수 소스만 관리해 볼 수 있다
- 스타터 사이트에서 프로젝트를 만든다
- 이클립스에서 gradle project import 한다
- svn에는 환경설정 파일을 제외하고 소스만 올린다
- 똑같은 프로젝트를 각 개발자 환경에서 생성한다
- repository를 연결하고 override update를 한다

<깃 제품 비교>
1.깃랩
프로젝트=레파지토리
web ide 지원(vscode)
소스 관리 기능만

2.깃헙
프로젝트 N:1 레파지토리, 프로젝트와 레파지토리는 별도
web ide 지원(vscode)
프로젝트 관리기능 지원

3.비트버킷
프로젝트 1:N 레파지토리, 프로젝트 아래 레파지토리 생성
프로젝트는 레파지토리를 모아놓는 폴더 같은 느낌
프로젝트 관리는 Jira에서 완전히 별도로


<로컬 프로젝트 생성 -> 깃헙>
1. 우선 깃헙에서 repo를 만든다(원격 repo)
2. 이클립스에서 만들어진 원격 repo를 clone 한다(local repo - remote repo 연결)
3. 이클립스에서 프로젝트 생성 후 local repo에 share 한 다음 커밋&푸시를 한다
4. 체크아웃은 마찬가지로 원격저장소 클론 후 워킹트리에서 체크아웃 한다


<깃헙 -> 로컬 체크아웃>
1. 깃헙 원격저장소를 clone 받고 local repo를 지정
2. 워킹트리에서 해당 프로젝트 checkout, 정확히는 import project 이다
3. 이 과정에서 프로젝트 설정이 날아가기 때문에(순수 소스만 커밋됨) checkout 후 gradle native를 붙여야 한다


깃은 폴더 안에 .git을 만들고, 해당 폴더 자체를 통으로 repo로 사용한다
해당 폴더(repo) 안에 여러개의 프로젝트가 생성된다(one repo many project)


남은 것은 팀싱크로나이즈 fetch_head에서 뭔가 이상허다 -> 이클립스 버그로 보임
이클립스에서 프로젝트 생성 후 local repo에 쉐어할때, 생성된 프로젝트의 경로는 어떻게 되는가?
워크스페이스 -> 로컬저장소(깃이 관리하는)워킹 트리로 이동한다, 연결 끊어도 계속 남아있다
svn도 몬가 기본 workspace가 아닌 다른데다가 checkout 하고 gradle native를 붙이면 되는듯허다 -> NO 안됨
놀랍게도 github 주소를 가지고 svn에서 가져다 쓰면 gradle native를 붙여서 동작이 가능하다! -> svn과 git의 혼용이 가능하다!