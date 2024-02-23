## [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)

## 강의
- Vue 3 시작하기
- https://www.inflearn.com/course/vue-3-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0#reviews

## 섹션 0. Vue.js 소개
- Vue.js란?
- Vue 2와 Vue 3의 차이점
  - 라이브러리 내부 로직 재작성
  - 주요 개발 도구들 변경
  - 컴포지션 API, Teleport 등 새로운 문법 지원
  - 리액티비티 시스템 기반 API 변경
  - 공식 문서 변경
    - https://vuejs.org/
    - https://v2.vuejs.org/

- Vue 3 코드 작성 방법

- 개발 환경 구성
  - [VSCode](https://code.visualstudio.com/)
  - [Node.js](https://nodejs.org/ko)
  - [Cmder](https://cmder.app/)
  - [수업 자료가 들어있는 깃헙 리포지토리 주소](https://github.com/joshua1988/learn-vue-js)
  - [Vue.js 개발자 도구](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - VSCode 확장 플러그인 목록
    - Vue 3 : [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
    - 색 테마 : [Night Owl](https://marketplace.visualstudio.com/items?itemName=sdras.night-owl) 
    - 파일 아이콘 테마 : [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)
    - 뷰 확장 플러그인 : [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur) 
    - 뷰 코드 스니펫 : [Vue VSCode Snippets](https://marketplace.visualstudio.com/items?itemName=sdras.vue-vscode-snippets)
    - 문법 검사 : [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), [TSLint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint)
    - 실습 환경 보조 : [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
    - 기타 : [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode), [Project Manager](https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager), [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag), [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens), [Atom Keymap](https://marketplace.visualstudio.com/items?itemName=ms-vscode.atom-keybindings), [Jetbrains IDE Keymap](https://marketplace.visualstudio.com/items?itemName=isudox.vscode-jetbrains-keybindings) 등

- Vue.js 개발자 도구 안내
  - [Vue.js 개발자 도구 설치 링크](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Vue.js 개발자 도구 레거시 설치 링크](https://chrome.google.com/webstore/detail/vuejs-devtools/iaajmlceplecbljialhhkmedjlpdblhp)
- 강의 교안과 소스 코드 안내
  - [강의 교안(Cracking Vue.js)](https://joshua1988.github.io/vue-camp/)
  - [강의 깃헙 리포지토리](https://github.com/joshua1988/learn-vue-js)
  - [팀 개발을 위한 Git, GitHub 시작하기 도서](https://www.yes24.com/Product/Goods/118827280)
  - [팀 개발을 위한 Git, GitHub 입문 강의](https://www.inflearn.com/course/%ED%8C%80%EA%B0%9C%EB%B0%9C-%EA%B9%83-%EA%B9%83%ED%97%88%EB%B8%8C)

- Hello World(Vue.js 인스턴스)
  - [learn-vue-js 깃헙 리포지토리](https://github.com/joshua1988/learn-vue-js)
  - [Vue 라이브러리 CDN 링크](https://vuejs.org/guide/quick-start.html#using-vue-from-cdn)
  - [VSCode Live Server 플러그인](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

## 섹션 1. Vue.js 핵심 동작 원리
- Vue 3 Reactivity - Proxy 소개
- Vue 3 Reactivity - 동작 원리 구현
  - [MDN Proxy 문서](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
  - [MDN DOM 소개 문서](https://developer.mozilla.org/ko/docs/Web/API/Document_Object_Model/Introduction)
- Reactivity 차이점 - Vue 2 & Vue 3
  - [Vue 2 공식 문서 - Reactivity In Depth](https://v2.vuejs.org/v2/guide/reactivity.html)
  - ![image](https://github.com/KwangtaekJung/inflearn-learn-vue-js/assets/78452555/5724a5f7-1922-44ec-befe-5c5d911c4b31)
  - [Vue 3 공식 문서 - Reactivity 심화](https://vuejs.org/guide/extras/reactivity-in-depth.html#what-is-reactivity)

## 섹션 2. Vue.js 기본 개념과 문법
- Vue Instance

- Vue Methods
  - [인스턴스에서 사용할 수 있는 속성과 API](https://joshua1988.github.io/vue-camp/vue/instance.html#%E1%84%8B%E1%85%B5%E1%86%AB%E1%84%89%E1%85%B3%E1%84%90%E1%85%A5%E1%86%AB%E1%84%89%E1%85%B3-%E1%84%89%E1%85%A2%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC)
    - el: 인스턴스가 그려지는 화면의 시작점
    - template
    - data
    - methods
    - created
    - watch
  - `data: function() { }` ==> `data() { }` 으로 줄여서 쓸 수 있다.

- Vue Directive: v-for


## 섹션 3. Vue.js 컴포넌트
- [Vue Component 소개](https://joshua1988.github.io/vue-camp/vue/components.html#%E1%84%8F%E1%85%A5%E1%86%B7%E1%84%91%E1%85%A9%E1%84%82%E1%85%A5%E1%86%AB%E1%84%90%E1%85%B3-%E1%84%89%E1%85%A2%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC-%E1%84%8F%E1%85%A9%E1%84%83%E1%85%B3-%E1%84%92%E1%85%A7%E1%86%BC%E1%84%89%E1%85%B5%E1%86%A8)
  - Component Tree

- Vue Component 등록과 표시

- Vue Component 통신 방식
  - 상위 컴포넌트 -> 하위 컴포넌트: props 전달 
  - 하위 컴포넌트 -> 상위 컴포넌트: 이벤트 발생(UI 이벤트가 아닌 컴포넌트 간 통신을 위한 별도의 이벤트이다.)

- Vue Component Props

- Event Emit 소개

- Event Emit 구현

- 같은 레벨의 컴포넌트 간 데이터 전달 방법
  - AppContents(하위 컴포넌트) -> Root(상위 컴포넌트) : Event Emit
  - Root(상위 컴포넌트) -> AppHeader(하위 컴포넌트) : props 전달

## 섹션 4. Vue.js 템플릿 문법

- Vue 템플릿 문법(Template Syntax) 소개
  - 뷰로 화면을 조작하는 방법을 의미
    - 데이터 바인딩
    - 디렉티브

- Vue 디렉티브: v-if, v-show
  - v-show는 false일 경우 화면에 표시되지 않는다.

- Vue 데이터 바인딩: id, class, style
  - v-bind:class='textClass' (v-bind: ==(축약)==> :)
  - v-bind:id='sectionId'

## 섹션 5. Vue CLI: 뷰 프로젝트 생성 도구
5 강 ∙ 24분
Vue CLI 소개 및 설치
04:57
Vue 프로젝트 생성 과정 설명 및 서버 실행
03:25
Vue 프로젝트 폴더 내용 살펴보기
05:40
라이브러리, 파일 임포트 방식 설명
06:57
페이지 로딩 과정 분석
03:56

## 섹션 6. Vue 싱글 파일 컴포넌트
5 강 ∙ 25분
Vue Single File Component 소개
01:57
App 컴포넌트
05:35
싱글 파일 컴포넌트 코드 작성 팁
05:03
Vue 컴포넌트 등록 방법 및 명명 규칙
05:41
싱글파일 컴포넌트의 props, event emit
07:04

## 섹션 7. Vue.js 최종 프로젝트
3 강 ∙ 27분
프로젝트 생성 및 로그인 폼 UI 구성
07:00
폼 이벤트 제어 및 서버로 데이터 전송
13:14
Vue Composition API 코드로 변환하기
07:22

## 섹션 8. 수업 마무리
1 강 ∙ 6분
강의 내용 정리 및 학습 자료 안내
06:20

