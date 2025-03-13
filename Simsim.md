### 라즈베리파이 4b로 만드는 간단 사이트

```debian
sudo docker run --name nginx -d -p 80:80 -p 443:443 nginx
sudo docker exec -it nginx /bin/bash
apt update
# python3-certbot-nginx 설치 안하면 플러그인 없다고 오류남
apt install certbot python3-certbot-nginx
```

* 미리 nginx 설정의 server_name을 지정한 경우
```debian
certbot --nginx -d subdomain.duckdns.org
```

* 미리 nginx 설정의 server_name을 지정하지 않아 오류가 발생한 경우
```debian
# /etc/nginx/conf.d/default.conf에 직접 server_name 수정
# nginx 기본 이미지에는 아무것도 없어서(심지어 vi도) nano 설치 후 편집
nginx -s reload
certbot install --cert-name subdomain.duckdns.org
```

* letsencrypt 인증서 자동 갱신
```debian
certbot renew --dry-run
```

* 재시작
```debian
# 이후 /etc/nginx/conf.d/default.conf 내용 확인
# 도커 이미지에서는 systemctl restart nginx 불가
nginx -s reload
```

* duckdns ddns설정
```debian
sudo docker run -d \
  --name=duckdns \
  -e SUBDOMAINS=subdomain \
  -e TOKEN=토큰 \
  --restart unless-stopped \
  lscr.io/linuxserver/duckdns:latest
```

* 확인
```debian
sudo docker logs
```