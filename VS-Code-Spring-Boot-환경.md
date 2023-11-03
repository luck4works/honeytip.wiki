## 최소 설치할 것

### VS Code 관련
* VS Code
* Extension
  + Spring Boot Extension Pack
  + Extension Pack for Java
  + Gradle for Java
  + Lombok Annotations Support for VS Code
* 설정(settings.json)
  + "java.jdt.ls.java.home": "java home 경로",
  + "java.import.gradle.user.home": "gradle repository 경로",
### 기타
* Git for Windows (VS Code의 기본 형상관리 사용을 위해)
* Java JDK 17 권장(Spring Boot Laguage Support Server 동작을 위해)

## 알아둘 것

### git 계정 관련
* git 계정관리는 Git for Windows에서 담당한다.
* 이 계정정보는 Windows 자격증명에 저장되기 때문에 변경하려면 이를 삭제해야 한다.

### 정말 킹왕짱인 것
* VS Code는 무려 자동으로 Q클래스에 대한 Annotation Processing을 해 준다
* 마치 Lombok이 동작하는 것 처럼 엔티티를 수정하면 자동으로 Q클래스에 반영이 된다.
