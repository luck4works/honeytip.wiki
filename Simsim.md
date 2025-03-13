### 라즈베리파이 4b로 만드는 간단 사이트
```debian
sudo docker run --name nginx -d -p 80:80 -p 443:443 nginx
sudo docker exec -it nginx /bin/bash
apt update
apt install certbot python3-certbot-nginx
# python3-certbot-nginx 설치 안하면 플러그인 없다고 오류남
certbot --nginx -d mylittlepai.duckdns.org

# 오류가 나는 경우: 미리 nginx 설정의 server_name을 지정하지 않은 경우
# /etc/nginx/conf.d/default.conf 직접 수정
# nginx 기본 이미지에는 아무것도 없어서(심지어 vi도) nano 설치 후 편집
nginx -s reload
certbot install --cert-name subdomain.duckdns.org

certbot renew --dry-run
# 이후 /etc/nginx/conf.d/default.conf 내용 확인
# 도커 이미지서는 systemctl restart nginx 불가
nginx -s reload
```