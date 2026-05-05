# RSS 화이트리스트 (실습 2 전용)

> Claude Code가 fetch 가능한 RSS는 본 문서에 명시된 URL만이다.
> 다른 RSS를 자체 판단으로 추가하지 않는다 (저작권/매체 차단/토큰 안전 이유).

## 강의 사용 5피드 (필수)

| # | 매체 | URL | 주제 | 한 큐 적합도 |
|---|------|-----|------|-------------|
| 1 | ITWorld Korea | `https://www.itworld.co.kr/rss` | 한국 IT/경제 일반 | ★★★ |
| 2 | AI타임스 | `https://www.aitimes.com/rss/allArticle.xml` | 한국 AI 일반 | ★★★ |
| 3 | 인공지능신문 | `https://www.aitimes.kr/rss/allArticle.xml` | 한국 AI 산업 | ★★★ |
| 4 | TechCrunch AI | `https://techcrunch.com/category/artificial-intelligence/feed/` | 글로벌 AI/스타트업 | ★★★ |
| 5 | YouTube (MKBHD) | `https://www.youtube.com/feeds/videos.xml?channel_id=UCBJycsmduvYEL83R_U4JriQ` | 글로벌 테크 제품 리뷰 | ★★ |

**예상 합계**: 5회 fetch / 합계 약 3-5초 / 토큰 ~50-90k 추가
**임원 매칭 점수**:
- LG 가전 DNA → 1, 5 (ITWorld 한국 경제, MKBHD 제품 리뷰)
- AI/반도체 트렌드 → 2, 3, 4 (AI타임스, 인공지능신문, TechCrunch)

## 부록 RSS (강의 중 폴백 전용)

> 강의 사용 5개 중 1개라도 5xx/timeout/파싱 실패 시 강사가 1:1로 교체.

| # | 매체 | URL | 폴백 대상 |
|---|------|-----|----------|
| A | The Verge | `https://www.theverge.com/rss/index.xml` | 글로벌 매체 다운 시 |
| B | Ars Technica | `https://feeds.arstechnica.com/arstechnica/index` | 글로벌 매체 2차 폴백 |

부록 외 RSS 추가 금지 (검증 못 한 매체는 강의 중 안전 보장 불가).

## 사용 주의사항

### 1. fetch는 1피드당 1회만
- WebFetch 호출은 5개 = 정확히 5회
- 같은 피드 재 fetch 절대 금지 (Sandbox 캐시로 충분)
- CLAUDE.md §11.4 자가 검증에서 강제

### 2. 본문 fetch 절대 금지
- RSS XML feed에서 `<item>`의 `title`, `description`, `pubDate`, `link`만 추출
- `link`가 가리키는 article URL은 절대 fetch 금지
- 본문이 필요한 듯 보여도 RSS의 `<description>` 필드만으로 카드 본문 생성

### 3. 매체 차단 위험 회피
- 26명이 동시에 5피드 호출 → 매체 입장에서 130 RPS 트래픽 → IP 차단 가능
- 좌석 5조 시간차 운영 SOP를 반드시 따름 (강의 자료 §7.8)
- Sandbox는 Anthropic 클라우드 IP에서 호출되므로 LG 사내망 IP는 차단되지 않으나, 매체측에서 Anthropic IP 자체를 차단할 수 있음 (드물지만 발생)

### 4. RSS XML 파싱 실패 시
- XML 파싱이 깨지면 (utf-8 BOM, 잘못된 escape 등) 해당 피드 1개만 스킵하고 나머지로 진행
- 5개 중 4개 이상 성공 시 진행, 3개 이하 성공 시 강사에게 신고

### 5. RSS 콘텐츠 저작권
- 본 실습 산출물은 사내 학습 용도로만 사용
- title + description + link 표시는 RSS 사용 약관 범위 내 (각 매체가 RSS로 공개)
- 외부 공개·블로그 게시·재배포 금지

## Cloud Sandbox 환경 주의사항

### 캐시 폴더 (`./.cache/rss/`)
- Sandbox 내부에 30분 TTL로 RSS XML을 저장 가능
- 파일명 패턴: `<host>_<YYYYMMDDHH>.xml` (예: `aitimes.com_20260508_14.xml`)
- 같은 세션 내 5분 이내 재호출 시 hit → 토큰 90% 절감
- Sandbox 세션 종료 시 캐시 폴더 자동 삭제 (영구 캐시 아님)

### Sandbox 외부 호출 IP
- Anthropic Cloud Sandbox는 Anthropic AWS IP에서 RSS 매체에 호출
- 사내망 차단 정책 영향 없음
- 일부 매체가 클라우드 IP 차단 정책을 가질 수 있음 → 폴백 부록 사용

### Sandbox 세션 수명
- idle 시간이 일정 시간 초과하면 종료
- 종료 후 재시작하면 repo 새로 clone + CLAUDE.md 새로 로드
- 수강생 산출물 보호: 만들자마자 다운로드

## 검증 일정 (강사 사전 작업)

| 시점 | 검증 행동 | 통과 기준 |
|------|----------|----------|
| 강의 1주일 전 | 5피드 모두 fetch + XML 파싱 + 카드 생성 풀 시연 | 200 OK + 8~12 카드 |
| 강의 1일 전 | 5피드 응답 시간·사이즈 재측정 | 정상 응답 |
| 강의 30분 전 | 5피드 200 OK 여부만 확인 | 모두 200 |
| 강의 중 1피드라도 5xx | 부록 A → B 순서로 교체 | 5피드 합계 정상 |
