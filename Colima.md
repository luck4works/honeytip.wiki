### 채찍피티랑 싸워서 알아낸 brew로 colima 사용하기

1. docker cli 설치
```
brew install docker
```

2. docker build는 곧 죽는다 buildx 써라 라고 함
```
brew install docker-buildx
```
(빌드킷만 따로 설치할 수도 있는데, 명령어 같은것도 별도이다)

3. docker-cli-plugin 설정에 buildx를 심볼릭 링크 연결
```
mkdir -p ~/.docker/cli-plugins
ln -sfn /opt/homebrew/opt/docker-buildx/bin/docker-buildx ~/.docker/cli-plugins/docker-buildx
```

4. colima 시작, 다른 옵션은 기본값이 좋아서 그대로 둠(buildxkit enable 등은 이미 되어있다)
```
colima start --cpu 4 --memory 8 --disk 50 --vm-type=vz
```

### 기타
* 맥에서 brew로 Colima 사용 시 위와 같이 하나씩 다 설정해줘야 된다
* 올인원 moby 있다는데 2025년에 퇴출(?)됨
* 상태 확인 등은 colima status 또는 ~/.colima/default/colima.yaml 파일 참조
* docker buildx ls 해보면 colima 와 함께 default error가 있는데 이건 무시(오리지널 도커 데몬에 붙는거기 때문)
* 귀찮기 때문에 SW단속 문제가 없다면 그냥 docker desktop -> orbstack 쓰는 것을 추천
* 그닥 가벼운거 같지도 않다
* 그래서 apple container는 언제 정식 출시됨?
