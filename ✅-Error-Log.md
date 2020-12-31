# 2020-12-26

#### 1. 이미지 경로 지정 시 에러 발생

∴ express-generator를 통해 express 생성 시,  app.js에서 정적 에셋 경로를 public으로 지정했기 때문에 public 이후의 경로를 작성해야 함 (https://expressjs.com/ko/starter/static-files.html)