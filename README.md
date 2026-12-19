# 📝 OMR 체크판 · 1권 도형 60제 + 과학·국어 채점 세트

문제집 **1권 도형 집중 마스터 60제(G-01 ~ G-60)** 의 1·2·3회독 오답을 눌러서 기록하는 OMR 체크판입니다.
여기에 더해 **종이 학습지로 푼 뒤 바로 마킹·채점하는 시험 세트 2종**이 같은 페이지의 탭으로 들어 있습니다.
정적 사이트 하나로 **웹(GitHub Pages) + 학습지원 APK 내장 화면 + 피클 직접 조회** 세 곳이 같은 `data/marks.json` 하나를 바라봅니다.

- 배포 주소: <https://junhojay0102.github.io/omr/>
- 문항 해설(연결): <https://junhojay0102.github.io/answer-plz/?q=G-08> — 각 문항 코드(`G-01`, `SC101`, `KR101`)를 누르면 해설이 새 탭으로 열립니다.
- 동기화 설정 바로 열기: <https://junhojay0102.github.io/omr/?sync=1>

## 탭 · 세트 구성

| 탭 | id | 코드 | 구성 | 방식 |
| --- | --- | --- | --- | --- |
| 1권 도형 60제 | `wb1` | `G-01`~`G-60` | 60제 · Ch.1~3 | 회독(1·2·3) 오답 마킹 |
| 과학 개념 30제 | `sc101` | `SC101`~`SC130` | 6단원 × 5문항 · 4지선다 | 답안 마킹 → 채점 (1~4번 버블) |
| 국어 비문학 12제 | `kr101` | `KR101`~`KR115` (서술형 `KR104/108/112/116`) | 4세트 × 객관식 3 + 서술형 1 | 객관식 12문항 채점 + 서술형 AI 첨삭 링크 |

### 과학 중1 개념 1회독 (30제) — `?wb=sc101`

- 종이 학습지 `downloads/과학_중1_개념1회독_학습지_30제.pdf`의 1~4번 선택지 그대로 **1~4번 버블**을 눌러 답을 찍고 아래 **✅ 채점하기**를 누릅니다.
- 채점하면 상단에 **점수(맞음/30 · %)**, 맞음·틀림·점수 카드, 틀린 문제·미응답 목록이 뜨고, 각 행에 ○/✕/–와 함께 틀린 답(빨강)·정답(초록 점선)이 표시됩니다.
- 필터: `전체 30` / `틀린 문제만` / `맞은 문제만` / `안 푼 문제`. **📋 결과 복사**로 점수·틀린 문제 목록을 텍스트로 복사할 수 있습니다.
- 채점 후 답을 바꾸면 바로 재채점돼요. **초기화**는 두 번 누르면 이 세트의 답안·채점을 지웁니다.

### 국어 탈내신 비문학 (객관식 12제) — `?wb=kr101`

- 4세트(롤스·쿤·카너먼·벤야민) × 객관식 3문항(`KR101/102/103`, `KR105/106/107`, `KR109/110/111`, `KR113/114/115`)을 1~4번 버블로 찍어 채점합니다.
- 각 세트 끝에 **서술형 카드**(`KR104`·`KR108`·`KR112`·`KR116`)가 붙어 있어요. 코드를 누르면 `answer-plz`의 모범 답안·채점 기준이 열리고, **📝 AI 첨삭 →** 버튼은 `https://junhojay0102.github.io/study-lab/?code=KR104` 로 연결됩니다(서술형은 자동 채점 대상이 아닌 4문항으로 표시).
- 채점 결과 복사 텍스트에는 객관식 점수·틀린 문제와 함께 서술형 4문항 안내가 포함됩니다.

## 1권 도형 OMR 사용법

- 회독 칸(1 · 2 · 3)을 누르면 즉시 `localStorage`에 저장돼요.
- 상단 필터 칩: `전체 60제` / `틀린 문제만` / `1회독 오답` / `2회독 오답` / `3회독 오답`
- 상단 카운트: 1회독 · 범규 / 2회독 · 수빈 / 3회독 · 휴닝카이
- 하단 **📋 오답 번호 복사**: 지금 체크한 오답을 아래 형식의 텍스트로 복사합니다. 채팅에 붙여넣으면 오답 시험지(라벨)를 뽑을 수 있어요.

```
[1권 도형 집중 마스터 60제 · OMR 오답 현황]
1회독(범규): G-02, G-08
2회독(수빈): G-08
3회독(휴닝카이): 없음
전체 오답(2문제): G-02, G-08
```

- 하단 **초기화**: 두 번 누르면 이 책의 마킹을 전부 지웁니다(토큰이 있으면 원격에도 반영).

## 데이터 구조 — `data/marks.json`

