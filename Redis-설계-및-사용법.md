## 💽Redis 설계
현재 **총 3개의 Redis 데이터베이스**를 사용하고 있어요.

| 순서 | {키, 값} | 사용 목적 |
|---|---|---|
| 0 | {"Authcode " + email, 인증코드} | 이메일 인증을 위한 인증코드 저장 |
| 1 | {email, refreshToken} | 토큰 재발급 시, 토큰 유효성 검사 |
| 2 | {accessToken, "BlackList"} | 로그아웃된 accessToken 사용 방지 |

<br/>

## Redis 명령어
### Redis Cli 접속
```bash
# redis-cli -n 데이터베이스 번호
redis-cli -n 0 
redis-cli -n 1
redis-cli -n 2
```

### 데이터베이스에 저장된 Key들 조회
```redis
KEYS *
```

### Key의 Value 조회
MGET을 통해 여러 키의 Value들을 한 번에 가져올 수 있어요.
```redis
GET key
MGET key1, key2, ...
```

## 유용한 정보
그 밖의 명령어는 공식 문서를 통해 빠르게 학습이 가능해요!

[Redis 명령어 공식 문서](https://redis.io/docs/latest/commands/)