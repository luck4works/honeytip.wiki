# 테스트 환경
* AWS EC2 t2.medium (control plane)
* AWS EC2 t2.small (node) x2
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
# 쿠버네티스 패키지 설치(모든 머신)
# CNI 설정(컨트롤만?)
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