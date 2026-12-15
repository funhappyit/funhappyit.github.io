---
layout: post
title: "팬 사이트 재고 데이터 무단 수집 막기: 서버 경유, 요청 제한, 방화벽, 복제 흔적"
date: 2026-12-15 11:00:00 +0900
categories: [개발작업]
tags: [Nuxt, Supabase, Vercel, 보안, RLS, 요청제한]
---

팬이 만든 굿즈 재고 사이트에서, 이용자 제보로 쌓은 **매장 재고 현황**을 다른 사람이 통째로 가져가 쓰지 못하게 하려고 12월 14~15일에 한 조치를 정리한다. 서비스 키·토큰 같은 비밀 값은 쓰지 않았고, 코드는 설명용으로 줄여서 다시 썼다.

## 문제 상황

- 프론트(Nuxt)가 브라우저에서 Supabase를 **공개(anon) 키로 직접 호출**해 현황을 읽고 있었다.
- 공개 키는 화면 코드에 들어 있어서 누구나 꺼낼 수 있다. 그 키로 같은 RPC를 호출하면 **전체 현황(500개 넘는 굿즈, 가격, 제보 시각)이 한 번에** 나온다.
- 사이트의 가치가 "이용자가 모은 데이터"라서, 이대로 두면 복제 사이트가 몇 줄짜리 스크립트로 같은 서비스를 만들 수 있다.

## 목표 정하기

완벽한 차단은 없다. 화면에 보이는 정보는 결국 누구나 볼 수 있기 때문이다. 그래서 목표를 이렇게 낮췄다.

1. **쉬운 길을 없앤다.** 공개 키만으로 DB를 직접 읽는 길을 닫는다.
2. **자동 반복 수집을 어렵게 한다.** 요청 제한과 봇 방어를 건다.
3. **퍼 간 흔적을 남긴다.** 복제 여부를 나중에 알아볼 수 있게 한다.

## 1단계: 서버 경유 + DB 권한 회수

### 구조

```
브라우저 ──▶ /api/board (사이트 서버) ──(service role 키)──▶ DB
브라우저 ──✕──────────────────────────────▶ DB (anon 직접 읽기 차단)
```

- 서버는 서비스 키를 **서버 환경변수**에만 두고 읽는다(브라우저에 내려가지 않는다).
- DB 쪽은 두 곳을 막았다.
  - 현황 RPC가 호출자의 역할이 `service_role`일 때만 결과를 돌려준다.
  - 카탈로그 테이블의 공개 읽기 정책에서 해당 매장 줄을 뺐다(관리자만).

```sql
-- 현황 RPC: 서비스 역할이 아니면 아무것도 돌려주지 않는다 (설명용)
create or replace function board_rows(p_store text)
returns setof board_row
language sql stable security definer
as $$
  select * from board_view
  where p_store = 'target'
    and (auth.role() = 'service_role' or is_admin());
$$;

revoke execute on function board_rows(text) from anon;  -- 직접 호출 차단
```

### 서버 API: 메모리 캐시와 요청 제한

```ts
// server/api/board.get.ts (설명용으로 줄임)
const CACHE_MS = 5_000;
const limiter = createLimiter(120, 60_000); // IP당 1분 120회

let cache: { rows: Row[]; at: number } | null = null;
let inflight: Promise<Row[]> | null = null;

async function board(now: number) {
  if (cache && now - cache.at < CACHE_MS) return cache.rows;
  // 동시에 여러 요청이 와도 DB는 한 번만 부른다
  inflight ??= readFromDb()
    .then((rows) => (cache = { rows, at: Date.now() }).rows)
    .finally(() => (inflight = null));
  return inflight;
}

export default defineEventHandler(async (event) => {
  const ip = getRequestIP(event, { xForwardedFor: true }) ?? 'unknown';
  const { allowed, retryAfter } = limiter.check(ip);
  if (!allowed) {
    setResponseHeader(event, 'Retry-After', retryAfter);
    throw createError({ statusCode: 429 });
  }
  setResponseHeader(event, 'Cache-Control', 'public, s-maxage=5, stale-while-revalidate=10');
  return board(Date.now());
});
```

포인트는 세 가지다.

- **inflight 공유**: 캐시가 비는 순간 동시 요청이 몰려도 DB 호출은 한 번이다.
- **오류 숨기기**: DB 오류 내용을 응답에 싣지 않고 502 한 줄로 바꾼다.
- **CDN 캐시**: `s-maxage`로 CDN이 몇 초 쥐고 있게 해서 서버·DB 부하를 줄인다.

## 2단계: Vercel 방화벽

코드 안의 제한은 서버리스 인스턴스마다 따로 센다. 그래서 **엣지에서** 한 번 더 건다.

- **Rate Limit 규칙**: 요청 경로가 해당 API일 때, 같은 IP에 60초에 30회를 넘으면 429. 차단된 요청은 과금되지 않고 통과한 요청만 과금된다(100만 건당 약 0.5달러라 부담이 작다).
- **Bot Protection**: 처음에는 `Log`로 켜서 정상 방문자가 걸리지 않는지 하루쯤 지켜본 뒤 `Challenge`로 올린다. 검색 봇·SNS 미리보기 봇 같은 인증된 봇은 통과한다.
- 규칙은 **저장만으로 적용되지 않는다.** `Review Changes → Publish`까지 해야 켜진다.

