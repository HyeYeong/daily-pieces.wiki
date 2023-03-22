## release 메시지
ex) [Release] 2023-3-14

## gh-pages
### 배포시 아래의 커맨드 실행 후 out/ 폴더를 배포용 리포지토리에 업로드하기(초기세팅)
`npm i gh-pages`
`touch out/.nojekyll`
// package.json 에 아래 코멘드 추가
```
"scripts": {
    "build": "next build && next export",
    "deploy": "next build && next export && touch out/.nojekyll && git add -f out/ && git commit -m 'deploy to gh-pages' && git subtree push --prefix out origin gh-pages",
  },
```
### Gh-pages 에 적용하기
`npm run deploy`
