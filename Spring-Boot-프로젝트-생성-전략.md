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