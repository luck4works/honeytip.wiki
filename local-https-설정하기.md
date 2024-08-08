### 테스트 환경 구성
* nginx : reverse proxy 및 http > https 리다이렉트, SSL 설정
[https://nginx.org/](https://nginx.org/)
* tomcat : WAS 역할, 기본 설정 유지(http 8080 기본값)
[https://tomcat.apache.org/download-90.cgi](https://tomcat.apache.org/download-90.cgi)
* mkcert : localhost용 ssl인증서 생성
[https://github.com/FiloSottile/mkcert/releases](https://github.com/FiloSottile/mkcert/releases)
* 참고로 letsencrypt는 certbot으로 한다.

### SSL 인증서 생성
```
$ mkcert -install // 루트 인증서 생성(보관 잘 할것)
$ mkcert -CAROOT // 루트 인증서 경로 확인
$ mkcert -pkcs12 "내가 추가하고 싶은 도메인명" localhost 127.0.0.1 ::1 // localhost 인증서 생성, pem도 되고 pkcs12도 됨
// .pem, key.pem 2가지 파일이 생성됨
```

### nginx 설정
```
# HTTP to HTTPS redirect
server {
    listen       80;
    server_name  localhost;
    return 301 https://localhost$request_uri;
}

# HTTPS 설정 및 tomcat redirect
server {
    listen       443 ssl;
    server_name  localhost;

    ssl_certificate      C:\cert\hostCA.pem;
    ssl_certificate_key  C:\cert\hostCA-key.pem;

    location / {
        proxy_pass http://localhost:8080/;
    }
}
```

### cors 대비 설정
```php
location ~* ^/boot/(.*) {
    # 필터링
    if ($args ~* "referenceValue") { return 500; }

    # url 변경
    rewrite ^/boot/(.*) /geoserver/$1 break;

    # 변경 후 bypass
    proxy_pass http://121.135.104.61:30003;
}
```