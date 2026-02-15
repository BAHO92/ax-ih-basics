# 레슨 2: 첫 수집 -- 실록에서 검색하기

> fathom으로 조선왕조실록에서 키워드 검색 수집을 해보고, JSONL 데이터 구조를 이해한다.

---

## 학습 목표

이 레슨을 마치면:
- fathom에 자연어로 수집 요청을 할 수 있다
- JSONL 파일을 열어서 기사 하나의 구조를 읽을 수 있다
- 번들(bundle) 폴더의 구성 요소를 이해한다

---

## Step 1: 실록에서 검색

fathom 준비 완료. 이제 진짜 사료를 수집해보자.

자연어 그대로 말하면 돼:

**프롬프트 예시**:
```
실록에서 이황 검색해줘
```

fathom이 3단계로 처리하는 걸 관찰해봐:

### 1단계: 의도 파싱

fathom이 네 말에서 핵심 정보를 뽑아내:
- 대상 DB: **실록** (sillok)
- 수집 방식: **키워드 검색** (query)
- 키워드: **이황**

### 2단계: Preflight (사전 확인)

건수를 먼저 확인하고 물어봐:

> "조선왕조실록에서 '이황' 검색(국역) 결과, 약 815건이 확인되었습니다.
> 수집을 진행하시겠습니까?"

여기서 "네" 하면 수집이 시작돼. 건수가 너무 많으면 이 단계에서 조건을 바꿀 수도 있어.

### 3단계: 실행 + 리포트

수집이 진행되고, 끝나면 결과를 보고해:

> "실록 크롤링 완료
>    총 대상: 815건
>    성공: 812건
>    실패: 3건
>    번들: ~/DB/bndl_20260216-1200--a1b2c3__i-hwang__src-sillok/"

데이터가 어디에 저장됐는지 확인해봐:

```bash
ls ~/DB/bndl_*/
```

> 815건은 실습치고 많아. 실제로는 `"실록에서 이황 검색해줘 3건만"` 처럼 limit을 걸어도 돼.

---

## Step 2: JSONL 파일 열어보기

수집된 데이터를 열어보자.

### 실제 수집 결과가 있는 경우

```bash
head -1 ~/DB/bndl_*/articles.jsonl | python3 -m json.tool
```

### fathom을 아직 못 돌린 경우

코스에 예시 데이터가 준비되어 있어:

```bash
head -1 modules/02-source-collection/examples/sample-sillok-articles.jsonl | python3 -m json.tool
```

### 필드 해부

출력된 JSON에서 핵심 필드를 하나씩 보자:

- `"id": "kma_10007027_003"` -- 기사 고유 번호. `kma`는 명종실록이라는 뜻이야.
- `"source": "sillok"` -- 어디서 수집했는지
- `"metadata"`:
  - `"title"` -- 기사 제목
  - `"sillok_name"` -- 어떤 실록인지 (명종실록)
  - `"date"` -- 날짜. `reign`(왕대), `year`(연), `month`(월), `day`(일), `ganzhi`(간지)
- `"original"`:
  - `"paragraphs"` -- 한문 원문. 문단별로 나뉘어 있어.
- `"translation"`:
  - `"paragraphs"` -- 국역. 마찬가지로 문단별.
- `"has_translation"` -- 국역이 있는지 (`true`/`false`)
- `"url"` -- 원본 사이트 링크. 클릭하면 실록 사이트로 갈 수 있어.
- `"footnotes"` -- 주석이 있으면 여기에 들어가
- `"crawled_at"` -- 언제 수집했는지

> 전체 필드 설명은 `references/jsonl-schema-guide.md`를 참고해.

---

## Step 3: 번들 구조 이해

수집 결과는 "번들(bundle)"이라는 폴더에 저장돼.

```
bndl_20260216-1200--a1b2c3__i-hwang__src-sillok/
├── articles.jsonl      -- 수집된 기사들 (한 줄 = 한 기사)
├── failed.jsonl        -- 실패한 기사 (있으면)
└── provenance.json     -- 수집 조건 기록
```

- **articles.jsonl**: 핵심 파일. 수집된 기사들이 한 줄에 하나씩 들어가 있어.
- **failed.jsonl**: 수집에 실패한 기사 목록. 네트워크 오류 등으로 실패할 수 있어.
- **provenance.json**: "이 데이터를 언제, 어떤 조건으로 수집했는지" 기록한 파일이야. 나중에 재현할 수 있게.

번들 폴더 이름도 정보를 담고 있어:
- `bndl_` -- 번들이라는 표시
- `20260216-1200` -- 수집 날짜와 시간
- `a1b2c3` -- 고유 ID
- `i-hwang` -- 검색 키워드 (slug)
- `src-sillok` -- 출처 DB

---

## Step 4: 정리

오늘 배운 패턴:

```
자연어 명령 → fathom 3단계 (파싱→확인→실행) → JSONL 번들
```

이 패턴은 어떤 DB에서든 같아. "실록에서 이황"이든 "문집에서 퇴계집"이든.

다음 레슨에서는 실록만 있는 게 아니라는 걸 보여줄 거야. 문집도 수집해보자.

---

## 체크포인트 -- 레슨 2 완료 조건

- [ ] 수집 결과 번들이 존재한다 (또는 예시 JSONL 파일을 확인했다)
- [ ] `python3 -m json.tool`로 JSONL 한 줄을 열어볼 수 있다
- [ ] 번들 구조(articles.jsonl, provenance.json)를 이해했다
