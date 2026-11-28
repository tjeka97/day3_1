# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

한 페이지짜리 할 일 관리 앱입니다. 요구사항은 `PRD.md`(기능 F1~F9, 데이터 구조, 완료 기준)에, 만드는 순서는 `STEPS.md`(뼈대 → 기능 → 디자인 → 점검)에 있습니다. 코드를 쓰기 전에 두 문서를 먼저 읽고, `STEPS.md`의 한 단계가 끝나면 해당 체크박스를 표시합니다.

진행 상황은 `STEPS.md`의 체크박스를 봅니다.

## 꼭 지킬 규칙 (PRD 기준)

- 모든 코드는 **`index.html` 파일 하나**에 넣습니다. `<style>`과 `<script>`도 파일 안에 두고, 외부 라이브러리·CDN·빌드 도구·패키지 매니저는 쓰지 않습니다. 인터넷 없이 파일을 바로 열어도 동작해야 합니다.
- 저장은 **`localStorage`만** 씁니다 (서버 없음). 키:
  - `todos`: `{ id, text, category, priority, done, createdAt }` 배열. `category`는 `"work" | "personal" | "study"`, `priority`는 `"high" | "medium" | "low"` (없으면 `"medium"`)
  - `todoFilter`: `"all" | "work" | "personal" | "study"`
  - 데이터가 없거나 깨져 있으면 빈 목록으로 시작합니다.
- 카테고리는 업무/개인/공부(work/personal/study) 3개로 고정이며, 사용자가 추가할 수 없습니다.
- 사용자가 입력한 글자는 `innerHTML`이 아니라 `textContent`로 표시합니다.
- 휴대폰 폭(375px)에서도 레이아웃이 깨지거나 가로 스크롤이 생기면 안 됩니다.

## 코드 구조 방향

상태 기반 렌더링입니다. `todos` 배열과 `filter` 값만이 기준 데이터입니다. 추가·삭제·체크·수정·필터 변경이 일어나면 상태를 바꾸고 → `save()`로 `localStorage`에 저장하고 → `render()`를 호출합니다. `render()`는 목록, 전체 진행률(`n/m 완료 (p%)` + 진행 막대), 카테고리별 완료 수를 한꺼번에 다시 그립니다. `render()` 밖에서 DOM을 조각조각 고치지 않습니다. 카테고리 색은 CSS 변수로 한 번만 정의하고 배지·필터 버튼·카테고리별 진행률에 같이 씁니다.

## 실행 / 확인

빌드·린트·테스트 도구는 없습니다. 앱 내장 브라우저는 파일을 `data:` 주소로 열어 localStorage가 막히므로, `.claude/launch.json`의 `todo` 설정(`.claude/serve.ps1`, PowerShell 정적 서버, http://localhost:8765)으로 띄워서 확인합니다. 이 PC에는 Python·Node가 없습니다. 확인 기준은 `PRD.md` 7장의 완료 기준과 `STEPS.md` 4단계의 예외 상황입니다.

## 저장소

Git 원격 `origin` → `https://github.com/tjeka97/day3_1.git`. 사용자에게는 한국어로 답변합니다.
