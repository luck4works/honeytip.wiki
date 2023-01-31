<프로젝트 생성 관련>
* 스프링 starter 웹페이지와 이클립스 starter 도구는 내용이 같다
* 웹페이지의 경우 이클립스 환경설정 파일이 없다.
* 다음은 이클립스 프로젝스 생성시 소스 외 추가로 생성되는 폴더/파일이다.
.classpath
.project
build
.gradle
.settings
bin
* 이걸 제외하면 순수 소스가 되는데, 이려면 svn checkout 시에 피곤해진다
* 이클립스에서 svn 싱크는 java or workspace 둘중 하나만 맞추면 되는듯 하다