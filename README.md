# 📝 OMR 체크판 · 1권 도형 60제 + 과학·국어 채점 세트

문제집 **1권 도형 집중 마스터 60제(G-01 ~ G-60)** 의 1·2·3회독 오답을 눌러서 기록하는 OMR 체크판입니다.
여기에 더해 **종이 학습지로 푼 뒤 바로 마킹·채점하는 시험 세트 2종**이 같은 페이지의 탭으로 들어 있습니다.
정적 사이트 하나로 **웹(GitHub Pages) + 학습지원 APK 내장 화면 + 피클 직접 조회** 세 곳이 같은 `data/marks.json` 하나를 바라봅니다.

- 배포 주소: <https://junhojay0102.github.io/omr/>
- 문항 해설(연결): <https://junhojay0102.github.io/answer-plz/?q=G-08> — 각 문항 코드(`G-01`, `SC101`, `KR101`)를 누르면 해설이 새 탭으로 열립니다.
- 종합 학습실 도형과 **양방향 연동**: 1권 도형 60제의 `1·2·3회독` 체크가 종합 학습실 `geom/`(`문항 도형 60` 탭)과 같은 데이터(`data/marks.json` wb1 · 공유 localStorage)로 실시간 동기화됩니다. 각 `G-xx` 행의 **`개념 cxxx`** 칩을 누르면 <https://junhojay0102.github.io/study-lab/geom/?card=cxxx> 로 그 개념 카드(예: `G-04` → `c107 평행선과 닮음`)가 바로 열립니다. (단순 바로가기 링크 버튼은 없앴습니다.)
- 동기화 설정 바로 열기: <https://junhojay0102.github.io/omr/?sync=1>

## 탭 · 세트 구성

| 탭 | id | 코드 | 구성 | 방식 |
| --- | --- | --- | --- | --- |
| 1권 도형 60제 | `wb1` | `G-01`~`G-60` | 60제 · Ch.1~3 | 회독(1·2·3) 오답 마킹 |
| 과학 개념 30제 *(기본 목록 숨김)* | `sc101` | `SC101`~`SC130` | 6단원 × 5문항 · 4지선다 | 답안 마킹 → 채점 (1~4번 버블) |
| 국어 비문학 12제 *(기본 목록 숨김)* | `kr101` | `KR101`~`KR115` (서술형 `KR104/108/112/116`) | 4세트 × 객관식 3 + 서술형 1 | 객관식 12문항 채점 + 서술형 AI 첨삭 링크 |

### 숨김 세트 — `hidden: true` (2026-12-20)

- `sc101`(과학 중1)과 `kr101`(국어 비문학)은 `WORKBOOKS` 정의에 `"hidden": true` 플래그만 붙어 있어, 기본 탭 목록(`#wbTabs`)에는 **1권 도형 60제만** 보입니다(탭 줄 자체가 숨겨짐).
- 데이터·동기화는 그대로입니다: `data/marks.json`의 `sc101`·`kr101` 항목, 3-way 병합/커밋 대상(`docWorkbookIds`), 정답·해설 링크 모두 유지됩니다.
- 직접 링크 `?wb=sc101` / `?wb=kr101` 로 열면 그대로 렌더링되고, 그때만 현재 세트 탭이 `wb1`(1권 도형 60제) 탭과 함께 표시됩니다. `wb1` 탭을 누르면 기본 화면(탭 줄 숨김)으로 돌아갑니다.
- 새 세트를 기본 목록에서 숨기려면 `EXAM_WORKBOOKS`(또는 `WORKBOOKS`) 항목에 `"hidden": true`만 추가하면 됩니다. `work/study-integration/build_omr_data.py`도 `sc101`·`kr101`에 `hidden: True`를 생성합니다.

### 과학 중1 개념 1회독 (30제) — `?wb=sc101`

