### WSL 사용
* wsl --install 을 통한 자동 설치 제대로 동작하지 않아서 안하는 것이 좋다.(수동으로 진행해라.)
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