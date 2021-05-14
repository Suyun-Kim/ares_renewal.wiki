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

## Port Bind 설정 추가
```
vi /etc/redis.conf
bind 127.0.0.1 부분 주석 해제 및 필요에 의해 아이피 추가
```

## Redis 재시작
```
systemctl restart redis
```

## Redis 실행 상태 확인
```
systemctl status redis
```

## Redis 정보 확인
```
reids-cli
127.0.0.1:6379> INFO
```

  