## 3단계: 복제 흔적(미끼 항목)과 푸터 문구

속도 제한으로는 "한 번에 전부 가져가기"를 못 막는다. 그래서 퍼 간 사실을 알아내는 장치를 넣었다.

- 서버가 전체 목록을 내보낼 때만 **실제로 없는 굿즈 2개**를 덧붙인다.
- 화면은 받은 뒤 걸러서 보여 주므로 방문자 눈에는 보이지 않는다.
- 다른 사이트에 그 이름이 나오면 우리 데이터를 옮긴 것이다.
- 설계 포인트
  - 상품 번호는 **검사 숫자를 일부러 틀리게** 만들어 실제 상품과 겹칠 수 없게 했다.
  - 걸러내는 표식은 "제보 수가 음수"로 했다. 실제 값은 음수가 될 수 없어서 정상 데이터와 섞이지 않는다.
  - 한 굿즈만 묻는 요청에는 미끼를 붙이지 않는다.
- 푸터에 "현황·제보 데이터의 자동 수집·옮겨 쓰기 금지" 문구를 더했다. 막지는 못해도 항의할 근거가 된다.

(미끼의 실제 이름은 공개하면 의미가 없어서 글에 쓰지 않았다.)

## 겪은 문제

### 1) 되돌리기용 SQL을 실수로 실행

적용 SQL과 롤백 SQL을 둘 다 파일로 만들어 두었는데, 모바일에서 SQL Editor에 올리다가 **롤백 파일을 먼저 실행**했다. 화면은 정상으로 보이는데 보호는 풀려 있는 상태라 한참 헷갈렸다.

- 원인: 파일 이름만 다르고 내용 첫 줄이 비슷했다.
- 대응: 두 파일 모두 **맨 끝 줄에 어떤 파일인지 적는 주석**(예: `-- 끝 (되돌리기)`)을 넣고, 실행 전 에디터 맨 아래 줄로 구분하게 했다. 적용 뒤에는 공개 키로 RPC를 호출해 **0건이 나오는지** 직접 확인한다.
- 교훈: 되돌리기 SQL은 적용 SQL과 **이름과 끝 줄 모두 눈에 띄게** 다르게 만든다.

### 2) 제보 직후 화면이 안 바뀜

서로 다른 2명이 같은 굿즈를 "있음"으로 제보해야 상태가 바뀌는 규칙인데, 두 번째 제보 직후에도 화면은 옛 상태 그대로였다.

- 원인: 제보 후 화면이 "새로 읽기"를 요청해도(주소에 시각을 붙여 CDN을 건너뜀) **서버의 5초 메모리 캐시**가 이전 값을 돌려줬다. 요청 제한과 캐시를 넣으면서 생긴 회귀였다.
- 해결: 시각 파라미터가 붙은 읽기는 메모리 캐시와 진행 중인 읽기를 모두 건너뛰고 DB에서 새로 읽는다. 이 경로도 IP별 제한을 받으므로 남용하기 어렵다.

```ts
async function board(now: number, fresh: boolean) {
  if (fresh) {                     // 제보 직후의 읽기
    const rows = await readFromDb();
    cache = { rows, at: Date.now() };
    return rows;
  }
  // ... 일반 읽기는 기존 캐시 경로
}
```

- 덤으로, 같은 변경에서 제보 창이 다른 매장 데이터까지 서버 경유로 읽고 있던 실수도 찾아 고쳤다(매장별로 읽는 경로를 나눔).

## 적용 순서와 결과

순서가 중요했다.

1. 서버 환경변수에 서비스 키를 넣는다(서버만 읽음).
2. 서버 경유 코드를 배포한다. 키가 없으면 공개 키로 임시 대체해 동작하게 해 두었다.
3. DB에서 권한 회수 SQL을 실행한다. 이걸 먼저 하면 아직 직접 읽는 옛 화면이 깨진다.
4. 공개 키로 RPC와 테이블을 직접 읽어 **0건**인지, 사이트는 정상으로 나오는지 확인한다.
5. 방화벽 규칙과 Bot Protection을 단계적으로 켠다.

결과적으로 공개 키만으로 전체를 읽던 길은 닫혔고, 반복 수집은 429로 막히며, 복제하면 흔적이 남는다.

## 한계와 다음 할 일

- 한 번의 호출로 전체를 받는 것은 속도 제한으로 막지 못한다. Bot Protection을 `Challenge`로 올려 스크립트 요청을 걸러야 한다.
- 화면에 보이는 정보는 저장하거나 캡처하면 막을 수 없다.
- 최근 제보 목록과 굿즈별 제보 내역은 아직 공개 키로 읽힌다. 같은 방식으로 서버 경유로 옮길 후보다.
- 주기적으로 미끼 항목 이름을 검색해 복제 사이트가 있는지 본다.
