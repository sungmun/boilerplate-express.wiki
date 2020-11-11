base 브랜치는 Boilerplate의 가장 기본이 되는 브랜치로 ES6을 기본으로 하는 Boilerplate는 전부 사용을 하는 브랜치입니다. 

## Technology stack

- express
- babel
- core-js

---

ES6을 이용하는 Express를 이용하기 위해 babel을 이용하였으며, Babel에서 현재 node의 버전에 맞는 형태로 translation을 해주기 위해 core-js를 추가 하였습니다. 그리고 body-parser을 추가 하였으나, express에서 자체적으로 추가가 가능하다는 사실을 알고 제거였습니다.

포트는 ***3000포트***를 이용하였으며, app.js파일에서 express를 호출하여 서버를 만들고 index.js에서 app.js를 호출하여 서버에 body-parser를 추가하였습니다.

---
```sh
git checkout -b "base" origin/base 
```
을 통해 base브랜치로 체크아웃을 해줍니다.
```sh
yarn
```
을 통해 install해준다. 이후 .git폴더를 제거하여 현재 프로젝트와의 연결을 제거해줍니다.