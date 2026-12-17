# ai-papers

**SentryRadar AI 논문 아카이브**(`https://sentryradar.github.io/ai-papers/`) 저장소입니다. 현재 가장 최신 논문 **3편**(2026-12-17)이 정리·등록되어 있습니다.

## 수록 논문 (3편)

- `posts/20261217-agentecho.html` — More Agents, More Echo (`arXiv:2612.24280`)
- `posts/20261217-dualstreamvideo.html` — Dual Stream Visual Perception for High-Frame-Rate Video Understanding (`arXiv:2612.21727`)
- `posts/20261217-flex.html` — Thanks for Failing: Better Test-Time Search from Wrong Attempts (`arXiv:2612.21487`)

## 배포 방법 (GitHub 웹 UI)

1. `sentryradar` 조직에 공개 저장소 `ai-papers`를 생성합니다.
2. 이 폴더 안의 모든 파일과 폴더(`index.html`, `posts/`, `assets/`)를 `main` 브랜치에 업로드합니다.
3. **Settings → Pages → Deploy from a branch** → `main` / `/ (root)`로 설정합니다.

## 새 논문 추가 방법

1. `posts/` 안의 기존 HTML 파일을 복사해 `posts/YYYYMMDD-slug.html`로 저장합니다.
2. 제목, 한 줄 요약, `arXiv` 링크, 본문 요약, 원문 기반 **핵심 장점 / 한계 및 주의점** 카드를 채웁니다.
3. `index.html`의 `PAPERS` 배열 맨 위에 `tags: ["LLM", "추론"]` (최대 2개 태그 권장) 형식으로 항목 객체를 추가하고 `sentryradar.github.io/sitemap.xml`에 URL을 등록합니다.

## Google AdSense 설정

- 광고 슬롯은 글 본문 최하단(핵심 장점 및 한계점 카드 아래)과 목록 최하단에만 조용히 배치되어 있으며, 승인 전까지는 `.ad-slot`에 의해 숨겨져 있습니다.
- 승인 후 `.ad-slot`에 `is-active` 클래스를 추가하고 주석 안의 `<ins class="adsbygoogle">` 코드를 활성화하세요.
