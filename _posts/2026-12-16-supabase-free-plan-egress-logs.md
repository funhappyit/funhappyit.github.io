---
layout: post
title: "Supabase 무료 요금제에 맞추기: 로그와 전송량을 줄인 하루"
date: 2026-12-16 21:00:00 +0900
categories: [사이드프로젝트, tobeol-ledger]
tags: [Supabase, Vercel, Nuxt, Nitro, 캐시, Egress, 로그, 웹푸시, 사이드프로젝트]
---

팬이 만든 굿즈 정보 사이트(Nuxt + Supabase + Vercel)를 운영 중이다. 유료 요금제 비용이 부담돼 무료 요금제로 내릴 수 있는지 따져 보고, 사용량을 줄이는 작업을 했다. **줄인 효과는 아직 다 측정하지 못했다.** 무엇을 왜 바꿨는지 먼저 남긴다.

---

## 문제 상황

DB 크기, 저장공간, 가입자 수는 무료 한도 안이었다. 문제는 다음 셋이었다.

| 항목 | 일주일 남짓 누적 | 무료 한도(한 달) |
|---|---|---|
| Log Ingestion | 약 3.1GB | 1GB |
| Egress | 약 7.6GB | 5GB |
| Cached Egress | 약 6.7GB | 5GB |

로그 화면에서 1시간에 API Gateway 로그가 약 17,500건이었다. 로그 설정은 모두 기본값이라 끌 것이 없었다. **요청 수 자체를 줄여야 했다.**

## 원인

- 브라우저가 DB를 **직접** 부르는 조회가 많았다. 접속자 수만큼 요청과 로그가 생긴다.
- 1분마다 자동 갱신하는 화면이 부가 정보까지 매번 다시 읽었다.
- 저장소의 사진을 짧은 캐시(1시간)로 직접 내려받았다.
- 방문 기록을 화면을 옮길 때마다 보냈다.

## 해결 방법

### 1. 공개 조회는 서버가 저장해 두고 내준다

모두에게 같은 값은 서버가 잠깐 저장해 두고, 앞단(CDN)에도 짧게 저장시킨다. 동시에 여러 요청이 와도 DB는 한 번만 부른다.

```ts
function cached<T>(ttlMs: number, load: () => Promise<T>) {
  let value: { data: T; at: number } | null = null;
  let inflight: Promise<T> | null = null;

  return async (): Promise<T> => {
    if (value && Date.now() - value.at < ttlMs) return value.data;
    inflight ??= load()
      .then((data) => {
        value = { data, at: Date.now() };
        return data;
      })
      .finally(() => {
        inflight = null;
      });
    return inflight;
  };
}
```

로그인한 사람마다 다른 값은 이렇게 저장하면 안 된다. 남의 정보가 섞여 나갈 수 있으므로 **누구에게나 같은 조회만** 옮겼다.

### 2. 늘어난 지연은 "바꾼 사람"에게만 없앤다

저장 시간을 3분으로 늘리면 문제가 하나 생긴다. 제보한 사람의 화면에는 반영됐다가, 다음 자동 갱신 때 **예전 값으로 되돌아가 보인다.** 그래서 방금 값을 바꾼 탭은 한동안 저장해 둔 값을 건너뛰게 했다.

```ts
const RECENT_MS = 5 * 60_000; // 서버·CDN 저장 시간보다 길게

function shouldReadFresh(changedAt: number | null, now: number): boolean {
  return changedAt !== null && changedAt <= now && now - changedAt < RECENT_MS;
}
```

- 다른 사람: 몇 분 늦게 보인다.
- 바꾼 본인: 바로 보이고 새로고침해도 유지된다.

### 3. 사진은 우리 주소에서 긴 캐시로

파일 이름이 바뀌지 않는 사진은 서버 경로를 거쳐 1년짜리 캐시 헤더를 붙였다. 앞단에 저장되면 원본 저장소까지 가지 않는다.

```http
Cache-Control: public, max-age=31536000, immutable
```

내용이 바뀌면 파일 이름도 바뀌는 경우에만 쓸 수 있다.

### 4. 방문 기록은 방문자 수만

조회 수, 화면별, 시간별 통계를 포기하고 **하루 방문자 수만** 남겼다. 브라우저는 하루에 한 번만 보낸다. 보내기에 실패하면 "보냄"으로 표시하지 않아 다음 화면에서 다시 시도한다.

```ts
async function recordOncePerDay(today: string) {
  if (localStorage.getItem('sent') === today) return;
  const { error } = await send();
  if (!error) localStorage.setItem('sent', today);
}
```

### 5. 예약 알림 정리

- 알림 대상이 1,000명을 넘어도 빠지지 않게 **나눠 읽고**, 100개씩 묶어 보낸다.
- 개인정보처리방침에 알림 항목을 추가하고, 비공식 알림이라 늦거나 빠질 수 있다는 안내를 붙였다.
- 열림 기록 목록과 그래프는 지우고 지금 상태만 남겼다.

## 결과

- API Gateway 로그가 1시간 17,500건에서 10,200건으로 줄었다. 다만 이 수치에는 **배포 전 기록이 섞여 있고**, 뒤에 올린 변경은 반영되지 않았다.
- 하루치 전체가 반영되는 날의 값을 보고 요금제를 정할 예정이다.

## 알아 둔 것

- 공식 문서 기준으로 무료 한도를 넘으면 알림과 유예 기간을 거친 뒤 제한이 걸릴 수 있다. 제한에는 **모든 API 요청에 402 응답**하는 방식도 있다. 내리기 전에 하루 사용량을 확인해야 한다.
- 무료 요금제에는 자동 백업이 없다. 내리기 전에 백업 방법을 먼저 마련해야 한다.
- 방문 통계를 Vercel Web Analytics로 옮기는 것도 검토했지만, 무료(Hobby) 플랜은 한 달 50,000 이벤트까지라 우리 규모에는 맞지 않았다.
- 화면의 누적 수치는 **청구 주기 합계**다. 줄었는지는 일별 막대로 봐야 한다.
