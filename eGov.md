### 용어정리
* 실행환경: 전자정부 .jar 파일
* 개발환경: 전자정부용으로 개조된 이클립스/기타 도구

### 적용규칙(4.2 메뉴얼)
* controller/serivce/repository 레이어를 나누고, 인접 레이어간에만 호출할것
* "[웹어플리케이션 루트 디렉토리]/WEB-INF/lib/" 폴더에 "org.egovframe.rte"로 시작하는 .jar 파일이 존재하는지 확인
* org.egovframe.rte 패키지 import 해서 사용
* batis 계열의 경우 repository class는 EgovAbstractDAO(EgovAbstractMapper) extends
* hibernate/jpa 계열의 경우 쓰던대로 CrudRepository/JpaRepository 사용 -> 뭐임... 결국 이건 없다는 소리
* Spring JDBC의 경우 아무것도 쓰지 않아도 된다. batis, jpa 외의 경우에는 그냥 스프링 오리지널을 사용하면 됨
* service class는 EgovAbstractServiceImpl(또는 AbstractServiceImpl) extends

### 핵심 jar
* service class: org.egovframe.rte.fdl.cmmn-4.2.0.jar
* repository class: org.egovframe.rte.psl.dataaccess-4.2.0.jar -> Spring JDBC는 필요 없음
* 실행환경 경량화 파일(eGovFrame_Lite_Minimum_4.2.0.zip)에 둘 다 들어있다.

### jar 사용 시 주의사항
* gradle은 자비가 없어서 외부 lib를 referenced lib 형태로 사용하면 빌드 시에 사용하지 않는다.
* 따라서 build.gradle에 직접 명기하거나, import를 통해 project and external dependency 로 해야 한다.
* 이는 적용규칙 /WEB-INF/lib에 .jar 를 맞추기 위해서도 필요하다.

### bootJar/bootWar/war
* bootWar/war 설정 방법은 build.gradle에 기타 등등의 별도 설정이 필요하다.
* bootJar는 bootWar/war와 달리 경우는 WEB-INF 폴더가 존재하는 형태가 아니다.

### eGov 문의사항 답변
* @Repository가 Spring JDBC를 사용하는 경우 전자정부 실행 환경을 사용하지 않아도 된다.
* 폴더 적용(/WEB-INF/lib/org.egovframe.rte~)는 반드시 해당 경로에 위치할 필요는 없고, 존재하기만 하면 된다.
* 스프링부트 프로젝트에 전자정부 적용은 결론적으로 @Service만 impl하면 된다.