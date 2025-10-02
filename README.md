# 멘토 연결 플랫폼 (GitHub Pages 배포용)

이 패키지는 **정적 HTML**로 동작하는 멘토 리스트 웹앱입니다. Google Sheet → `opensheet.elk.sh` JSON API를 통해 데이터를 가져와 **검색/필터** 후 카드로 렌더링합니다.

## 파일 구성

- `index.html` — 앱 본문 (안전한 렌더링, 디바운스, 캐시, 오류/로딩 UI 포함)
- `.nojekyll` — GitHub Pages에서 Jekyll 처리를 비활성화(정적 파일 그대로 제공)

## 사전 준비

- Google Sheet가 **링크가 있는 모든 사용자에게 보기 권한**이어야 합니다.
- 시트 탭 이름(예: `설문지 응답 시트1`)은 URL에 **인코딩**되어 포함되어야 합니다. (본 파일에는 이미 인코딩된 URL이 들어있습니다.)

## 배포 방법 (GitHub Pages)

1. GitHub에서 새 리포지토리 생성 (Public)
2. 이 ZIP을 풀고, `index.html` 및 `.nojekyll`를 리포지토리에 업로드 (루트에 위치)
3. 리포지토리 → **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save
4. 잠시 후 생성되는 주소로 접속: `https://<username>.github.io/<repo>`

## URL/데이터 변경

- `index.html` 내 `SHEET_URL` 상수를 본인의 시트 URL로 바꾸면 됩니다.
- 시트 컬럼명(헤더)은 코드에서 사용하는 한글 키(예: `이름`, `직업`, `전공`, `소개`, `연락처`)와 **정확히 일치**해야 합니다.

## 보안/개인정보 주의

- 시트에 민감 정보(개인 전화, 이메일 등)를 직접 노출하는 경우, **최소한**으로 공개하거나 마스킹을 권장합니다.
- 외부 링크는 `rel="noopener noreferrer"`로 열리도록 처리되어 있습니다.

## 문제 해결

- 페이지는 열리는데 목록이 비어 있다면:
  - 시트 공유 범위가 Public인지 확인
  - 시트 탭 이름이 맞는지 확인 (URL 인코딩 주의)
  - 컬럼명이 코드의 키와 일치하는지 확인
- `소개: undefined` 같은 텍스트가 보인다면: 본 코드에는 기본값 처리(`정보 없음`)이 적용되어 있습니다.

행운을 빕니다! 🚀
