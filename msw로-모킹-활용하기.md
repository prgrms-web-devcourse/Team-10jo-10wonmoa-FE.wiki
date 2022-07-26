# 모킹 작성하는 방법


1. `/src/mocks/handlers/` 폴더에 핸들러 파일 생성

예시)

- API URL : /users -> Users.ts 파일 생성
- API URL : /incomes/{incomId} -> Incomes.ts 파일 생성


2. API에 맞게 명세

- url
- http method
- request body

예시)

<img width="350" alt="스크린샷 2022-07-26 오후 9 31 32" src="https://user-images.githubusercontent.com/50866506/181006361-f6edf328-aee8-4996-b5c5-bd45498f61bb.png">


```js

// 수입등록을 위한 배열
const incomes = []
let id = 1

rest.post('/incomes' (req, res, ctx) => {

  incomes.push(req.body);


  return res(
    ctx.status(200),
    ctx.json({ id: id })
  );
}),
```