```json
{
  "updated_at": "2026-12-17T00:00:00Z",
  "workbooks": {
    "wb1": { "title": "1권 도형 집중 마스터 60제", "marks": { "G-02": [1, 2] } },
    "sc101": { "title": "과학 중1 개념 1회독 (30제)", "marks": {}, "answers": { "SC101": 4, "SC102": 4 } },
    "kr101": { "title": "국어 탈내신 비문학 (객관식 12제)", "marks": {}, "answers": { "KR101": 4 } }
  }
}
```

| 필드 | 설명 |
| --- | --- |
| `updated_at` | 마지막으로 원격에 커밋한 시각 (ISO 8601, UTC) |
| `workbooks.<id>.title` | 책 제목 |
| `workbooks.<id>.marks` | `{ "문항코드": [회독번호…] }` — 회독 번호는 `1`, `2`, `3` 오름차순. 마킹 없는 문항은 키를 생략 (`wb1` 전용) |
| `workbooks.<id>.answers` | 시험 세트(`sc101`·`kr101`)의 `{ "문항코드": 1~4 }` 선택 답안. 채점은 클라이언트가 내장 정답으로 계산하고, 답안만 동기화합니다 |

- 회독 번호는 숫자 `1|2|3` 배열(페이지는 문자열 `"1"`도 허용해 읽습니다). 시험 세트 답안은 1~4 정수이며, 3-way 병합에서 같은 문항을 양쪽에서 바꾼 경우 이 기기 값을 우선합니다.
- 2권 추가: `index.html`의 `WORKBOOKS`에 `wb2` 항목(제목·접두어·문항 수·챕터)을 넣고, `marks.json`의 `workbooks`에 `wb2`를 두면 됩니다. 시험 세트는 `type: 'exam'` + `chapters[].items[{code,no,answer,topic}]`(+ 국어는 `essay`) 구조이며, 과학·국어 데이터는 `work/study-integration/build_omr_data.py`가 `study-lab` JSON에서 생성합니다. 기존 `wb1` 데이터는 그대로 보존됩니다.
- 조회: `https://junhojay0102.github.io/omr/data/marks.json` (정적 파일)

## GitHub 실시간 동기화

1. 페이지를 열면 `data/marks.json?t=<timestamp>` 를 불러와 이 기기의 `localStorage`와 **3-way 병합**합니다.
   - 마지막으로 확인한 원격 스냅샷(`base`), 이 기기 마킹(`local`), 지금 원격(`remote`)을 비교해 양쪽 변경을 합칩니다.
   - 양쪽이 같은 문항을 동시에 바꾼 경우에만 회독을 합집합(union)으로 보존합니다.
2. 상단 **⚙️ 동기화** (또는 `?sync=1`)에서 GitHub **Fine-grained PAT**를 저장하면, 마킹을 바꿀 때마다 800ms 디바운스 후 GitHub Contents API로 커밋합니다.
   - `PUT https://api.github.com/repos/junhojay0102/omr/contents/data/marks.json`
   - 커밋 메시지 예: `OMR 체크 업데이트 (1회독 3 · 2회독 1 · 3회독 0)`
   - 409(다른 커밋과 충돌)이면 원격을 다시 읽어 병합한 뒤 최대 3회까지 재시도합니다.
3. 상단 상태 배지: `동기화됨 ✓` / `동기화 중...` / `로컬만 저장됨` (+ 실패 시 `동기화 실패`)
4. 토큰이 없어도 로컬 저장, 필터, **오답 번호 복사**는 그대로 동작합니다.

### Fine-grained PAT 만들기 (이 저장소 Contents 권한만)

1. GitHub → Settings → Developer settings → Fine-grained personal access tokens → **Generate new token**
2. **Repository access** → Only select repositories → `junhojay0102/omr`
3. **Repository permissions** → **Contents** → `Read and write` (나머지는 그대로)
4. 만료일을 정하고 Generate → 만든 토큰을 체크판 상단 `⚙️ 동기화`에 붙여넣기

> 토큰은 그 브라우저의 `localStorage`(`omr.v1.pat`)에만 저장되며 저장소에는 절대 커밋되지 않습니다.
> 토큰을 지우려면 `⚙️ 동기화` → **토큰 삭제**.

### 로컬 저장 키 (`localStorage`, 이 사이트 origin 한정)

| 키 | 내용 |
| --- | --- |
| `omr.v1.<wb>.marks` | 이 기기의 마킹 JSON (`wb1`) |
| `omr.v1.<wb>.base` | 마지막으로 확인한 원격 마킹 스냅샷 (3-way 병합용) |
| `omr.v1.<wb>.answers` | 이 기기의 시험 답안 JSON (`sc101`·`kr101`) |
| `omr.v1.<wb>.baseAnswers` | 마지막으로 확인한 원격 답안 스냅샷 |
| `omr.v1.<wb>.graded` | 시험 세트 채점 결과 표시 여부(`1`) |
| `omr.v1.<wb>.updatedAt` | 마지막 로컬 변경 시각 |
| `omr.v1.pat` | GitHub Fine-grained PAT (기기 브라우저에만, 커밋 금지) |

