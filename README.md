# LG전자 임원 Claude Code 실습 2 — 데일리 뉴스 에이전트

![Claude Code](https://img.shields.io/badge/Claude%20Code-Sandbox-D97757?style=flat-square)
![Status](https://img.shields.io/badge/status-2026--05--08-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Audience](https://img.shields.io/badge/audience-LG%20Executives-A50034?style=flat-square)

> **내 관심 키워드 데일리 뉴스 브리핑을 single-shot 1회로.**

---

## 실습 목표

- 검증된 RSS 화이트리스트만으로 매일 아침의 뉴스 정리 루틴을 자동화한다.
- 키워드 기반 필터링·요약·시각화까지 single-shot 프롬프트 한 번으로 끝내는 워크플로우를 체험한다.
- 류재철 사장님의 "테트리스 가시성" 컨셉 — 정보가 한눈에 읽히는 카드 그리드 — 을 직접 만들어 본다.

---

## 무엇을 하는가

검증된 RSS 5피드 + 사용자가 지정한 관심 키워드를 입력하면, Claude Code가 RSS XML을 자동으로 fetch 하고 키워드 매칭 기사만 추려 한국어로 요약한 뒤, 다크 테마 카드 대시보드 HTML을 단번에 생성합니다. 매일 아침 30분이 걸리던 뉴스 정리를 약 90초로 압축하는 것이 목표입니다.

---

## 결과물 형태

- **다크 테마 카드 그리드 HTML** — 데스크톱 3열, 모바일 1열 반응형
- **각 카드 구성** — 매체 뱃지, 기사 제목, 한국어 2~3문장 요약, 발행시각, 원문 보기 버튼
- **상단 KPI 카드 5개** — 매체별 수집 건수 한눈에 파악
- **하단 자가 검증 표** — 출처 100% / 키워드 매칭률 / 매체 중복 방지 / 외부 호출 ≤5회 등 품질 지표
- **카드 8~12장 분량** — 한 화면에서 흐름이 끊기지 않는 적정 밀도

---

## Quick Start (Cloud Sandbox)

1. **Claude Desktop App 실행** — 좌측 상단 모델 선택에서 Sandbox 모드 진입
2. **본 repo 연결** — Sandbox 패널에서 `joonlab/lge-claude-code-2-news-agent-2026-05-08-test` 클론
3. **CLAUDE.md 확인** — Sandbox가 자동으로 프로젝트 컨텍스트를 로드하는지 확인
4. **관심 키워드 준비** — 예시: `AI`, `반도체`, `가전`, `전기차` 중 본인 관심사 1~4개 선정
5. **시연 프롬프트 입력** — 강사가 제공하는 single-shot 프롬프트를 그대로 붙여넣기
6. **`output/` 폴더의 HTML 파일을 브라우저로 열어 확인**

> Sandbox 환경에서 RSS fetch가 가능하므로 별도 API 키가 필요하지 않습니다.

---

## 폴더 구조

```
├── README.md
├── CLAUDE.md
├── LICENSE
├── rss-whitelist.md       # 검증된 RSS 5개 + 부록
├── youtube-channels.md    # YouTube 채널 ID 화이트리스트
├── .gitignore
└── output/                # 결과물 저장 (.gitkeep)
```

---

## 사전 준비물

- **Claude Desktop App** (최신 버전)
- **Claude Pro / Max 구독**
- **인터넷 연결** — Sandbox 환경에서 RSS XML fetch 수행
- (선택) 본인이 평소 즐겨 보는 매체나 관심 키워드 메모

---

## 참고 문서

- [`CLAUDE.md`](./CLAUDE.md) — 에이전트 행동 규칙·금지 동작·single-shot 워크플로우 정의
- [`rss-whitelist.md`](./rss-whitelist.md) — 검증된 RSS 5개 피드 목록 및 부록 매체
- [`youtube-channels.md`](./youtube-channels.md) — YouTube 채널 ID 화이트리스트

---

## Data Sources

본 실습은 다음 5개 매체의 공개 RSS 피드를 사용합니다:

- **ITWorld Korea**
- **AI타임스**
- **인공지능신문**
- **TechCrunch AI**
- **YouTube** (예: MKBHD 등 화이트리스트 채널)

각 매체의 RSS 사용 약관에 따릅니다. 본 실습 산출물은 **사내 학습 용도로만 사용**하며, **외부 공개·재배포는 금지**됩니다.

---

## License

- **코드 / 문서**: [MIT License](./LICENSE)
- **RSS 콘텐츠**: 각 매체의 저작권 정책을 따릅니다.

---

## 문의

- **주관**: LG전자 인재육성팀
- **강사**: 박준 (joonlab) / CMDS_JoonLab