- 종이 학습지 `downloads/과학_중1_개념1회독_학습지_30제.pdf`의 1~4번 선택지 그대로 **1~4번 버블**을 눌러 답을 찍고 아래 **✅ 채점하기**를 누릅니다.
- 채점하면 상단에 **점수(맞음/30 · %)**, 맞음·틀림·점수 카드, 틀린 문제·미응답 목록이 뜨고, 각 행에 ○/✕/–와 함께 틀린 답(빨강)·정답(초록 점선)이 표시됩니다.
- 필터: `전체 30` / `틀린 문제만` / `맞은 문제만` / `안 푼 문제`. **📋 결과 복사**로 점수·틀린 문제 목록을 텍스트로 복사할 수 있습니다.
- 채점 후 답을 바꾸면 바로 재채점돼요. **초기화**는 두 번 누르면 이 세트의 답안·채점을 지웁니다.

### 국어 탈내신 비문학 (객관식 12제) — `?wb=kr101`

- 4세트(롤스·쿤·카너먼·벤야민) × 객관식 3문항(`KR101/102/103`, `KR105/106/107`, `KR109/110/111`, `KR113/114/115`)을 1~4번 버블로 찍어 채점합니다.
- 각 세트 끝에 **서술형 카드**(`KR104`·`KR108`·`KR112`·`KR116`)가 붙어 있어요. 코드를 누르면 `answer-plz`의 모범 답안·채점 기준이 열리고, **📝 AI 첨삭 →** 버튼은 `https://junhojay0102.github.io/study-lab/?code=KR104` (종합 학습실) 로 연결됩니다(서술형은 자동 채점 대상이 아닌 4문항으로 표시).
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

### 하단 액션 바 — 페이지 배경 위에 떠 있는 카드 (2026-12-20)

- 예전에는 `.bottom-bar` 가 화면 바닥까지 꽉 차는 흰 막대(`--paper`, `position: fixed; bottom: 0`)여서, 학습지원 앱의 둥근 하단 탭 바 모서리·틈 뒤로 흰색이 비쳐 보였다("하단 탭 흰색" 제보).
- 지금은 `.bottom-bar` 배경을 투명하게 두고 버튼 묶음 `.bottom-inner` 만 모서리 16px·테두리·그림자가 있는 흰 카드로 띄운다. 카드 주변과 탭 바 모서리 뒤는 페이지 배경(`--bg` 크림색 / 다크모드)이 그대로 보인다.
- 띄우는 높이 `--bar-lift`: 일반 모바일 브라우저는 `10px + env(safe-area-inset-bottom)`, 학습지원 앱(WebView UA 에 `StudySupport/`)은 `36px` — v1.5.0+ 오버레이 탭 바가 웹뷰 아래 20dp와 「해설」 원 돌출(10dp)을 덮으므로 그 위로 뜬다.
- `.wrap` 하단 여백·토스트 위치도 `var(--bar-lift)` 만큼 같이 늘려 마지막 행(G-60)까지 카드 위로 스크롤된다. 버튼 동작·`data/marks.json` 동기화는 그대로.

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
| `workbooks.<id>.marks` | `{ "문항코드": [회독번호…] }` — 회독 번호는 `1`, `2`, `3` 오름차순. 마킹 없는 문항은 키를 생략 (`wb1` 전용 · `markLww` 의 켬 투영) |
| `workbooks.wb1.markLww` | `{ "G-04": { "1": { "v": 0\|1, "t": ms } } }` — 회독별 타임스탬프 LWW. 해제는 tombstone(`v:0`), 더 새 `t` 우선, 같은 `t` 면 켬 우선. `markLww` 없는 옛 `marks` 는 `{v:1,t:0}` 으로 시드. 종합 학습실 `geom/` 과 같은 규칙(`study-lab/geom/geom-omr.js`) |
| `workbooks.<id>.answers` | 시험 세트(`sc101`·`kr101`)의 `{ "문항코드": 1~4 }` 선택 답안. 채점은 클라이언트가 내장 정답으로 계산하고, 답안만 동기화합니다 |

