# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

한 페이지짜리 할 일 관리 앱입니다. 요구사항은 `PRD.md`(기능 F1~F10, 데이터 구조, 완료 기준), 만드는 순서와 진행 상황은 `STEPS.md`(뼈대 → 기능 → 디자인 → 점검, 체크박스)에 있습니다. 기능을 더하거나 바꾸면 `PRD.md`(기능·데이터 구조·완료 기준)와 `STEPS.md`를 같이 고치고, 끝난 항목에 체크합니다.

## 꼭 지킬 규칙 (PRD 기준)

- 모든 코드는 **`index.html` 파일 하나**에 넣습니다. `<style>`과 `<script>`도 파일 안에 두고, 외부 라이브러리·CDN·빌드 도구·패키지 매니저는 쓰지 않습니다. 인터넷 없이 파일을 바로 열어도 동작해야 합니다.
- 저장은 **`localStorage`만** 씁니다 (서버 없음). 키:
  - `todos`: `{ id, text, category, priority, done, createdAt }` 배열. `category`는 `"work" | "personal" | "study"`, `priority`는 `"high" | "medium" | "low"`
  - `todoFilter`: `"all" | "work" | "personal" | "study"`
  - `todoTheme`: `{ mode: "system" | "light" | "dark", accent: "green" | "light-blue" | "indigo" | "pink" }`
  - 데이터가 없거나 깨져 있으면 빈 목록으로 시작합니다. 필드를 새로 추가할 때는 예전 데이터를 버리지 말고 `load()`에서 기본값을 채웁니다 (`withPriority()`가 예시: 중요도 없는 항목 → `"medium"`).
- 카테고리는 업무/개인/공부 3개, 중요도는 높음/보통/낮음 3개로 고정입니다.
- 사용자가 입력한 글자는 `innerHTML`이 아니라 `textContent`로 표시합니다.
- 휴대폰 폭(375px)에서도 레이아웃이 깨지거나 가로 스크롤이 생기면 안 됩니다.
- 글자 색은 배경 대비 WCAG AA(4.5:1) 이상으로 맞춥니다. 색을 바꾸면 대비를 다시 계산합니다.

## 코드 구조 (`index.html`의 `<script>`)

- **상태:** `todos`, `filter`(둘 다 저장됨), `editingId`(수정 중인 항목, 저장 안 함). 이 셋이 화면의 유일한 기준입니다.
- **흐름:** 상태를 바꾸는 함수(`addTodo`, `deleteTodo`, `toggleTodo`, `cyclePriority`, `commitEdit`, `setFilter`)는 마지막에 `update()`(= `save()` + `render()`)를 부릅니다. 저장할 필요 없는 변화(`startEdit`, `cancelEdit`)는 `render()`만 부릅니다. `render()` 밖에서 DOM을 조각조각 고치지 않습니다.
- **`render()`:** 목록 전체를 `replaceChildren()`으로 다시 만들고(필터 → 중요도 순 정렬, 같은 중요도는 배열 순서), 필터 버튼의 `aria-pressed`, 진행률, 수정 입력창 포커스까지 처리합니다. 매번 DOM이 새로 만들어지므로 목록 요소를 변수에 잡아 두면 안 됩니다.
- **이벤트:** 목록 이벤트는 모두 `#todo-list` 하나에 위임(delegation)하고 `.todo-item`의 `data-id`로 항목을 찾습니다.
- **수정 모드의 함정:** 수정 입력창은 `focusout`이면 저장되고, 저장하면 목록이 다시 그려집니다. 그래서 수정 중에 목록 안 버튼을 누르면 클릭이 사라질 수 있어, `mousedown`에서 `preventDefault()`로 blur를 막고 각 클릭 처리에서 `commitCurrentEdit()`로 먼저 저장합니다. 목록에 버튼을 새로 넣을 때 이 흐름을 따르세요. `commitEdit()`은 `editingId` 확인으로 중복 저장을 막습니다. 한글 조합 중 Enter는 `e.isComposing`으로 무시합니다.
- **테마는 할 일과 따로:** `theme` 상태는 `setTheme()` → `saveTheme()` → `applyTheme()`로만 바뀌고 `render()`와 무관합니다. `applyTheme()`는 `<html>`에 `data-theme`(시스템이면 속성을 지움)와 `data-accent`를 달고 설정 버튼의 `aria-pressed`를 맞춥니다. 깜빡임을 막으려고 `<head>`의 작은 스크립트가 같은 일을 먼저 하므로, 모드·테마 색 목록을 바꿀 때는 **`<head>` 스크립트, `MODES`/`ACCENTS` 상수, CSS의 `[data-accent]` 블록** 세 곳을 함께 고칩니다.

