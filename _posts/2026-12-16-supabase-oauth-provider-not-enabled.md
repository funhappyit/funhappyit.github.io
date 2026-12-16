---
layout: post
title: "Supabase 소셜 로그인 「provider is not enabled」: 꺼 둔 로그인 버튼이 화면에 남아 있을 때"
date: 2026-12-16 13:30:00 +0900
categories: [오류해결, Supabase]
tags: [Supabase, OAuth, Google로그인, Nuxt, Vue, 인앱브라우저]
---

팬이 만든 사이트에서 "로그인하려는데 에러가 떠요"라는 제보를 받았다. 화면에는 아래 JSON 한 줄만 있었다.

```json
{"code":400,"error_code":"validation_failed","msg":"Unsupported provider: provider is not enabled"}
```

## 문제 상황

- 로그인 화면의 「Google 로 계속하기」, 「Kakao 로 계속하기」 버튼을 누르면 사이트를 벗어나 `*.supabase.co` 주소의 JSON 화면이 나온다.
- 사이트로 돌아오는 버튼이 없어서, 이용자는 사이트가 고장 났다고 느낀다.
- 이메일 로그인과는 관계가 없다.

## 원인

Supabase 대시보드에서 **두 provider가 모두 꺼져 있는데, 화면은 버튼을 항상 보여 주고 있었다.** 처음 로그인 화면을 만들 때 "나중에 켜야지" 하고 버튼부터 넣어 둔 것이 그대로 남았다.

놓치기 쉬운 이유가 있다. `signInWithOAuth`는 브라우저를 인증 주소로 **이동시키기만** 한다. provider가 꺼졌는지는 이동한 뒤에 서버가 알려 주므로, 클라이언트의 `error`로는 잡히지 않는다.

```ts
const { error } = await client.auth.signInWithOAuth({ provider: 'kakao' });
// provider 가 꺼져 있어도 여기서는 error 가 없을 수 있다. 화면은 이미 JSON 페이지로 넘어간다.
```

### 켜져 있는지 확인하는 법

키 없이 인증 시작 주소를 호출해 보면 바로 알 수 있다.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  "https://<프로젝트>.supabase.co/auth/v1/authorize?provider=google"
```

| 응답 | 뜻 |
|---|---|
| `302` (provider 로그인 화면으로 이동) | 켜져 있다 |
| `400` `provider is not enabled` | 꺼져 있다 |

## 해결 방법

### 1. 켠 provider만 버튼으로 보이기

버튼을 직접 나열하지 않고, 켠 것을 적는 목록을 두었다.

```vue
<script setup lang="ts">
type SocialProvider = 'google' | 'kakao';

// 대시보드에서 켠 뒤에 여기에 적는다
const SOCIAL_PROVIDERS: { key: SocialProvider; label: string }[] = [
  { key: 'google', label: 'Google' },
];
</script>

<template>
  <template v-if="SOCIAL_PROVIDERS.length > 0">
    <button
      v-for="provider in SOCIAL_PROVIDERS"
      :key="provider.key"
      type="button"
      @click="signInWith(provider.key)"
    >
      {{ provider.label }} 로 계속하기
    </button>
  </template>
</template>
```

급한 상황에서는 먼저 목록을 비워 버튼을 숨기고 배포한 다음, 설정을 마치고 다시 넣었다.

### 2. Google 로그인 켜기

**Google Cloud Console**

1. 프로젝트를 만들고 **Google Auth Platform**에서 시작한다. 대상은 「외부」.
2. 브랜딩에 홈페이지, 개인정보처리방침, 서비스 약관 주소와 승인된 도메인을 넣는다.
   - 로고를 올리면 게시 상태에서는 심사를 받아야 한다. 급하면 비워 둔다.
3. 「대상」에서 **앱 게시**를 눌러 프로덕션으로 바꾼다. 테스트 상태에서는 등록한 테스트 사용자만 로그인된다.
4. 「웹 애플리케이션」 클라이언트를 만든다.
   - 승인된 JavaScript 원본: 사이트 주소
   - 승인된 리디렉션 URI: `https://<프로젝트>.supabase.co/auth/v1/callback`

**Supabase 대시보드**

`Authentication → Sign In / Providers → Google`을 켜고, 클라이언트 ID와 보안 비밀을 넣어 저장한다. 보안 비밀은 이 입력칸에만 넣고, 저장소나 메신저에는 남기지 않는다.

순서는 **설정을 먼저, 버튼 배포를 나중에** 한다. 반대로 하면 그 사이에 같은 오류가 난다.

### 3. 앱 안 브라우저 안내

Google은 앱에 내장된 웹뷰에서의 OAuth 로그인을 막는다. SNS 링크로 들어오는 이용자가 많다면, 앱 안 브라우저일 때만 안내를 붙이는 것이 좋다.

```ts
const IN_APP = /KAKAOTALK|Instagram|FBAN|FBAV|Line\/|; wv\)|Twitter/i;
const inApp = ref(false);
onMounted(() => {
  inApp.value = IN_APP.test(navigator.userAgent);
});
```

```html
<p v-if="inApp">
  앱 안에서는 Google 로그인이 막힐 수 있어요. Safari·Chrome에서 열어 주세요. 이메일 로그인은 그대로 돼요.
</p>
```

User-Agent 판별은 완벽하지 않으므로, 로그인을 막지 않고 안내만 한다.

## 결과

- 꺼진 provider의 버튼이 사라져 JSON 오류 화면으로 빠지는 길이 없어졌다.
- Google 로그인은 설정 후 인증 시작 주소가 `302`로 Google 로그인 화면에 연결되는 것과, 운영 화면에 버튼이 나오는 것까지 확인했다. 글을 쓰는 시점에 실제 계정으로 로그인을 끝까지 해 보는 확인은 남아 있다. 보안 비밀이 틀린 경우는 이 마지막 단계에서야 드러난다.

## 배운 것

- 화면의 선택지는 **서버에서 실제로 켜진 것**과 맞아야 한다.
- 다른 도메인으로 넘어가는 로그인은 클라이언트의 에러 처리로는 다 못 잡는다. 배포 전에 한 번은 직접 눌러 본다.