### 다른 기기/앱에서 읽기 (학습지원 APK · 피클)

- **읽기**: `https://junhojay0102.github.io/omr/data/marks.json` 를 GET (캐시가 신경 쓰이면 `?t=Date.now()`).
- **쓰기(선택)**: 같은 Contents API `PUT` (위와 동일 스키마, 직전 `sha` 필요).
- **토큰 없는 APK WebView**: 페이지 그대로 로드 → 마킹은 로컬 저장 → 하단 **📋 오답 번호 복사** 버튼으로 오답 목록을 클립보드에 복사해 전달.
- 브라우저 콘솔 디버그용: `window.OMR.getState()`(marks·answers·graded), `window.OMR.buildCopyText()`, `window.OMR.gradeNow()`, `window.OMR.reloadRemote()`.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 체크판 본체 (정적 1파일, 빌드 없음) — 크림 종이·코랄 레드 OMR UI, 다크모드 대응 |
| `english.html` | 4번째 `영어` 탭 허브 — HYP English·다락원 MP3로 바로 가는 모바일 카드 UI (인라인 CSS, 다크모드 대응) |
| `data/marks.json` | 마킹 데이터 (3박자가 함께 읽는 파일) |
| `app-config.json` | 안드로이드 앱 `학습지원.apk`가 읽는 원격 설정 (탭 순서·라벨·시작 URL) |
| `.nojekyll` | GitHub Pages가 Jekyll 처리 없이 정적 파일을 그대로 서빙 |

## 원격 설정 — `app-config.json`

`학습지원.apk`는 실행할 때 `https://junhojay0102.github.io/omr/app-config.json`을 받아 하단 탭 순서·라벨·시작 주소를 정한다.
APK를 다시 만들지 않고 이 파일만 고쳐 푸시하면 앱의 탭 구성이 바뀐다(앱은 마지막으로 받은 설정을 캐시하고, 실패하면 내장 기본값을 쓴다).

```json
{
  "version": 4,
  "tabs": [
    {"id": "c15", "label": "C15", "url": "https://junhojay0102.github.io/c15-printer/"},
    {"id": "omr", "label": "OMR", "url": "https://junhojay0102.github.io/omr/"},
    {"id": "answer", "label": "해설", "url": "https://junhojay0102.github.io/answer-plz/", "featured": true, "default": true},
    {"id": "english", "label": "영어", "url": "https://junhojay0102.github.io/omr/english.html"},
    {"id": "lab", "label": "국어·과학", "url": "https://junhojay0102.github.io/study-lab/"}
  ]
}
```

- `tabs` 배열 순서 = 앱 하단 탭 순서. 5탭이라 3번째 `해설`(index 2)이 정확히 가운데 큰 동그라미가 된다.
- `id` — `c15`·`answer`·`omr`·`lab`은 앱이 따로 다루는 고정 id(C15 BLE, 해설 강조, OMR 당겨서 새로고침 제외, 국어·과학). `english`는 `junhojay0102.github.io` 도메인(HTTPS)이라 id·라벨·URL만 주면 앱이 그대로 받아들인다(하단 바는 글자 라벨 방식이라 id별 아이콘 매핑 없음). 예전 `hyp`·`darakwon` 탭은 `english` 허브 하나로 합쳐졌다.
- `featured: true` — 그 탭을 앱에서 강조(대표 탭)로 표시.
- `default: true` — 앱을 켰을 때 처음 열리는 기본 탭(한 탭에만 지정).
- 설정을 바꾸면 `version`을 올려 둔다(앱이 변경을 알아보기 쉽게).

## 동작 확인 (로컬)

```bash
python3 -m http.server 8000   # 이 폴더에서 실행 → http://localhost:8000/
```

## 배포

- GitHub Pages 소스는 **`gh-pages` 브랜치 루트**입니다. (GitHub App 연결에 Pages 설정 API 권한이 없어 `gh-pages` 푸시로 자동 활성화했기 때문 — `answer-plz`·`c15-printer`와 같은 방식)
- 수정할 때는 두 브랜치에 같이 푸시합니다:

```bash
git push origin main && git push origin main:gh-pages
```

## 📚 함보카 VoCat×FSRS 95% 영단어 — `vocab.html`

