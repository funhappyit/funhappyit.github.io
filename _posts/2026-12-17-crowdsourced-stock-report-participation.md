---
layout: post
title: "제보가 안 들어오는 크라우드소싱 재고 사이트: 숫자를 보고 고친 세 가지"
date: 2026-12-17 22:00:00 +0900
categories: [사이드프로젝트, tobeol-ledger]
tags: [크라우드소싱, 제보, UX, Supabase, SQL, Nuxt, 사이드프로젝트]
---

팬이 만든 굿즈 정보 사이트(Nuxt + Supabase + Vercel)에는 오프라인 매장의 재고를 이용자가 알려 주는 화면이 있다. 매장이 재고를 조회할 수단을 내놓지 않아서, 가 본 사람이 「있어요 / 없어요」를 눌러 알려 주는 방식이다. 운영자 혼자서는 매장을 대신 볼 수 없는데, 제보가 너무 안 들어와 결국 혼자 채우게 됐다. 그래서 먼저 숫자를 보고, 고칠 곳을 정한 과정을 남긴다.

> 이 글의 숫자는 하루 단위로 묶은 개수만 쓴다. 개인을 식별하는 값은 조회하지도, 적지도 않았다.

**고친 효과는 아직 측정하지 못했다.** 며칠 뒤 같은 쿼리로 다시 비교할 예정이다.

---

## 1. 먼저 숫자를 봤다

날짜별 제보 수, 제보한 사람 수, 신규 가입 수를 한 표로 뽑았다.

```sql
-- 날짜별: 제보 수 / 제보한 로그인 회원 수 / 신규 가입 수
with r as (
  select created_at::date as day,
         count(*)                 as reports,
         count(distinct user_id)  as reporters
  from store_stock_reports
  where not by_admin
  group by 1
), u as (
  select created_at::date as day, count(*) as signups
  from auth.users
  group by 1
)
select d.day,
       coalesce(r.reports, 0)   as reports,
       coalesce(r.reporters, 0) as reporters,
       coalesce(u.signups, 0)   as signups
from generate_series(current_date - 13, current_date, '1 day') as d(day)
left join r on r.day = d.day
left join u on u.day = d.day
order by d.day desc;
```

(실제 쿼리는 시간대를 한국 기준으로 바꾸는 부분이 더 있다. 읽기 쉽게 줄인 예시다.)

결과를 읽고 나서 알게 된 것은 이렇다.

- **제보의 거의 전부가 로그인하지 않은 사람의 것이었다.** 제보한 로그인 회원은 가입자 약 300명 중 5명, 11건뿐이었다.
- **제보는 특정 하루에 몰렸다가 빠르게 식었다.** 가장 많았던 날 550건대, 다음 날 190건대, 그다음 날은 60건대(그날 오후까지)였다.
- 가입자는 하루 25~38명씩 꾸준히 늘었지만, 그중 제보하는 사람은 거의 없었다.

### 숫자를 잘못 읽을 뻔한 부분

「제보를 가장 많이 한 사람 건수」를 보려고 `group by user_id`를 했더니 한 사람이 800건 가까이 했다고 나왔다. 사실은 **로그인하지 않은 제보의 `user_id`가 전부 null**이라서 null이 한 묶음으로 계산된 것이다. 로그인하지 않은 사람은 여러 명이고, 몇 명인지는 기기 번호를 저장하지 않아 알 수 없다.

집계 쿼리에서 null 키는 한 그룹으로 묶인다. 「한 명이 800건」이라는 결과가 이상하면 값이 아니라 **그룹 키부터** 의심하는 게 좋다.

---

## 2. 원인으로 본 세 가지

숫자를 보면서 코드를 다시 읽었다.

### (1) 「매장에서 확인하기」 화면이 수백 개를 한 줄로 세웠다

매장 앞에서 한 굿즈씩 보여 주고 「있어요 / 없어요」만 누르면 되는 화면을 만들어 뒀다. 그런데 대상이 수백 개고 「남은 N개」가 머리말에 크게 보였다. 사용자는 **끝이 안 보이는 일**로 느낀다. 중간에 나가도 된다는 점이 화면에서 드러나지 않았다.

### (2) 그 화면 시작 단추가 제보가 쌓이자 사라졌다

더 큰 문제였다. 이 화면이 보여 주는 굿즈를 「지금까지 한 번도 제보가 없는 것」으로만 정했는데, 제보가 쌓이면서 그 목록이 비어 버렸다. 목록이 비면 시작 단추를 숨기게 되어 있어서, **제보가 늘수록 제보할 수단이 사라지는** 구조였다.

```text
suggestions = items.filter(item => !hasAnyReport(item))
showStartButton = suggestions.length > 0   // 제보가 쌓이면 false
```

### (3) 내 제보가 바로 반영되지 않았다

상태를 바꾸려면 지금과 반대인 제보가 서로 다른 2명에게서 이어져야 한다. 장난 제보를 막으려고 만든 규칙이다. 하지만 제보한 사람 입장에서는 **눌러도 화면이 안 바뀌니 보람이 없다.** 로그인할 이유도 없다.

---

## 3. 고친 것

