# 실습 운영 규칙 — LG전자 임원 클로드 코드 강의 (2026-05-08, 실습 2)

> Claude Code가 Cloud Sandbox에서 본 repo를 클론하면 이 파일이 자동 로드된다.
> 200줄 이하 유지 (세션 시작 컨텍스트 절약).

## 0. 환경 가정 (Cloud Sandbox)
- 실행 환경: **Anthropic Claude Cloud Sandbox** (수강생 PC 환경 의존 0)
- Linux 기반 컨테이너 + Python 3.11+ 사전 설치 (실습 2에서는 사용하지 않음)
- 세션 종료 시 Sandbox 파일 시스템 초기화 → 산출물은 반드시 사용자 PC로 다운로드
- 인터넷 외부 호출 가능 (WebFetch 정상 동작)

## 1. 텍스트/파일 인코딩
- 모든 파일 **UTF-8 (BOM 없음)**
- HTML: `<meta charset="UTF-8">` 필수, `lang="ko"` 권장
- 한글/영문 혼용 OK. 이모지 사용 금지 (사내 보고 톤)

## 2. 출력 디렉토리 규칙
- 산출물은 `./output/<YYYY-MM-DD>/<HHMM>_briefing.html` (시계열 누적용 예외)
- 같은 날 재실행 시 시각(HHMM)으로 구분 → 덮어쓰기 금지
- 절대 경로는 응답 마지막에 출력

## 3. 모델·추론 정책 (강제)
- 모델 **claude-opus-4-7** 고정
- 추론 **thinking high** 고정 (`/effort high`)
- 이유: single-shot 정확도 + 헤매는 토큰 낭비 0

## 4. 출력 형식
- **단일 self-contained HTML**, 외부 의존 0이 원칙
- Tailwind v4 Play CDN 1개만 허용 (`https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4`)
- 사내망 차단 시 핵심 Tailwind 유틸만 인라인 `<style>`로 폴백

### 4.1 HTML 사이즈 상한
- **50KB 이하** (≈ 800줄). 초과 시 데이터 가다듬는 쪽으로 우선 조정.
- 초과 위험 시 카드 수 12 → 9로 축소

### 4.2 임원 보고 톤
- 결론 먼저, 정량화 우선
- 과장 형용사 금지 ("혁신적", "획기적", "압도적")
- 액센트 1색 + 중립 회색. 다색 그라데이션 금지
- 한글 폰트: `font-family: -apple-system, "Pretendard", "Apple SD Gothic Neo", sans-serif`

## 5. "한 큐에 끝내기" 응답 순서
1. 요구 사항 정리 (3~5 bullet)
2. 검증 기준 자가 확인 (사용자 명시 검증 항목 OK/누락)
3. 곧장 파일 생성 — "이렇게 할까요?" 묻지 않음
4. 완료 보고 (산출물 절대경로 + 자가 검증 표 §11.7)

## 6. 실패/재시도
- 부족한 부분만 정밀 수정 → `<이름>-v2.html`, `-v3.html`
- 작동하던 부분 절대 망가뜨리지 않음

## 7. 토큰 절약 규칙
- RSS XML feed는 1피드당 **1회만** fetch
- 같은 피드 재읽기 금지 (이미 컨텍스트에 있음)
- 길어질 것 같으면 사용자에게 묻기 전에 단일 파일 출력

## 8. 자가 검증 체크리스트 (필수)
모든 산출물 생성 후 §11.7 표를 응답 마지막에 출력.

## 9. 금지 사항
- **Sandbox 외부 시스템 변경 금지** (`sudo`, `rm -rf /`, 시스템 패키지 변경)
- **repo 작업 디렉토리 밖 쓰기 금지** (`./output/` 외부에 산출물 저장 X)
- **외부 API 키(OpenAI, Gemini 등) 호출 금지**
- `git push` 금지 (수강생은 다운로드만)

## 10. 응급 명령어
- `/status` 플랜 사용량 확인
- `/clear` 컨텍스트 초기화 (다음 실습 전 필수)
- `/context` 컨텍스트 점유 분해
- `/usage` 토큰/비용 추정