`english.html` 영어 허브의 **함보카 단어장 (FSRS 95%)** 카드로 진입하는 영단어 앱. 클래스카드 폴더 [함보카 01](https://www.classcard.net/folder/841573)(junhojay, DAY 01~30 · 30세트 · **1,202카드**)를 `data/hamboka.json`에 전부 파싱해 두었다(세트별 카드 수 = 원본 폴더 `data-cnt`와 100% 일치).

- 구성: `vocab.html` + `vocab.js` + `vocab.css` + `data/hamboka.json` + `assets/poca/*.webp`(포카 조각 팝업용 사본, study-lab 원본과 동일 — 시즌 1 5장 + 시즌 2 `s2-*.webp` 5장) — 외부 CDN·외부 이미지 없음, 라이트/다크 자동.
- **핵심 로직(`window.VocabCore`)**: `FSRS`(FSRS-4.5 가중치, `R(t,S)=(1+19/81·t/S)^-0.5`, 목표 `R=0.95`, Again/Hard/Good/Easy → D·S 갱신, 다음 복습을 시험일 전으로 클램핑) · `Plan`(시험일 D-N, 오늘 새 단어 수 = `ceil(미학습/(D-1))`, 오늘 복습 큐, D-1/D-Day 약점 스캔 수, 하루 Good 가정 타임라인 시뮬레이션, 과부하·달성 가능 경고) · `Poca`(study-lab 공유).
- **학습 모드 6종**: ① 플래시카드(탭 뒤집기·스와이프: ←모름 / 알음→, 4단계 즉시 FSRS·다음 간격 미리보기) ② 4지선다(영↔한 전환·예문 힌트·오답 즉시 해설) ③ 예문 빈칸(실제 예문의 굴절형까지 `______`, 4지선다/직접 입력) ④ 받아쓰기(뜻·해석·빈칸 예문 → 철자 입력, 첫 글자 힌트, 대소문자 무시·오타 1글자 허용 옵션) ⑤ 깜빡이(단어→뜻→예문 자동 순환 + Web Speech TTS en-US/ko-KR, 속도·반복 조절, TTS 미지원 기기도 시각 동작) ⑥ 실전 모의시험(10/20/전체, 객관식+빈칸+스펠 혼합, 타이머, 점수표, **틀린 단어만 즉시 재시험**).
- **투바투 포카 조각 공유**: 같은 오리진의 `localStorage` 키 `study_lab_poca_v1`을 study-lab `poca.js` v2와 **정확히 같은 스키마**로 직접 읽고 쓴다 — 정답 누적 **20개마다 1조각**(`awardedQuestions.ENG_STREAK_1`, `ENG_STREAK_2` …, 기존 `SC101`·`KR104` 키 보존). 멤버 확률 범규40(N)·태현25(N+)·수빈20(R)·연준10(SR)·휴닝카이5(SSR)로 먼저 뽑고, 해당 멤버의 시즌 1/2 카드 중 하나를 고른다(한쪽 시즌만 미완성이면 그 시즌 70%·완성 쪽 30%, 같으면 50/50). **총 10장**(시즌 1 `Perfect Storm` + 시즌 2 `7TH YEAR: 가시덤불에 잠시 바람이 멈췄을 때`), 같은 카드 4조각=1장 완성, 완성 카드에 조각이 더 나오면 `dup`(여분 중복)+1 → 4개 모으면 ✨ 스페셜 홀로그램 업그레이드 or 🔁 원하는 카드 1조각 교환(바인더에서). 상단 미니 진행 바 `포카 조각까지 X/20` + 조각 팝업(시즌 배지 `S1`/`S2`·중복/스페셜 안내) + study-lab 바인더 링크.
- **저장(포카 v2)**: `study_lab_poca_v1` = `{ v:2, pieces:{cardId:0..4}, dup:{cardId:n}, special:{cardId:true}, awardedQuestions:{...}, completedCount, history }` — v1 데이터는 자동 마이그레이션(4조각 초과분 → `dup` 보존).
- **저장**: `localStorage` `omr_vocab_v1` = `{v, examDate, selected[], cards{cardId:{state,S,D,reps,lapses,last,due}}, customSets[], poca:{streak}, pref, stats}`.
- **새 단어장 가져오기**: 텍스트/CSV(단어, 뜻, 예문, 해석) 모달 → `customSets[]`에 저장하고 DAY 목록에 추가.
- **단위·UI QA**: `vocab.js`는 `if (typeof module !== "undefined") module.exports = VocabCore`로 Node에서도 FSRS·Plan·Poca 순수 테스트 가능. 360px QA 스크린샷은 `downloads/omr-vocab-qa/`.
- 공신폰 실기기 확인 항목: TTS 음성 패키지(영어·한국어 음성 팩) 설치 여부에 따라 깜빡이 발음이 달라짐 — 미지원이면 안내 문구를 띄우고 시각 깜빡이만 동작.
