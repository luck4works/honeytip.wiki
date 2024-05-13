# Spring Boot 환경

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
* Git for Windows (VS Code의 기본 형상관리 사용을 위해) -> eclipse에 비해 이건 불편함
* Java JDK 17 권장(Spring Boot Laguage Support Server 동작을 위해)

## 알아둘 것
### git 계정 관련
* git 계정 관리는 Git for Windows에서 담당한다.
* 이 계정 정보는 Windows 자격증명에 저장되기 때문에 변경하려면 이를 삭제해야 한다.
### VS Code의 놀라운 점
* VS Code는 무려 자동으로 Q클래스에 대한 Annotation Processing을 해 준다
* 마치 Lombok이 동작하는 것처럼 entity를 수정하면 자동으로 Q class에 반영이 된다.

# Dev Container(도커) 환경

## ssh 연결
* vs code는 모든 원격 연결을 ssh로 처리하는 것으로 보임
* extension은 dev containers랑 remote - ssh 만 설치하면 되는 듯 한데 그냥 remote development를 설치 하였다.
* 연결 시 계속 password 를 묻는 현상이 발생하여 일반적으로 제시되는 .vscode-server 폴더를 지워봤지만 소용이 없다.
* 그래서 그냥 서버-vscode 간 key파일을 생성해서 쓰는 것이 편하다.
* 윈도우 cmd에서 아래 명령어를 실행하여 public/private key pair 생성
```shell
ssh-keygen -t rsa
```
* 그러면 일반적으로 c:\사용자\.ssh 폴더에 keypair 파일이 생성된 것으로 나옴
* 생성된 파일 중 id_rsa.pub 파일의 내용을 복사하여 원격지 사용자 홈폴더의 .ssh 아래 authorized_keys 파일 안에 추가한다.(없으면 만든다)
* 로컬 c:\사용자\.ssh\config 의 연결 정보에 아래와 같이 추가한다.(여기가 vs code의 ssh 설정 폴더인듯 하다)
```shell
Host displayed name
  HostName 아이피
  Port 포드
  User 계정
  IdentityFile C:\사용자\.ssh\id_rsa //이건 로컬의 private 키파일 경로이다.
```
* root로만 된다...