### 10개씩 끊기

수백 개 중 하나가 아니라 **10개 묶음**으로 보여 준다. 머리말은 「10개 중 3번째」, 10개를 끝내면 「10개 끝! 고마워요」 화면에서 「10개 더 하기」와 「여기까지 할게요」를 고른다. 이어 하는 사람만 이어 한다. 시작 단추 문구도 「10개만 확인해 주세요」로 바꿨다.

```ts
// 한 묶음을 마쳤는지 계산하는 순수 함수(테스트하기 쉽게 분리)
function batchView(total: number, index: number, batchStart: number, size = 10) {
  const batch = Math.max(Math.min(size, total - batchStart), 0);
  const done = index - batchStart;
  return {
    size: batch,
    number: Math.min(done + 1, batch),
    atBreak: index < total && done >= batch,
    finished: index >= total,
  };
}
```

### 대상 목록에 「오래 제보가 없는 것」도 포함

한 번도 제보가 없는 굿즈에 더해, 일정 기간 제보가 없는 굿즈도 목록에 넣었다. 그래서 제보가 많이 쌓여도 목록이 비지 않는다.

```ts
const stale = [...unknownItems, ...estimatedSoldOutItems]
  .filter(item => !alreadyListed.has(item.handle))
  .sort(byOldestLastReport);
const queue = byWants([...unconfirmed, ...stale], wants);
```

이미 제보가 있던 굿즈는 안내 문구도 「아직 아무도 확인하지 않았어요」가 아니라 「한동안 제보가 없었어요」로 바꿨다.

### 로그인한 회원의 제보는 바로 반영 (안전장치와 함께)

선택지를 셋 놓고 골랐다.

| 방식 | 장점 | 위험 |
|---|---|---|
| A. 회원은 1명이면 바로 반영 | 효과가 바로 보인다 | 가입이 무료라 장난 제보 한 번에 뒤집힌다 |
| B. 운영자가 지정한 회원만 바로 반영 | 가장 안전하다 | 지정하는 일이 운영자에게 남는다 |
| C. A + 안전장치 | 회원 1명이면 반영되되 방금 확인된 상태는 못 뒤집는다 | 규칙이 조금 복잡하다 |

C를 골랐다. 회원이 상태를 뒤집으려는데 **지금 상태를 다른 사람이 최근 3시간 안에 제보했다면** 지금처럼 2명이 필요하다. 자기가 낸 제보는 세지 않는다. 비회원과 관리자 규칙은 그대로다.

DB 함수에서는 반대 상태 제보 분기에 조건 하나를 더하는 것으로 끝났다.

```sql
elsif p_store = 'x' and v_user is not null and not exists (
  -- 지금 상태를 최근에 다른 사람이 제보했으면 회원 한 명이 뒤집지 못한다
  select 1 from reports r
  where r.store = p_store and r.item = v_item
    and r.status = v_state.status
    and r.created_at > now() - v_protect          -- 3 hours
    and r.user_id is distinct from v_user
) then
  -- 회원은 이 제보 하나로 바로 정한다
  update state set status = p_status, since = now(), last_at = now()
  where store = p_store and item = v_item;
else
  -- 기존 규칙: 반대 제보를 낸 서로 다른 사람 수가 2명이 되면 바꾼다
  ...
end if;
```

`is distinct from`을 쓴 이유는 로그인하지 않은 제보의 사용자 값이 null이기 때문이다. `<>`를 쓰면 null 비교가 모두 거짓이 되어 로그인하지 않은 사람의 최근 제보가 「다른 사람의 제보」로 세지지 않는다. 앞의 null 그룹 문제와 뿌리가 같은 함정이다.

서버가 회원 제보가 바로 반영됐는지는 알려 주지 않아서, 화면에서는 「회원 제보는 바로 반영돼요. 다만 최근 3시간 안에 다른 분이 확인한 굿즈는 서로 다른 2명이 필요해요」라고 두 경우를 함께 안내했다.

---

## 4. 배운 것

- **참여 지표는 그룹 키부터 의심하자.** null이 한 사람처럼 묶여 「최다 제보자」를 거짓으로 만들었다.
- **「끝이 보이는 일」이 되어야 시작한다.** 같은 일을 수백 개를 한 줄로 보여 줄지, 10개 묶음으로 보여 줄지에 따라 시작하는 사람 수가 달라진다고 본다(효과는 측정 중).
- **참여 기능이 참여를 줄이는 경우를 점검하자.** 목록이 비면 단추를 숨기는 조건은 데이터가 쌓일수록 기능을 없앴다.
- **보상은 반영 속도에서 나온다.** 눌렀는데 아무 변화가 없으면 다시 누를 이유가 없다. 대신 장난 제보를 막는 안전장치(최근에 확인된 상태는 못 뒤집기)를 같이 설계해야 한다.

## 이후 할 일

- 며칠 뒤 같은 쿼리로 하루 제보 수와 제보한 회원 수를 비교한다.
- 정확도(제보가 실제 상태와 맞았는지) 집계가 떨어지지 않는지 함께 본다. 떨어지면 3시간을 늘리거나 방식을 되돌린다.