- 회독 번호는 숫자 `1|2|3` 배열(페이지는 문자열 `"1"`도 허용해 읽습니다). 시험 세트 답안은 1~4 정수이며, 3-way 병합에서 같은 문항을 양쪽에서 바꾼 경우 이 기기 값을 우선합니다.
- 2권 추가: `index.html`의 `WORKBOOKS`에 `wb2` 항목(제목·접두어·문항 수·챕터)을 넣고, `marks.json`의 `workbooks`에 `wb2`를 두면 됩니다. 시험 세트는 `type: 'exam'` + `chapters[].items[{code,no,answer,topic}]`(+ 국어는 `essay`) 구조이며, 과학·국어 데이터는 `work/study-integration/build_omr_data.py`가 `study-lab` JSON에서 생성합니다. 기존 `wb1` 데이터는 그대로 보존됩니다.
- 조회: `https://junhojay0102.github.io/omr/data/marks.json` (정적 파일)

## GitHub 실시간 동기화

1. 페이지를 열면 `data/marks.json?t=<timestamp>` 를 불러와 이 기기의 `localStorage`와 병합합니다.
   - **wb1(1권 도형 60제)**: 회독별 타임스탬프 **LWW**(`markLww`) — 더 새 `t` 우선, 해제는 tombstone(`v:0`), 같은 `t` 면 켬 우선. 종합 학습실 `geom/`(`study-lab/geom/geom-omr.js`)과 같은 규칙·같은 공유 localStorage 키(`omr.v1.wb1.markLww`·`omr.v1.wb1.marks`)를 씁니다. `marks` 배열은 `markLww` 의 켬 투영으로 항상 같이 맞춰집니다.
   - **시험 세트(sc101·kr101)**: 기존 3-way 병합(마지막으로 확인한 원격 스냅샷 `base`·이 기기·지금 원격, 동시 변경은 합집합/이 기기 우선) 그대로.
   - 한쪽에서만 켠/푼 회독은 다른 쪽 기기·`geom/` 탭에도 그대로 이어집니다(같은 오리진 `storage` 이벤트 + 열 때 pull).
