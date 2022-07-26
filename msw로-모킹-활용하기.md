# 목차
1. 모킹 전략
2. 모킹 작성하는 방법
3. 모킹 사용하는 방법


## 모킹 전략
- 모든 API에 대해서 모킹하지 않는다. 필요한 API에 대해서만 모킹한다
- TODO: access, refresh 토큰 관련 

## 모킹 작성하는 방법
1. `/src/mocks/handlers/`폴더에 내가 모킹하고자하는 API의 핸들러 파일 생성

예시)

- /users -> Users.ts 파일 생성
- /incomes/{incomId} -> Incomes.ts 파일 생성


2. API에 맞게 명세



예시)

<img width="350" alt="스크린샷 2022-07-26 오후 9 31 32" src="https://user-images.githubusercontent.com/50866506/181006361-f6edf328-aee8-4996-b5c5-bd45498f61bb.png">

- url : /incomes
- http method : post
- request body : income

```js

// 수입등록을 위한 배열 (임시 DB라고 생각하면 됨)
const incomes = []

rest.post('/incomes' async (req, res, ctx) => {
  incomes.push(await req.json());
  return res(
    ctx.status(200),
    ctx.json({ id: incomes.length })
  );
}),
```


## 3. 모킹 사용하는 방법

원래 API 사용하듯이 요청하면 개발환경에서는 모킹 응답값을 반환함

- 로컬환경에서 백엔드 API가 나오기 전까지 모킹 사용
- API가 나오면 모킹대신 테스트 DB API 요청
