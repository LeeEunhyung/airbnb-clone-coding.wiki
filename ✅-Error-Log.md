# 2020-12-26

#### 1. 이미지 경로 지정 시 에러 발생

∴ express-generator를 통해 express 생성 시,  app.js에서 정적 에셋 경로를 public으로 지정했기 때문에 public 이후의 경로를 작성해야 함 (https://expressjs.com/ko/starter/static-files.html)

# 2020-12-31

#### 1. email과 password 입력 값을 form으로 전달할 때, req.body에 값이 저장되지 않음

∴ form 태그로 값을 넘길 때, name 속성을 통해 값을 넘겨서 name을 통해 값에 접근할 수 있기 때문에 name 속성 필수