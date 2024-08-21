## how to start

먼저, next 서버를 실행시킵니다.
```
pnpm run dev
```

이후, cypress를 실행시킵니다.

```
pnpm run cy:open
```

## 테스트 파일 이름 규칙

E2E Test는 `/cypress/e2e`에 작성합니다.

테스트 파일 이름은 `[페이지 path].[각 페이지를 설명하는 단어].cy.ts`로 작성합니다.

예시)

- `/application` 페이지의 분야 선택 페이지인 경우
```
application.chapter.cy.ts
```