2. 상단 **⚙️ 동기화** (또는 `?sync=1`)에서 GitHub **Fine-grained PAT**를 저장하면, 마킹을 바꿀 때마다 800ms 디바운스 후 GitHub Contents API로 커밋합니다.
   - `PUT https://api.github.com/repos/junhojay0102/omr/contents/data/marks.json` (`branch: gh-pages` — Pages가 서빙하는 브랜치에 바로 커밋)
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
| `omr.v1.<wb>.marks` | 이 기기의 마킹 JSON (`wb1` · `markLww` 의 투영) |
| `omr.v1.<wb>.markLww` | `{ v:1, rounds:{ "G-04": { "1": {v,t} } }, updatedAt }` — 회독별 LWW (종합 학습실 `geom/` 과 같은 키를 공유) |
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
| `english.html` | (리다이렉트) `https://junhojay0102.github.io/english/` 로 이동 — 영어 허브·함보카는 [`junhojay0102/english`](https://github.com/junhojay0102/english) 저장소로 분리됨 |
| `vocab.html` | (리다이렉트) `https://junhojay0102.github.io/english/vocab.html` 로 이동 — 함보카는 `junhojay0102/english` 저장소 |
| `data/marks.json` | 마킹 데이터 (3박자가 함께 읽는 파일) |
| `app-config.json` | 안드로이드 앱 `학습지원.apk`가 읽는 원격 설정 (탭 순서·라벨·시작 URL) |
| `.nojekyll` | GitHub Pages가 Jekyll 처리 없이 정적 파일을 그대로 서빙 |

## 원격 설정 — `app-config.json`

`학습지원.apk`는 실행할 때 `https://junhojay0102.github.io/omr/app-config.json`을 받아 하단 탭 순서·라벨·시작 주소를 정한다.
APK를 다시 만들지 않고 이 파일만 고쳐 푸시하면 앱의 탭 구성이 바뀐다(앱은 마지막으로 받은 설정을 캐시하고, 실패하면 내장 기본값을 쓴다).

```json
{
  "version": 5,
  "tabs": [
    {"id": "c15", "label": "C15", "url": "https://junhojay0102.github.io/c15-printer/"},
    {"id": "omr", "label": "OMR", "url": "https://junhojay0102.github.io/omr/"},
    {"id": "answer", "label": "해설", "url": "https://junhojay0102.github.io/answer-plz/", "featured": true, "default": true},
    {"id": "english", "label": "영어", "url": "https://junhojay0102.github.io/english/"},
    {"id": "lab", "label": "종합 학습", "url": "https://junhojay0102.github.io/study-lab/"}
  ]
}
```

- `tabs` 배열 순서 = 앱 하단 탭 순서. 5탭이라 3번째 `해설`(index 2)이 정확히 가운데 큰 동그라미가 된다.
- `id` — `c15`·`answer`·`omr`·`lab`은 앱이 따로 다루는 고정 id(C15 BLE, 해설 강조, OMR 당겨서 새로고침 제외, 종합 학습실). `english`는 `junhojay0102.github.io` 도메인(HTTPS)이라 id·라벨·URL만 주면 앱이 그대로 받아들인다(하단 바는 글자 라벨 방식이라 id별 아이콘 매핑 없음). 예전 `hyp`·`darakwon` 탭은 `english` 허브 하나로 합쳐졌다.
- 5번째 탭 라벨은 `종합 학습`(v5, 2026-12-23 `국어·과학` → `종합 학습실` 개명) — 5탭 360dp에서 13sp 로 잘리지 않는다(6탭이어도 54dp ≥ 53.95dp). APK 내장 기본 라벨(`TabConfig.defaults()`)은 `국어·과학`이므로 오프라인 폴백까지 바꾸려면 APK 재빌드가 필요하다.
- `featured: true` — 그 탭을 앱에서 강조(대표 탭)로 표시.
- `default: true` — 앱을 켰을 때 처음 열리는 기본 탭(한 탭에만 지정).
- 설정을 바꾸면 `version`을 올려 둔다(앱이 변경을 알아보기 쉽게).

## 📚 함보카 VoCat×FSRS 95% 영단어 — `junhojay0102/english` 로 분리

`english.html` 영어 허브와 함보카(`vocab.html`·`vocab.js`·`vocab.css`·`data/hamboka.json`·`assets/poca/*`)는 이제 별도 저장소 **`junhojay0102/english`** 에 있습니다.

- 영어 허브: <https://junhojay0102.github.io/english/>
- 함보카 단어장: <https://junhojay0102.github.io/english/vocab.html>
- 예전 주소 `omr/english.html` · `omr/vocab.html` 은 위 주소로 자동 리다이렉트됩니다(meta refresh + `location.replace` + 수동 링크).
- `localStorage` 키(`omr_vocab_v1`·`study_lab_poca_v1`·`study_lab_time_v1`·`omr.v1.pat`)는 같은 오리진(`junhojay0102.github.io`)이라 그대로 공유됩니다.
- 진척도 자동 동기화(`sync.js` → `study-lab/data/progress.json`)는 `english`·`study-lab` 저장소에 들어 있습니다.

## 동작 확인 (로컬)

```bash
python3 -m http.server 8000   # 이 폴더에서 실행 → http://localhost:8000/
```

## 배포

- GitHub Pages 소스는 **`gh-pages` 브랜치 루트**입니다. (GitHub App 연결에 Pages 설정 API 권한이 없어 `gh-pages` 푸시로 자동 활성화했기 때문 — `answer-plz`·`c15-printer`와 같은 방식)
- **데이터 브랜치도 `gh-pages`**: 체크판·종합 학습실 도형 탭의 저장(`PUT …/contents/data/marks.json`)이 `branch: gh-pages`로 커밋하므로, 체크하면 별도 배포 단계 없이 수십 초 안에 공개 URL에 반영됩니다. (`main`의 `data/marks.json`은 코드 미러일 뿐 자동 갱신되지 않음)
- 코드를 수정할 때는 **`gh-pages`에서 작업해 그대로 푸시**합니다(`data/marks.json`은 최신 마킹이므로 건드리지 않기). `main`은 코드 미러로, 필요할 때 `gh-pages`를 머지해 맞춥니다(마킹이 두 브랜치에 다르면 `gh-pages` 쪽 `data/marks.json`을 유지).
- ⚠️ `git push origin main:gh-pages`처럼 `main`을 그대로 덮어쓰면 `gh-pages`에 쌓인 최신 마킹이 `main`의 옛 값으로 되돌아갑니다 — 쓰지 마세요.
