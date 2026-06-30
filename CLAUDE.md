# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 언어 및 커뮤니케이션 규칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

## 개발 커맨드

빌드 도구 없음. 브라우저에서 직접 열거나 간단한 로컬 서버를 사용한다.

```bash
# Windows — 기본 브라우저로 열기
start index.html

# 로컬 HTTP 서버 (선택, CORS 문제 발생 시)
python -m http.server 8080
# 이후 http://localhost:8080 접속
```

VS Code를 사용하는 경우 **Live Server** 확장(Go Live 버튼)으로 핫 리로드 개발이 가능하다.

## 아키텍처

`index.html` **단일 파일**로 전체 사이트가 구성된다. 별도의 빌드 단계나 외부 파일 없음.

### 파일 내부 구조

```
index.html
├── <head>
│   ├── Tailwind CSS Play CDN (cdn.tailwindcss.com)
│   └── <style> — 커스텀 CSS
│       ├── nav 스크롤 전환 (.nav-scrolled, .nav-active)
│       ├── 스크롤 애니메이션 ([data-animate] / .animate-in)
│       ├── 타임라인 라인 (.timeline-line::before)
│       ├── 모바일 메뉴 전환 (#mobile-menu.open)
│       └── 커스텀 스크롤바
├── <body>
│   ├── <nav id="main-nav"> — 고정 상단 내비게이션
│   ├── <main>
│   │   ├── #hero       — 히어로 (이니셜 아바타, 이름, 인용구, CTA)
│   │   ├── #about      — 기본 정보 + 하이라이트 카드
│   │   ├── #skills     — 기술스택 (Backend / Frontend / DB·Infra / Tools)
│   │   ├── #experience — 경력 타임라인 (최신순)
│   │   ├── #education  — 학력
│   │   ├── #certifications — 자격증
│   │   └── #intro      — 자기소개 + 3대 약속 카드
│   ├── <footer>
│   └── <script> — 바닐라 JS
└── </html>
```

### 스타일링 규칙

- **Tailwind Play CDN** 사용 — `bg-[#1a1a2e]` 같은 임의값(arbitrary values)을 빌드 없이 지원
- **다크 컬러 팔레트**:
  - 배경: `#1a1a2e` / 카드: `#16213e` / 포인트: `#0f3460` / 강조: `#e94560`
- Tailwind로 표현 불가한 패턴만 `<style>` 블록에 커스텀 CSS로 작성

### JavaScript 패턴

`<script>` 블록 내 바닐라 JS, 외부 라이브러리 없음. 주요 패턴:

- **IntersectionObserver** — nav 배경 전환, 스크롤 스파이, 섹션 페이드인 애니메이션
- **`[data-animate]` + `data-delay`** — 섹션 요소에 부착해 stagger 등장 효과 적용
- **`[data-hero-animate]`** — 히어로 입장 시퀀스 (`setTimeout` 캐스케이드)
- **`[data-nav-link]`** — 스크롤 스파이 대상 nav 링크 식별자

### 콘텐츠 수정 시 주의사항

- 경력 타임라인은 **최신순** (상단이 현재 재직처)
- 히어로 역할 칩과 footer는 현재 재직 정보와 일치해야 함
- 새 섹션 추가 시 `<nav>` 링크와 `[data-nav-link]` 속성을 함께 추가해야 스크롤 스파이가 동작함
