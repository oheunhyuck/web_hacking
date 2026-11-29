# webhacking.kr old-05 Write-up

> 클라이언트 측 검증 우회 + SQL truncation 을 이용한 admin 가입 문제 · 2026-11-29

## 문제 개요

- **사이트 / 문제**: webhacking.kr — old-05
- **유형**: 클라이언트 측 검증 우회 + 숨겨진 페이지 접근 + 관리자(admin) 가입
- **목표**: 숨겨진 가입 페이지를 찾아 admin 계정으로 가입·인증 → 클리어
- **한 줄 요약**: JS 관문과 `maxlength` 같은 "클라이언트 측 제한은 보안이 아니다"를 체험하는 입문 문제

## 1단계 — 숨겨진 가입 페이지 찾기

첫 화면은 검정 배경에 **Login**과 **Join** 버튼 두 개뿐이다.

- **Login** → `move('login')` → `location.href='mem/login.php'`
- **Join** → `no()` → `alert('Access_Denied')`만 띄우고 **실제 이동 없음** (가짜 버튼)

Join은 막혔지만, Login이 `mem/` 디렉터리를 쓰는 걸 소스에서 확인할 수 있다. 가입 페이지도 같은 폴더에 있다고 추측해 `mem/join.php`로 **직접 접근**한다.

## 2단계 — join.php 난독화 해제

`join.php`는 `l`과 `I`의 반복 개수로 글자를 치환한 난독화 JS다 (`l`=a, `ll`=b, … / `I`=1, `II`=2 … / `li`="."). 복원하면 두 개의 관문이 드러난다.

```javascript
if (document.cookie.indexOf("oldzombie") == -1) { alert('bye'); throw "stop"; }
if (document.URL.indexOf("mode=1") == -1) { alert('access_denied'); throw "stop"; }
else {
  // id / pw 가입 폼을 document.write로 출력 (method=post action=join.php)
}
```

- **관문 1** — `document.cookie`에 `oldzombie`가 없으면 → `bye` 후 중단
- **관문 2** — `document.URL`에 `mode=1`이 없으면 → `access_denied` 후 중단

둘 다 통과해야 비로소 **id / pw 가입 폼**(POST, `action=join.php`)이 화면에 뿌린다. 참고로 `oldzombie`는 webhacking.kr 제작자 닉네임이다.

## 3단계 — 두 관문 통과

두 검사 모두 브라우저에서 도는 문자열 비교라 쉽게 충족된다.

- **쿠키**: 콘솔에서 `document.cookie = "oldzombie=1"` (또는 DevTools → Application → Cookies에서 직접 추가)
- **URL**: `mem/join.php?mode=1` 로 접근

→ `oldzombie` 쿠키 + `mode=1` 조합이면 가입 폼이 화면에 뜬다.

## 4단계 — maxlength 우회 & admin 가입

가입 폼의 id 칸은 `maxlength=20`으로 묶여 있지만 이건 **클라이언트 측 제한**이라 서버는 강제하지 않는다. admin은 이미 존재해 평범하게는 가입할 수 없으므로, 길이 제한을 우회해 **admin과 동일하게 취급되는 계정**을 만든다.

**maxlength 우회 (아무거나)**

- DevTools → Elements에서 `maxlength` 속성 삭제/수정
- 콘솔에서 값 직접 주입: `document.getElementsByName('id')[0].value = ...` (JS로 넣은 값은 maxlength 무시)
- `fetch` / 프록시로 POST 바디 직접 전송

**admin 만들기**

- id에 `admin` + 공백 여러 개 + 끝에 비공백 문자(예: `x`)를 넣어 제출 — `admin               x` (maxlength 우회로 긴 문자열 전송)
- 중복 체크는 **SQL에서** 수행 — `WHERE id='admin               x'`는 끝의 `x` 때문에 기존 `admin`과 **다른 문자열**이라 통과 (단순히 뒤 공백만이면 MySQL이 `admin`과 같다고 봐 막힘)
- INSERT 시 컬럼 길이 초과분이 **잘려(truncation)** 끝의 `x`가 날아가고 `admin`(+공백)으로 저장됨
- 로그인/판별 `WHERE id='admin'`이 그 잘린 저장값을 찾아냄 (뒤 공백 무시) → **admin 권한 획득 → 클리어**

## 핵심 개념 · 교훈

- **클라이언트 측 검증은 보안이 아니다** — JS 관문(쿠키·URL)과 `maxlength` 모두 브라우저 안에서만 작동하며 손쉽게 우회된다.
- **MySQL 문자열 비교의 비대칭** — `=` 비교는 **뒤 공백은 무시**(`'admin'='admin '`)하지만 **앞 공백은 구분**(`'admin'≠' admin'`)한다. 그래서 admin 행세엔 뒤 공백만 유효하다.
- **저장은 구분, 비교는 동일** — `VARCHAR`는 뒤 공백을 보존해 저장값은 바이트 단위로 다르지만, `=` 비교에서는 같게 취급된다. 이 괴리가 트릭의 핵심.
- **SQL 길이 잘림(truncation)** — 컬럼 길이를 넘기면 초과분이 잘려 의도한 값(admin)으로 저장될 수 있다.
- **진짜 검증은 서버/DB에서** — 길이·중복·권한은 서버에서 일관된 방식으로 검사해야 하고, UNIQUE 제약과 Prepared Statement로 방어해야 한다.
