# 테스트 환경
* kubernetes v1.32
* AWS EC2 t2.medium (control plane)
* AWS EC2 t2.small (node) x2 -> 가능한지 다시 확인 필요
* AMI Ubuntu 22.04 LTS
* Container Runtime containerd
* CNI WeaveNet

# 미리 설정하면 좋은 것
* root 계정으로 진행
* swap 끄기
* 방화벽 끄기
* AWS 보안그룹 모두 허용
* 각 머신 별 hostname 변경(호스트 네임 변경 시 노드를 다시 등록해야 함, control plane 포함)
* 각 머신 업데이트

# 컨테이너 런타임 설정(모든 머신)
```linux
# containerd 구성 파일 생성
sudo mkdir -p /etc/containerd

#containerd 기본 설정값으로 config.toml 생성
sudo containerd config default | sudo tee /etc/containerd/config.toml

#config.toml 파일 수정
vi /etc/containerd/config.toml

# cgroup driver(v2) 사용하기 설정
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true

# 수정사항 적용 및 재실행
sudo systemctl restart containerd
```

# 쿠버네티스 패키지 설치(모든 머신)
* 공식 사이트의 지침을 따름

# control plane 초기화(컨트롤)
* kubeadm init

# 노드 -> 컨트롤 조인
* 팁: 컨트롤에서 kubeadm init 결과 나오는 명령어(특히 private IP) 그대로 입력해야 조인됨
```linux
kubeadm join dasfiosdjaf
```

# CNI 설정(컨트롤만?)
* kubeadm init 후 환경설정 적용 후 -> kubectl 사용 가능
* 경로는 변경 될 수 있으니 최신버전을 확인할 것
```linux
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
```

# 배포
* 설정이 쉬운 방법: Node Port(각 노드에 직접 접근하도록 포트 설정)
* deployment.yaml
* service.yaml

# 도움이 되는 명령어
* 저널 컨트롤를 통한 kubelet log 확인
```linux
journalctl -u kubelet -f
```

# 오류 처리
* ipv4 forward 관련
```linux
sudo nano /etc/sysctl.conf
net.ipv4.ip_forward = 1
sudo sysctl -p
```