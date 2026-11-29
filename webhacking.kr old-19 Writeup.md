# webhacking.kr old-19 Writeup

Nov 29, 2026 · @은혁

**유형** · Cookie 기반 인증 우회 (취약한 쿠키 설계)

**목표** · admin으로 로그인

**최종 답** · admin `userid` 쿠키 위조 → 로그인 성공

## 1. 문제 상황

- `id`를 입력받는 로그인 폼 하나
- 아무 id로나 로그인하면 서버가 `userid` 쿠키(base64 문자열)를 발급
- `id` 입력에서 `'`, 공백, `-`가 사라지는 것처럼 보여 SQL Injection을 유도

## 2. 취약점 파악 (블랙박스 역추론)

서버 소스는 볼 수 없으므로, 입력(id)과 발급된 쿠키(userid)를 관찰해 내부 동작을 추론한다.

- id `2-1`로 로그인 → `userid` 쿠키 획득
- base64 디코드 → 96자리 16진수
- 96 = 32 × 3 → MD5 해시 3개가 이어붙은 형태

→ 결론: 쿠키는 **id의 각 글자를 MD5한 뒤 이어붙여 base64 인코딩**한 값이며 검증용 비밀값이 없다. `'`·공백·`-` 필터와 `2-1`→`21` 출력은 쿼리와 무관한 화면 sanitize, 즉 SQLi는 함정이었다.

## 3. 핵심 원리

### 3-1. 쿠키 구조 복원

96 hex를 32자리씩 끊어 각각 MD5 역추적:

| 조각 | 값 | 정체 |
| --- | --- | --- |
| 1 | c81e728d… | md5('2') |
| 2 | 336d5ebc… | md5('-') |
| 3 | c4ca4238… | md5('1') |

로그인 id `2-1`의 각 글자와 일치 → 공식 확정:

```
userid = base64( md5(글자1) + md5(글자2) + ... )
```

### 3-2. 왜 위조가 가능한가

- 쿠키는 사용자 손(브라우저)에 있어 조작이 자유롭다
- 생성에 **서버만 아는 비밀값(secret)이 없다** → 공식만 알면 누구나 임의 계정 쿠키를 재현
- base64 = 인코딩(보안 0), md5 = 비밀 없는 해시 → 둘 다 암호화가 아니다

### 3-3. 함정(red herring) 분리

- `'`·공백·`-`(`2-1`→`21`) 필터는 SQLi를 파게 만드는 미끼
- `2-1`이 `21`로 보인 건 화면 출력 sanitize일 뿐, 쿠키엔 md5('-')가 그대로 들어가 백엔드는 `-`를 수신했음이 확인됨

## 4. 단계별 과정

1. 아무 id로 로그인 → `userid` 쿠키 확보
2. base64 디코드 → 96 hex 확인 (= MD5 3개)
3. 각 32자리 MD5 역추적 → 스킴 확정
4. `admin` = a, d, m, i, n 각 글자 MD5
5. 이어붙여 base64 → admin 쿠키
6. 개발자도구 → Application → Cookies에서 `userid` 교체 → 새로고침 → admin 로그인 (끝의 `==`가 문제되면 `%3D%3D`)

글자별 MD5:

| 글자 | md5 |
| --- | --- |
| a | 0cc175b9c0f1b6a831c399e269772661 |
| d | 8277e0910d750195b448797616e091ad |
| m | 6f8f57715090da2632453988d9a1501b |
| i | 865c0c0b4ab0e063e5caa3387c1a8741 |
| n | 7b8b965ad4bca0e41ab51de7b31363a1 |

최종 admin 쿠키:

`MGNjMTc1YjljMGYxYjZhODMxYzM5OWUyNjk3NzI2NjE4Mjc3ZTA5MTBkNzUwMTk1YjQ0ODc5NzYxNmUwOTFhZDZmOGY1NzcxNTA5MGRhMjYzMjQ1Mzk4OGQ5YTE1MDFiODY1YzBjMGI0YWIwZTA2M2U1Y2FhMzM4N2MxYTg3NDE3YjhiOTY1YWQ0YmNhMGU0MWFiNTFkZTdiMzEzNjNhMQ==`

## 5. 반복/핵심 패턴 요약

| 질문 | 방법 |
| --- | --- |
| 쿠키 내용 | base64 디코드 |
| 한 글자 해시 | md5(char) |
| 전체 쿠키 | base64(모든 글자 md5 이어붙임) |
| 임의 계정 위조 | 그 이름으로 공식 재계산 |

## 6. 자동화 흐름 (Python)

```
python3 -c "import hashlib,base64;print(base64.b64encode(''.join(hashlib.md5(c.encode()).hexdigest() for c in 'admin').encode()).decode())"
```

1. target = 위조할 id (admin)
2. 각 글자 md5 hexdigest 이어붙이기
3. base64 인코딩
4. `userid` 쿠키에 세팅 후 요청

## 7. 방어

- **쿠키에 서버 비밀값으로 서명(HMAC)** → 사용자가 재현 불가 (JWT 방식)
- 또는 **서버 세션**: 쿠키엔 추측 불가능한 랜덤 세션 ID만, 권한 정보는 서버에 저장
- base64/md5는 인증 수단이 아님을 인지
- 쿠키·헤더 포함 모든 사용자 입력은 신뢰 불가 입력으로 취급
