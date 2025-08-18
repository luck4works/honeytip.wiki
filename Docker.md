# OLD
## 개요
* 하드웨어 수준(CPU)의 가상화 기능을 BIOS에서 켜야 한다.
* Intel의 경우 'Intel Virtualization Technology' (VMX, VT-X 등의 이름으로도 불림), AMD의 경우 'SVM' 등
* 윈도우에서 도커를 사용하기 위해서는 WSL을 통한 리눅스 기반 환경에서 사용한다.
* 따라서 WSL 활성화 후 Docker Desktop (for Windows) 를 설치한다.
* 윈도우 -> 하이퍼바이저(hyper-v) -> wsl -> docker
* 참고로 윈도우에서 가상화 관련된 기능은 다음과 같다
  + Hyper-V = MS 하이퍼바이저
    - Hyper-V 플랫폼 esxi 느낌
    - Hyper-V 관리도구 vSphere client 느낌
    - vCenter 느낌은 없는 듯
  + Linux용 Windows 하위 시스템 = WSL
  + Windows 샌드박스 = 윈도우 가상머신 느낌
  + Windows 하이퍼바이저 플랫폼 = Oracle VirtualBox, Docker, QEMU 등의 서드 파티가 Hyper-V를 사용할 수 있게 해주는 API 라고 한다
  + 가상 머신 플랫폼 = 가상 머신이 돌아가게 해준다
  + 컨테이너 = 윈도우용 도커 느낌

## WSL

### WSL 사용
* wsl --install 을 통한 자동 설치 제대로 동작하지 않아서 안 하는 것이 좋다.(수동으로 진행해라.)
* https://learn.microsoft.com/ko-kr/windows/wsl/install-manual
* WSL을 활성화 하면 다른 VM 솔루션(Oralcle VirtualBox, VMware) 등이 동작하지 않는다.(현재는 버전이 올라가서 된다고도 하는데 확인은 안되었음)
* 리눅스 배포판이 없어도 Docker Desktop(for Windows)이 동작한다.
* WSL 상에서 docker-desktop 과 docker-desktop-data 두 배포가 동작한다.

### 수동 설치 과정
1. 윈도우 기능 켜기/끄기의 "Linux용 Windows 하위 시스템" 활성화와 같은 동작
```bash
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```
2. 윈도우 기능 켜기/끄기의 "가상 머신 플랫폼" 활성화와 같은 동작
```bash
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
3. WSL 커널 업데이트
* .msi 설치파일을 받아서도 가능하다.
* 명령어로도 가능한데, 기억나지 않는다.(wsl --update??)

## Docker Desktop for Windows
### 설치
* 없음

## Docker on Ubuntu
### 설치
* snap으로 설치된 도커는 systemctl이 아닌 snap으로 서비스를 정지 시켜야 한다.
* snap으로 설치된 도커는 snap remove docker --purge 로 강제 삭제처럼 지워야 한다.
* apt install docker.io로 쉽게 설치 가능하다는 걸 이제야 알았다. snap 만큼 쉽다.
* snap docker는 호환되지 않는게 많아서 apt docker가 나은 것 같다.
* systemctl enable --now docker //시작시 실행되도록
* apt 도커는 /etc/docker/daemon.json 파일에서 "data-root":"경로"를 통해 저장 경로를 변경할 수 있다.
* 스냅 도커는 변경하면 오류 나고 안되더라. 아마 설정이 다른 것으로 보인다.
* podman은 portainer가 안되는 듯 하다.
### Portainer를 활용하자
* 없음
### --expose=포트번호 옵션을 활용하자
* --expose=포트번호 옵션은 호스트에 포트를 노출하지 않고 도커 내부에서만 사용이 가능하다.
* nginx 리버스 프록시 뒷단의 톰캣은 이렇게 설정하자.
### nginx reverse proxy
* 주의! 도커에서 구동되는 nginx의 설정파일은 /etc/nginx/conf.d/default.conf 에 있다.
* 단순 리버스 프록시는 아래와 같이 구성한다.
```bash
server {

    ...

    location /tomcat1 {
      proxy_pass http://도커 내부 IP:도커 내부 포트;
    }

    location /tomcat2 {
      proxy_pass http://도커 내부 IP:도커 내부 포트;
    }

    ...

}
```

## Podman
### 파일 경로 1
* /etc/containers/storage.conf
* docker 보다 설정이 까다롭다.
```
[storage]
driver = "overlay"
graphroot = "/data"
```
### 파일 경로 2
* /usr/share/containers/containers.conf
* 용도를 모르겠다.

### docker compose?
* docker compose - docker 의 관계는 마치 kubernetes - containerd의 관계와 같다.
* 한 대의 머신에 하나의 compose 운영 만을 생각하는 듯이 동작하여, service를 나누면 다른 서비스들과 별도라는 경고가 나온다.

### docker compose + npm
* npm을 사용하기 위해서는 뒷단의 서비스들도 전부 동일한 docker compose network에 연결되어 있어야 함
* npm reverse proxy는 docker compose 내부 ip를 사용하여 동작한다.(중요)
* 도커에 노출된 포트를 사용하는 경우 502 gateway 오류가 발생
* 따라서 뒷단의 서비스들을 docker compose로 운영하는 것이 편리함 -> expose만 하여 사용이 가능할지 확인 필요
* npm은 https일 필요는 없고, 방화벽을 통해 관리 포트는 막고 내부접속으로만 가능하게 하는 것이 좋을듯

# NEW

### 차이점
* docker login: 이미지를 push/pull 할 위치 지정
* docker context: 이미지 빌드/엔진 위치 지정
* docker build -t: 빌드 시 이미지에 태그 지정
* docker tag: 이미 만들어진 이미지에 새 태그 지정

### 주의점
* 이미지 빌드 시에 아키텍처에 주의
* 맥 로컬에서 빌드하는 경우 arm64로 될 것이니 꼭 확인할 것
* arm64로 빌드되는 경우 다음과 같이 amd64로 지정하여 빌드
```
docker buildx build -f docker/Dockerfile.frontend --platform linux/amd64 -t frontend:latest --load .
```
* aws t3.micro로 빌드를 하기에는 너무나 오래 걸리고, 인스턴스가 죽는 것 같다

### docker private registry
* 공식적으로는 도커로만 제공
* 데이터 저장: /var/lib/registry
* 인증 정보: /auth
* 인증은 http basic auth(id/pw)를 제공
* httpd의 bcrypt 암호화 바이너리(htpasswd)를 이용하여 사용자정보 파일을 생성하고 이것을 registry의 볼륨에 연결하는 방식
```cmd
docker run --rm --entrypoint htpasswd httpd:2 -Bbn test 'test' | sudo tee /opt/registry-auth/htpasswd > /dev/null
```
* registry 실행 시에 htpasswd 방식을 설정
```cmd
docker run -d --name registry -p 5000:5000 -v registry:/var/lib/registry -v /opt/registry-auth:/auth:ro -e REGISTRY_AUTH=htpasswd -e REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm"  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd registry:2
```