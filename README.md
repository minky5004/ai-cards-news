# ai-cards-news

📎 [Notion 정리](https://app.notion.com/p/3e47b7516d7c818bb42fc37a77e7ed06)

![파이프라인 테스트](https://github.com/minky5004/ai-cards-news/actions/workflows/test.yml/badge.svg)

> AI 뉴스를 하루 한 번 모아 카드 이미지로 만들고 웹사이트에 올리는 일까지, **사람 손 없이** 도는 파이프라인

**[minky5004.github.io/ai-cards-news](https://minky5004.github.io/ai-cards-news/)** — 2027-01-01 까지
매일 예약 발행 · 정적 사이트 · 첫 접속부터 즉시

뉴스를 사람이 고르면 하루만 쉬어도 기록이 끊기고, 손댄 날이 섞이면 정말 자동으로 도는지 보여 줄 수 없다. 그래서
수집부터 배포까지 예약 하나에 묶었다. **2026-07-28 ~ 09-02 의 예약 실행 37회 중 33회가 사람 개입 없이 끝났고, 빠진
날은 없다.** 중간에 끊긴 네 번의 원인은 Pages 배포 시간 초과, 기사 본문에 든 키 모양 문자열 때문에 막힌 푸시, 하루 밀린
날짜 표기, LLM 한도 소진이다.

<p>
  <img src="docs/screenshots/home.webp" width="520" alt="홈 — 오늘 발행 캐러셀">
</p>

<sub>2026-09-01 자 실제 발행분 — 캐러셀·확대·전환 전부 라이브러리 없이 CSS 와 스크립트로</sub>

## 파이프라인

| 단계 | 하는 일 | 산출물 |
| --- | --- | --- |
| `ingest` | RSS · Hacker News 수집 · 주제 필터 · 클러스터링 · 스코어링 | `raw.json` |
| `extract` | 원문 본문 · og:image | `articles.json` |
| `copy` | Gemini 카피라이팅 | `cards.json` `usage.json` |
| `idea` | 그날 기사에서 사업 아이디어 1건 · HN 검색 중복 판정 | `ideas.json` |
| `render` | 헤드리스 Chromium 촬영 | `cards/NN.webp` `idea.webp` |
| `deploy` | `workflow_call` 로 직접 호출 | GitHub Pages |

단계 사이의 경계는 파일뿐 — 독립 실행·테스트·교체 가능 · 완료 판정도 산출물 존재 · 재실행은 실패한
단계부터. 파이프라인(Java)과 웹(Astro)의 언어가 달라도 이음매 없는 구조.

값이 왜 그 값인지는 `config/pipeline.yaml` 주석에 — 채택값에 더해 격자 탐색에서 **기각한 값**의
결과까지 그 자리에.

## 기술 스택

| 구분 | 기술 |
|---|---|
| Language | Java 25 |
| Pipeline | Gradle · Jackson(JSON · YAML) · Rome(RSS) · readability4j + jsoup(본문 추출) |
| LLM | Gemini 무료 티어 — 하루 20회 한도가 모델별 · 카피 5 와 아이디어 1 을 다른 모델로 |
| Render | Playwright 헤드리스 Chromium → WebP(webp-imageio) · 카드 규격 1080×1350 |
| Web | Astro 7 정적 빌드 · 캐러셀 · 확대 · View Transitions 전부 라이브러리 없이 |
| Test | JUnit 5 · 253개 — 넣은 테스트는 코드를 일부러 깨뜨려 실패 확인 |
| Build · CI | Gradle wrapper · GitHub Actions · GitHub Pages |

## 실행

JDK 25 필요 · Gradle 은 wrapper 동봉 · 카피 · 아이디어에 `GEMINI_API_KEY`.

```bash
git clone https://github.com/minky5004/ai-cards-news.git && cd ai-cards-news
echo 'GEMINI_API_KEY=발급받은키' > .env
./gradlew run --args="config"                        # 설정 먼저 검증
./gradlew run --args="ingest  --date 2026-09-01"     # --date 생략 시 KST 오늘
./gradlew run --args="extract --date 2026-09-01"
./gradlew run --args="copy    --date 2026-09-01"
./gradlew run --args="idea    --date 2026-09-01"
./gradlew run --args="render  --date 2026-09-01"     # → content/2026-09-01/cards/
```

각 단계의 입력은 앞 단계 산출물 · `--force` 없이는 기존 산출물 보존. 사이트는 별도로.

```bash
cd web && pnpm install
pnpm dev      # → http://localhost:4321/ai-cards-news/
```

## 구조

```
ai-cards-news/
├── .github/workflows/   예약 실행 · 파이프라인 테스트 · 타입 검사 · Pages 배포
├── config/              소스 목록 · 스코어 가중치 · 임계값 — 튜닝 대상
├── prompts/             LLM 프롬프트 — 카피 톤의 단일 출처
├── templates/           카드 HTML/CSS — 생김새의 단일 출처
├── assets/fonts/        카드에 심어 보내는 한글 폰트 (러너에 부재)
├── content/<날짜>/       날짜별 산출물 — 완성된 날짜만 커밋 · 정적 빌드 입력
├── pipeline/src/main/java/com/aicards/news/pipeline/
│   ├── ingest/          수집 · 주제 필터 · 클러스터링
│   ├── score/           화제성 스코어링 · 항목별 기여도 기록
│   ├── extract/         원문 본문 · og:image · 실패 시 같은 클러스터 다른 매체로 폴백
│   ├── copy/  idea/     Gemini 호출 — 카드 카피 · 사업 아이디어
│   ├── render/          헤드리스 Chromium 촬영
│   └── config/ schema/  설정 로딩 · 산출물 스키마
└── web/src/             카드를 싣는 정적 사이트 (Astro)
```
