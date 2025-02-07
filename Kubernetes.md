# 테스트 환경
* kubernetes v1.32
* AWS EC2 t2.medium (control plane)
* AWS EC2 t2.micro (node) x2 -> node는 1cpu 1gb도 가능
* AMI Ubuntu 22.04 LTS
* Container Runtime containerd
* CNI WeaveNet

# 미리 설정하면 좋은 것
* root 계정으로 진행
* swap 끄기(AWS 우분투에서는 기본적으로 꺼져있음)
```linux
#swap 임시 비활성화
sudo swapoff -a 

#swap 영구 비활성화
sudo sed -i '/swap/s/^/#/' /etc/fstab

#메모리 상태 확인
sudo free -m

#swap 메모리 상태 확인, 출력값이 없으면 swap 메모리 비활성화 상태
sudo swapon -s
```
* 방화벽 끄기
```linux
# ufw를 사용하는 경우
sudo systemctl disable --now ufw
```
* AWS 보안그룹 모두 허용
* 각 머신 별 hostname 변경(호스트 네임 변경 시 노드를 다시 등록해야 함, control plane 포함)
```linux
sudo hostnamectl set-hostname <변경할 호스트명>
```
* 각 머신 업데이트

# 컨테이너 런타임 설정(모두)
```linux
sudo apt-get update

# 설치
sudo apt-get install containerd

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

# 쿠버네티스 패키지 설치(모두)
* 버전 변경에 따라 바뀌니 공식 사이트의 최신 지침을 따를 것 
```linux
sudo apt-get update

# 필요 패키지 설치
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 쿠버네티스 공개 사인 키 다운로드
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# 쿠버네티스 apt 레파지토리 추가
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# 업데이트 및 쿠버네티스 도구 설치
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# kublet 서비스 실행 설정
sudo systemctl enable --now kubelet
```

# control plane 설정(컨트롤)
* 초기화
```linux
kubeadm init
```
* 초기화 후 다른 사용자가 쿠버네티스를 사용할 수 있도록 설정
```linux
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
* root로 하는 경우(별도의 설정이 없다면 로그인 할 때마다 실행 필요)
```linux
export KUBECONFIG=/etc/kubernetes/admin.conf
```
* 위 설정을 node에 하는 경우에 node에서도 kubectl 실행 가능

# 노드 -> 컨트롤 조인(노드)
* 팁: 컨트롤에서 kubeadm init 결과 나오는 명령어(특히 private IP) 그대로 입력해야 조인됨
```linux
kubeadm join <control-plane-host>:<control-plane-port> --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```
* 토큰/해쉬를 잃어버린 경우
```linux
# 토큰
kubeadm token list

# 해쉬
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'
```

# CNI 설정(컨트롤)
* cni addon provider 및 버전에 따라 경로는 변경 될 수 있으니 최신 버전을 확인할 것
```linux
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
```

# 배포
* 설정이 쉬운 방법: Node Port(각 노드에 직접 접근하도록 포트 설정)
* nginx deployment.yaml 예시
```linux
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
* nginx service.yaml 예시
```linux
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    # selector 작성 시 주의
    # 아래와 같이 작성하면 제대로 외부와 제대로 연결되지 않음
    # app: nginx 와 같이 작성해야 동작
    app.kubernetes.io/name: nginx
  ports:
    - port: 80
      # By default and for convenience, the `targetPort` is set to
      # the same value as the `port` field.
      targetPort: 80
      # Optional field
      # By default and for convenience, the Kubernetes control plane
      # will allocate a port from a range (default: 30000-32767)
      nodePort: 30007
```
* 적용하기
```linux
kubectl apply -f <deployment/service.yaml>
```
* yaml 대신 kubectl expose 명령어를 사용하여 서비스 생성도 가능
* endpoint 접근하기
```linux
# 브라우저에서
<node IP>:<node port>
```
# 도움이 되는 명령어
* 저널 컨트롤를 통한 kubelet log 확인
```linux
journalctl -u kubelet -f
```
* 쿠버네티스 구성요소 상태 확인
```linux
kubectl get <pod/node/deployment/relicaset/service> -o wide
```
* control plane 구성요소 상태 확인
```linux
kubectl get componentstatuses
```
* 실시간 모니터링
```linux
watch -n 0.5 kubectl get pods -o wide
```


# 오류 처리
* ipv4 forward 관련
```linux
sudo nano /etc/sysctl.conf
net.ipv4.ip_forward = 1
sudo sysctl -p
```