## 스타일 구조 (`<style>`)

- 디자인 기준은 `banksalad.md`(사용자 다운로드 폴더의 디자인 문서)의 **서비스 화면**입니다: 흰 바탕 + 쿨 그레이 글자 사다리, 유채색 액션은 테마 색 하나(기본 초록), 그림자 없이 연회색 면(`--surface-muted`)과 1px 선, 반경 16(주 면)·12(보조 면)·알약(상태). 홈 마케팅 셸의 옛 변수·리터럴, 로고·문구·화면 흐름은 가져오지 않습니다. 서체 스택은 Pretendard가 앞이지만 외부 웹폰트는 불러오지 않습니다(오프라인 규칙).
- **모드:** 라이트 값은 `:root`, 다크 값은 문서의 다크 짝으로 `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) }`와 `:root[data-theme="dark"]` **두 블록에 같은 값**이 들어 있습니다(시스템 다크 / 직접 고른 다크). 다크 값을 고칠 때는 두 블록을 함께 고칩니다.
- **테마 색:** `[data-accent]` 블록은 원시 단 `--a30`~`--a90`만 정하고, 모드 블록이 역할 변수로 옮깁니다: `--accent`(라이트 40 채움 + 흰 글자 / 다크 70 채움 + 진한 글자), `--accent-on`, `--accent-graphic`(진행 막대: 50 / 60), `--accent-weak`·`--accent-weak-text`([저장]: 90+40 / 30+70). 새 색을 넣을 때는 문서의 원시 램프에서 30·40·50·60·70·90을 가져오고, 라이트·다크 두 모드에서 대비를 다시 계산합니다.
- 문서 값 중 대비 미달인 것은 바꿔 씁니다: 라이트 주 버튼은 normal(50) 대신 strong(40) 채움(문서의 흰 글자 / green-normal은 3.04:1), 보조 글자는 `--text-muted`(text-neutral; text-alternative는 2.48:1이라 쓰지 않음), 다크 업무 색은 deep-blue-70 대신 80(배지 위 4.08:1 → 6.53:1).
- 테마 색은 카테고리 색(업무 deep-blue, 개인 orange, 공부 violet의 strong/weak 단)과 겹치지 않는 계열만 둡니다.
- 버튼의 호버·눌림은 색을 바꾸지 않고 `::after` 덮개(`--press` 색, 라이트 검정 4% / 다크 흰색 6%)로 처리합니다. 활성 필터 탭은 같은 `::after`를 아래 2px 막대로 씁니다.
- 색·간격·글꼴은 `:root` CSS 변수에 있습니다.
- 카테고리 색은 `[data-category]` / `[data-filter]` 속성 선택자가 `--c`(진한 색)와 `--c-soft`(연한 배경)로 넘겨 주고, 배지·왼쪽 띠·체크박스·필터 칩의 색 점이 이 두 변수만 씁니다. 카테고리 색을 바꿀 때는 `:root`의 `--work`, `--personal`, `--study` 계열만 고치면 됩니다.
- 중요도 색은 `.todo-priority[data-priority]`와 `--high` / `--medium` / `--low` 변수로 정합니다.
- 휴대폰 폭 규칙은 `@media (max-width: 480px)` 한 곳에 모여 있습니다.

## 실행 / 확인

빌드·린트·테스트 도구는 없고, 이 PC에는 Python·Node도 없습니다.

- 앱 내장 브라우저로 파일을 직접 열면 `data:` 주소가 되어 localStorage가 막힙니다. `.claude/launch.json`의 `todo` 설정으로 띄웁니다 (`.claude/serve.ps1`, PowerShell 정적 서버, http://localhost:8765). 직접 띄우려면:
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .claude/serve.ps1
  ```
- 스크립트 변수와 함수는 전역이라 브라우저 콘솔에서 `todos`, `addTodo(...)`, `setFilter(...)`, `render()` 등으로 바로 확인할 수 있습니다. 클릭 확인 도구의 요소 참조는 `render()` 뒤에 무효가 되므로 동작마다 다시 찾습니다.
- 확인이 끝나면 테스트 데이터를 `localStorage.clear()`로 지웁니다.
- 확인 기준: `PRD.md` 7장의 완료 기준, `STEPS.md` 4단계의 예외 상황.

## 저장소

Git 원격 `origin` → `https://github.com/tjeka97/day3_1.git`, 브랜치 `main`. 커밋 메시지는 한국어로 씁니다. 사용자에게는 한국어로 답변합니다.
