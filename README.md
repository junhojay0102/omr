# 📝 OMR 복습 체크판 (1권 도형 집중 마스터 60제)

문제집 **1권 도형 집중 마스터 60제(G-01 ~ G-60)** 의 1·2·3회독 오답을 눌러서 기록하는 OMR 체크판입니다.
정적 사이트 하나로 **웹(GitHub Pages) + 학습지원 APK 내장 화면 + 피클 직접 조회** 세 곳이 같은 `data/marks.json` 하나를 바라봅니다.

- 배포 주소: <https://junhojay0102.github.io/omr/>
- 문항 해설(연결): <https://junhojay0102.github.io/answer-plz/?q=G-08> — 각 문항 코드(`G-01`)를 누르면 해설이 새 탭으로 열립니다.
- 동기화 설정 바로 열기: <https://junhojay0102.github.io/omr/?sync=1>

## 사용법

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
    "wb1": {
      "title": "1권 도형 집중 마스터 60제",
      "marks": {
        "G-02": [1, 2],
        "G-08": [1]
      }
    }
  }
}
```

| 필드 | 설명 |
| --- | --- |
| `updated_at` | 마지막으로 원격에 커밋한 시각 (ISO 8601, UTC) |
| `workbooks.<id>.title` | 책 제목 |
| `workbooks.<id>.marks` | `{ "문항코드": [회독번호…] }` — 회독 번호는 `1`, `2`, `3` 오름차순. 마킹 없는 문항은 키를 생략 |

- 회독 번호는 숫자 `1|2|3` 배열(페이지는 문자열 `"1"`도 허용해 읽습니다).
- 2권 추가: `index.html`의 `WORKBOOKS`에 `wb2` 항목(제목·접두어·문항 수·챕터)을 넣고, `marks.json`의 `workbooks`에 `wb2`를 두면 됩니다. 기존 `wb1` 데이터는 그대로 보존됩니다.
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
| `omr.v1.<wb>.marks` | 이 기기의 마킹 JSON |
| `omr.v1.<wb>.base` | 마지막으로 확인한 원격 마킹 스냅샷 (3-way 병합용) |
| `omr.v1.<wb>.updatedAt` | 마지막 로컬 변경 시각 |
| `omr.v1.pat` | GitHub Fine-grained PAT (기기 브라우저에만, 커밋 금지) |

### 다른 기기/앱에서 읽기 (학습지원 APK · 피클)

- **읽기**: `https://junhojay0102.github.io/omr/data/marks.json` 를 GET (캐시가 신경 쓰이면 `?t=Date.now()`).
- **쓰기(선택)**: 같은 Contents API `PUT` (위와 동일 스키마, 직전 `sha` 필요).
- **토큰 없는 APK WebView**: 페이지 그대로 로드 → 마킹은 로컬 저장 → 하단 **📋 오답 번호 복사** 버튼으로 오답 목록을 클립보드에 복사해 전달.
- 브라우저 콘솔 디버그용: `window.OMR.getState()`, `window.OMR.buildCopyText()`, `window.OMR.reloadRemote()`.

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
