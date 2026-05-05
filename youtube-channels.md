# YouTube 채널 화이트리스트 (실습 2 응용)

> 실습 2의 RSS 5피드 외에, 응용 시간(Phase 3)에 사용 가능한 YouTube 채널 RSS 화이트리스트.
> YouTube는 채널별로 RSS를 공식 제공하므로 별도 API 키 없이 fetch 가능.

## 화이트리스트 채널 5개

| # | 채널 | Channel ID | 주제 | 임원 매칭도 |
|---|------|-----------|------|------------|
| 1 | MKBHD (Marques Brownlee) | `UCBJycsmduvYEL83R_U4JriQ` | 글로벌 테크 제품 리뷰 | LG 가전 ★★★ |
| 2 | Two Minute Papers | `UCbfYPyITQ-7l4upoX8nvctg` | AI 논문 2분 요약 | AI/딥테크 ★★★ |
| 3 | AI Explained | `UCNJ1Ymd5yFuUPtn21xtRbbw` | LLM/AI 트렌드 분석 | AI 임원 브리핑 ★★★ |
| 4 | Lex Fridman Podcast | `UCSHZKyawb77ixDdsGog4iWA` | AI/물리/철학 인터뷰 | 사상·인문 융합 ★★ |
| 5 | 안될공학 (Cliche-life) | `UCYbQ29S0qRowtsCQNelpu_w` | 한국어 IT/AI 분석 | 한국 임원 친화 ★★★ |

> Channel ID는 공개 정보. 변동 시 §"채널 ID 찾는 법"으로 재확인.

## RSS URL 패턴

YouTube는 채널별 RSS를 다음 패턴으로 공식 제공:

```
https://www.youtube.com/feeds/videos.xml?channel_id=<CHANNEL_ID>
```

예시:
- MKBHD: `https://www.youtube.com/feeds/videos.xml?channel_id=UCBJycsmduvYEL83R_U4JriQ`
- 안될공학: `https://www.youtube.com/feeds/videos.xml?channel_id=UCYbQ29S0qRowtsCQNelpu_w`

각 RSS는 채널의 **최근 15개 영상**의 다음 정보를 제공:
- `<title>` — 영상 제목
- `<published>` — 발행 시각 (ISO 8601)
- `<link>` — 영상 URL
- `<media:description>` — 영상 설명 (있으면)
- `<media:thumbnail>` — 썸네일 URL

## 채널 ID 찾는 법

YouTube 채널 ID는 URL이나 채널명만 봐서는 알 수 없는 경우가 많다 (커스텀 핸들 `@xxx`).

### 방법 1 — 채널 페이지에서 직접 (가장 확실)
1. YouTube에서 원하는 채널 페이지 진입
2. 페이지 URL 확인:
   - `youtube.com/channel/UCxxxxxxxxxxx` → 뒤의 `UC...` 부분이 채널 ID
   - `youtube.com/@handle` → 채널 ID 안 보임. 방법 2로
3. 채널 페이지 우측 상단 **공유 (Share)** → "**채널 링크 복사**" → URL의 `UC...` 부분

### 방법 2 — 페이지 소스에서 검색 (커스텀 핸들 채널)
1. 채널 페이지에서 우클릭 → **페이지 소스 보기**
2. `Ctrl+F` (또는 `Cmd+F`) 로 `"channelId":"UC` 검색
3. 검색 결과의 `UC...` 24자 문자열이 채널 ID

## 사용 가이드 (Phase 3 응용)

### 한 큐 흐름의 차이점 (RSS 뉴스와 비교)
- **공통**: 5개 fetch / 본문 fetch 금지 / 카드 대시보드 / self-contained HTML
- **차이 1**: 카드에 썸네일 이미지 포함 (`<media:thumbnail>` URL을 `<img src="...">`로)
- **차이 2**: 발행일 7일 이내만 (RSS는 보통 24~48시간이지만 YouTube는 영상 빈도가 낮음)
- **차이 3**: 채널별 최대 2개 (영상 길이 = 임원 시간 비용 → 절제)

## 사용 주의사항

### 1. 본문(자막/스크립트) fetch 절대 금지
- YouTube 영상 페이지는 1개당 +500KB+ → 토큰 폭발 즉시 발생
- youtube-dl, yt-dlp 등 외부 도구 호출 금지 (Sandbox 표준 환경)
- RSS의 `<media:description>` 필드만으로 카드 본문 생성

### 2. 썸네일 이미지 자체는 다운로드하지 않음
- `<img src="https://i.ytimg.com/vi/.../...jpg">` 형태로 외부 URL만 참조
- 이미지 fetch 시 토큰 늘어나지 않음 (브라우저가 직접 로드)

### 3. 채널 ID 변경
- 일반 채널은 ID 영구 불변
- 채널 삭제·정지 시 RSS 404 → 즉시 다른 채널로 교체 (강사 판단)

### 4. 응용 시간에만 사용
- Phase 3 (40~55분) 자유 응용에서만 사용
- Phase 1, 2는 RSS 5피드 (rss-whitelist.md)만 사용
- 한 세션에서 RSS + YouTube 둘 다 호출하면 외부 호출 10회 → 토큰 위험. 필요시 `/clear` 후 분리.
