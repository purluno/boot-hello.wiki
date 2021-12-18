# HTTPS 프록시 구축하기

## 1. nginx 컴파일 및 설치

### 1.1. 소스코드 다운로드

```bash
mkdir -p ~/tmp
cd ~/tmp
wget https://nginx.org/download/nginx-1.20.2.tar.gz
wget https://jaist.dl.sourceforge.net/project/pcre/pcre/8.45/pcre-8.45.tar.gz
```

### 1.2. 소스코드 압축 풀기

```bash
mkdir -p ~/src
cd ~/src
tar -xzvf ~/tmp/nginx-1.20.2.tar.gz
tar -xzvf ~/tmp/pcre-8.45.tar.gz
```

### 1.3. 컴파일 도구 및 의존 라이브러리 설치

```bash
cd ~/src/nginx-1.20.2
sudo yum install -y gcc gcc-c++ openssl-devel zlib-devel
```

### 1.4. 빌드 및 설치

```bash
./configure \
  --prefix=$HOME/apps/nginx-1.20.2 \
  --with-http_ssl_module \
  --with-pcre=../pcre-8.45
make
mkdir -p ~/apps
make install
```

### 1.5. 실행 준비

```bash
cd ~/apps
ln -sfn nginx-1.20.2 nginx
cd nginx
rmdir logs
mkdir -p ~/logs/nginx
ln -sfn ~/logs/nginx logs
cd sbin
sudo setcap cap_net_bind_service+epi nginx
```

### 1.6. PATH 경로에 추가

```
mkdir -p ~/bin
ln -sfn ~/apps/nginx/sbin/nginx ~/bin/
```

## 2. nginx.conf 작성

`$HOME/apps/nginx/conf/nginx.conf`를 작성한다.

아래 내용 중 `$HOME`은 실제 경로로 치환할 것.

```
# vim: set sw=4 sta et ai:

worker_processes  1;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;

    server {
        listen       443 ssl;
        server_name  localhost;

        ssl_certificate      $HOME/etc/cert.pem;
        ssl_certificate_key  $HOME/etc/cert.pem;

        ssl_session_cache    shared:SSL:1m;
        ssl_session_timeout  5m;

        ssl_ciphers  HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers  on;

        location / {
            proxy_pass   http://127.0.0.1:8080;
        }
    }
}
```

## 3. 사설 서버인증서 만들기

[minica](https://github.com/jsha/minica)를 이용한 서버인증서 만들기

### 3.1. Go 설치

```bash
cd ~/tmp
wget https://go.dev/dl/go1.17.5.linux-amd64.tar.gz
cd ~/apps
tar -xzvf ~/tmp/go1.17.5.linux-amd64.tar.gz
mv go go-1.17.5
ln -sfn go-1.17.5 go
```

### 3.2. Go: PATH 경로에 추가

```bash
mkdir -p ~/bin
ln -sfn ~/apps/go/bin/* ~/bin/
```

### 3.3. minica 설치

```bash
go install github.com/jsha/minica@latest
```

### 3.4. minica: PATH 경로에 추가

`.profile` 또는 `.bash_profile`에 다음 구문 추가

```bash
export PATH=$PATH:$HOME/go/bin
```

### 3.5. 서버인증서 및 비밀키 생성

```bash
mkdir -p ~/etc/minica
cd ~/etc/minica
minica -domains 'some.example.com'
```

### 3.6. nginx용 인증서-비밀키 병합

```bash
cd ~/etc
cat minica/some.example.com/cert.pem minica/minica.pem minica/some.example.com/key.pem > cert.pem
```

## 4. nginx 설정 테스트 및 실행

설정 테스트:
```bash
$ nginx -t
nginx: the configuration file /.../apps/nginx-1.20.2/conf/nginx.conf syntax is ok
nginx: configuration file /.../apps/nginx-1.20.2/conf/nginx.conf test is successful
$
```

실행:
```bash
$ nginx
$ ps -ef | grep nginx
user  22055     1  0 08:37 ?        00:00:00 nginx: master process nginx
user  22056 22055  0 08:37 ?        00:00:00 nginx: worker process
$
```

## 5. 동작 테스트

```bash
$ curl -k https://some.example.com/hello
{"hello":"world"}
```
