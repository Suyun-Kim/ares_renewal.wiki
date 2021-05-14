# CentOS 8에서 Redis 설치
## Redis 다운로드 및 설치
```
yum install -y @redis
```

## Redis 부팅시 자동 생활 등록
```
systemctl enable --now redis
```

## Redis 포트 LISTEN 확인
```
ss -tunelp | grep 6379
```
  