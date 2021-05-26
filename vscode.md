# es-lint
자동으로 수정하려면 ctrl + , 로 setting에 들어가서 editor.codeActionsOnSave 설정 true로
```
npm i -D eslint
node_modules/.bin/eslint --init
npm i prettier -D -E
npx prettier test.js
```