# 📑 express (https://expressjs.com/ko/)

##### 1. 미들웨어

- 응용 SW가 OS로부터 제공받는 서비스 이외에 추가적으로 이용할 수 있는 서비스를 제공하는 컴퓨터 소프트웨어

- 양쪽을 연결해 데이터를 주고받을 수 있도록 매개 역할을 하는 소프트웨어

- 어플리케이션 레벨 미들웨어

  - ```js
    const app = express(); // express 인스턴스 생성
    // app.use() or app.METHOD()를 사용해 어플리케이션 미들웨어를 app에 바인드
    ```

- 라우터 레벨 미들웨어

  - ```js
    const router = express.Router(); // express.Router 인스턴스 생성
    // router.use() or router.METHOD()를 사용해 라우터 레벨 미들웨어를 router에 바인드
    ```

- 기본 제공 미들웨어
  - express.static(root, [option]): express 앱의 정적 에셋 제공

- node.js 모듈을 설치해 써드파티 미들웨어 사용 가능

  

##### 2. 기능

- 라우팅, 정적파일 호스팅 관리, 템플릿 엔진, 보안, 세션, 다양한 API 제공 등



##### 3. 라우팅

- 특정한 URL에 대해 특정한 뷰로 연결

- ```js
  app.METHOD(path, fn)
  ```

  - app: express 인스턴스

  - METHOD: HTTP 요청 메소드

  - PATH: 서버 요청이 이루어질 수 있는 엔드포인트 정의 (문자열 or 문자열 패턴 or 정규식)

  - HANDLER: 여러 콜백 함수를 제공해 요청 처리, next('route')를 호출해 나머지 라우트 콜백 우회 가능

  - ```js
    app.get('/', (req, res) => {
        res.send('Hello world!');
    });
    ```

    루트 페이지에서 'Hello world!'로 응답

  - ```js
    app.post('/', (req, res) => {
    	res.send('Got a POST request!');
    });
    ```

    루트 라우트에서 POST 요청에 응답

  - ```js
    app.put('/user', (req, res) => {
    	res.send('Got a PUT request at /user');
    });
    ```

    /user 라우트에서 PUT 요청에 응답

  - ```js
    app.delete('/user', (req, res) => {
    	res.send('Got a DELETE request at /user');
    });
    ```

    /user 라우트에서 DELETE 요청에 응답

  - ```js
    app.get('/example/b', function (req, res, next) {
      console.log('the response will be sent by the next function ...');
      next();
    }, function (req, res) {
      res.send('Hello from B!');
    });
    ```

    모든 요청 메소드에 대해 한 경로에서 미들웨어 함수를 로드하는데 사용됨



##### 4. app.all()

```js
app.all('/secret', (req, res, next) => {
	console.log('Accessing the secret section...');
    next(); //pass control to the next handler
});
```

모든 요청 메소드에 대해 한 경로에서 미들웨어함수를 로드하는데 사용



##### 5. 응답 메소드 (https://expressjs.com/ko/4x/api.html#res)

| 메소드           | 설명                                                         |
| ---------------- | ------------------------------------------------------------ |
| res.download()   | 파일이 다운로드되도록 프롬프트                               |
| res.end()        | 응답 프로세스 종료                                           |
| res.json()       | JSON 응답 전송                                               |
| res.jsonp()      | JSONP 지원을 통해 JSON 응답 전송                             |
| res.redirect()   | 요청 경로 재지정                                             |
| res.render()     | 뷰 템플릿 전송                                               |
| res.send()       | 다양한 유형의 응답 전송                                      |
| res.sendFile()   | path의 파일을 읽고 내용을 클라이언트로 전송                  |
| res.sendStatus() | 응답 상태 코드 설정 후, 해당 코드를 문자열로 표현한 내용을 응답 본문으로 전송 |



##### 6. app.route()

```js
app.route('/book')
	.get((req, res) => {
		res.send('Get a random book');
	})
	.post((req, res) => {
    	res.send('Add a book');	
	})
	.put((req, res) => {
    	res.send('Update the book');
	});
```

라우트 경로에 대해 변경 가능한 라우트 핸들러 작성



##### 7. express.Router()

- 라우터 모듈 핸들러 작성 가능

- ```js
  // 해당 라우터를 작성하는 js 파일 생성 ex) birds.js
  
  ... // router.use() or router.METHOD()를 사용해 라우터 레벨 미들웨어를 router에 바인드
  
  module.exports = router;
  ```

  ```js
  // app.js
  const birds = require('./birds');
  ...
  app.use('/birds', birds);
  ```

  app.js에서 /birds 및 /birds/about에 대한 요청 처리 가능



##### 8. express 템플릿 엔진

- 템플릿 엔진

  - 앱에서 정적 템플릿 파일을 사용할 수 있게 하는 것

  - 서버에서 클라이언트로 렌더링하기 전에 템플릿 파일로 변수 전달

  - 웹 템플릿 엔진: 웹 템플릿들과 웹 컨텐츠 정보를 처리하기 위해 설계된 소프트웨어

    ​							view code와 data logic code 분리

    ​							엔진을 이용해 HTML 문법으로 변환

  - 장점

    - HTML에 비해 간단한 문법을 사용해 코드량 감소
    - 같은 디자인의 페이지에 다른 데이터를 사용해 랜더링하는 방식으로 재사용성이 높음
    - 유지 보수에 용이

- 설정 방법

  - express-generator (기본 템플릿 엔진: Jade (Pug))
  - app.set('view engine', 'pug')