## GraphQL Tools

- GraphQL 소스 코드가 모두 한 파일에 있어 복잡해지고 관리하기 힘들어지는 상황을 방지하기 위한 도구
- 관련된 부분끼리 모듈화하면 분리된 GraphQL 파일들을 GraphQL Tools가 하나로 모아 합쳐준다.

### 관련 의존성 설치하기

```shell
npm install @graphql-tools/schema @graphql-tools/load-files
```
- `@graphql-tools/schema`: schema들을 합칠 때 사용된다.
- `@graphql-tools/load-files`: 모듈화한 schema 파일들을 가져오기 위해 사용한다.

### Schema 옮기기

- `buildSchema(graphql)`에 있던 내용을 `makeExecutableSchema(graphql-tools)`로 이동시킨다.

> **before**

```js
const schema = buildSchema(`
  ...
`)
```

- 각 schema와 관련된 폴더를 생성한 뒤 `~.graphql` 파일을 생성한다.
- `loadFilesSync`를 사용하여 원하는 schema 파일들을 가져온다.

> **after**

```js
// loadFilesSync: 현재 폴더(__dirname)에 있는 모든 폴더(**)에서 graphql로 끝나는 모든 파일(*)을 가져온다.
const loadedTypes = loadFilesSync("**/*", { extensions: ["graphql"] });
// typeDefs: type definition 
const schema = makeExecutableSchema({ typeDefs: loadedTypes });
```

- 잘 가져와지는 것을 확인할 수 있다.
- 해당 이미지는 terminal에서 ctrl키를 누른 뒤 서버 주소를 클릭하면 들어가지는 graphiQL 화면이다.
  참고로 리드미에서 확인한 이미지는 Chrome에서 지원하는 GraphiQL Extension이었다.

![image](https://github.com/JeongwooHam/Playground-GraphQL/assets/123251211/77fdaf35-dc2f-437f-bb3c-7f86bcdb4c6d)

- graphql 코드 작성 시 더 나은 가독성을 위해 아래의 VSCode extension을 설치해주면 편리하다.

![image](https://github.com/JeongwooHam/Playground-GraphQL/assets/123251211/76d6d592-4ac6-4f3b-8cc8-1531cb36fb33)

- 

> **BONUS**: GraphQL에서의 `ID`
- a unique identifier that's often used to refetch an object or as the key for a cache