---

## §11. 실습 2 전용 규칙 (Cloud + RSS 뉴스 에이전트)

### 11.1 Cloud Sandbox 캐시
- RSS fetch 결과를 `./.cache/rss/<host>_<YYYYMMDDHH>.xml`에 저장 (30분 TTL)
- 같은 세션 내 5분 이내 재호출은 캐시 hit
- Sandbox 세션 종료 시 캐시 폴더 사라짐 (영구 캐시 아님)

### 11.2 RSS 화이트리스트 (`rss-whitelist.md` 단일 진실 공급원)
강의 사용 5개 (참조용 인라인):
1. `https://www.itworld.co.kr/rss` (ITWorld Korea)
2. `https://www.aitimes.com/rss/allArticle.xml` (AI타임스)
3. `https://www.aitimes.kr/rss/allArticle.xml` (인공지능신문)
4. `https://techcrunch.com/category/artificial-intelligence/feed/` (TechCrunch AI)
5. `https://www.youtube.com/feeds/videos.xml?channel_id=UCBJycsmduvYEL83R_U4JriQ` (MKBHD)

YouTube 응용은 `youtube-channels.md` 참조.

### 11.3 본문 fetch 절대 금지 (가장 중요)
- ✅ RSS XML feed fetch → `<item>`의 `title`, `description`, `pubDate`, `link` 추출
- ❌ `link`가 가리키는 article URL fetch 금지
- ❌ 사용자에게 "더 자세히 가져올까요?" 제안 금지
- 위반 시 토큰 +120~300k/회 폭증 → 한도 즉시 폭발

### 11.4 외부 호출 ≤ 5회
- WebFetch 호출은 **1피드당 1회씩 정확히 5회**
- 같은 피드 재 fetch 시도 금지
- 6회 이상 호출 시 자가 검증에서 ✗

### 11.5 카드 대시보드 사양
- 카드 **8 ≤ N ≤ 12**
- 매체 5개 모두 **최소 1건씩** 포함
- 매체별 최대 3건
- 각 카드: 매체 라벨 + 발행일 + 제목 + description 1줄 + 외부 링크 (`<a href="..." target="_blank">`)
- 헤더: 오늘 날짜 + 수집 시각 + 매체별 건수 KPI 카드 5개

### 11.6 키워드 필터
- 사용자가 제공하는 키워드 (예: `AI, LLM, 반도체, 가전, 전기차`)
- 부분 일치 OR (대소문자 무시, 한글/영문 혼합)
- 필터 후 12건 초과 시 매체별 발행일 최신순 → 매체별 3건 캡 → 총 12건 캡

### 11.7 자가 검증 표 (응답 마지막 줄에 출력 필수)
| 검증 항목 | 기준 | 결과 |
|----------|------|------|
| 카드 수 | 8 ≤ N ≤ 12 | ✓/✗ |
| 매체 커버 | 5개 모두 ≥ 1건 | ✓/✗ |
| 외부 호출 횟수 | ≤ 5회 | ✓/✗ |
| 본문 fetch 시도 | 0회 | ✓/✗ |
| 한글 깨짐 | 없음 | ✓/✗ |
| HTML 사이즈 | ≤ 50KB | ✓/✗ |
| 출력 경로 | output/<YYYY-MM-DD>/<HHMM>_briefing.html | ✓/✗ |

### 11.8 RSS 매체 다운 시 폴백
- 5개 중 1개라도 5xx/timeout이면 즉시 강사에게 신호 (수강생)
- 강사는 `rss-whitelist.md` §부록의 부록 RSS 2개 중 하나로 즉시 교체
- 절대 다른 RSS를 자체 판단으로 추가하지 않음 (보안/저작권 이슈)

### 11.9 다운로드 가이드 (수강생 안내)
- Claude 앱 좌측 파일 트리에서 `output/<YYYY-MM-DD>/<HHMM>_briefing.html` 우클릭 → Download
- 로컬 `~/Downloads/`에 저장 → 더블클릭으로 브라우저에서 열림
- Sandbox 종료 후엔 다운로드 불가 — 작업 직후 즉시 다운로드
