# 외부 -> public subnet -> private subnet ssh 접속
* private subnet으로의 inbound 개념
* 일반적으로 bastion host 방식 사용
* private subnet 내 ec2 생성 시 반드시 키 페어(.pem)를 선택
* bastion host에서 접속 시 해당 키 페어를 사용하여 private subnet에 접속
```linux
ssh -i <해당 키 페어> <사용자>@<private subnet의 private ip>

# 또는 .pem을 ~/.ssh/id_rsa 등 기본 ssh private key 파일로 변경 후
ssh <사용자>@<private subnet의 private ip>
```
# private subnet -> public subnet -> 외부 리소스 접근
* db의 업데이트 등 private subnet에서 외부 리소스에 접근이 필요할 때
* private subnet에서 outbound 개념
* NAT gateway(신식) 또는 NAT instance(구식) -> 둘 다 비용 발생, gateway가 비싸고, eip도 사용함
* public subnet에 nat gw 생성 -> private subnet의 gw 연결 및 라우팅 테이블 수정(0.0.0.0/0 -> gw) 
* 무조껀 0.0.0.0/0만 되는듯

# API Gateway
* 는 VPC 외부에 있을걸?
* http uri 연결로 private subnet이 되는지? elb 만들고, vpc link를 통해서?
* vpc 리소스 접근인지?