# base-code-format

기본적인 base브랜치에서 code format기능을 추가한 브랜치이다. 기본적인 code format 기능은 prettier를 이용히여 사용을한다.

## Technology stack

- express
- babel
- core-js
- prettier
- eslint
- airbnb-config-base
- prettier-eslint

---
## 제약조건

**주의**이 브랜치는 vscode에 최적화되있는 브랜치입니다. vscode의 Extensions을 이용하여 코드 포맷팅을 합니다.

## 사전 준비 사항

이 브랜치를 하기전에 prettier,eslint Extensions을 설치 해주세요. 만약 이 두가지 Extensions을 설치하지 않을경우 code formating이 제대로 되지 않습니다.

---
prettier를 이용하여 코드 포맷팅을 하며, eslint를 이용하여 코드에서 규칙 검사를 합니다. 이때 코드의 규칙검사의 규칙은 eslint-airbnb-base와 prettier-eslint를 이용한다.

```sh
git checkout "base-code-format" origin/base-code-format
```