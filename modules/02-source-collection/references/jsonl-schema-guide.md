# JSONL 스키마 가이드

> fathom이 수집한 사료 데이터의 구조를 설명하는 참고 문서야.

---

## JSON이 뭐야?

JSON은 데이터를 정리하는 형식이야. 사전(dictionary)이랑 비슷해 — "이름표: 내용" 쌍으로 이루어져 있어.

```json
{
  "title": "무진육조소",
  "author": "이황",
  "year": 1568
}
```

- `"title"` → 이름표 (키)
- `"무진육조소"` → 내용 (값)
- 중괄호 `{}`로 감싸고, 쉼표로 구분해

값 안에 또 다른 묶음을 넣을 수도 있어:

```json
{
  "metadata": {
    "title": "무진육조소",
    "date": {
      "reign": "명종",
      "year": 23
    }
  }
}
```

배열(목록)은 대괄호 `[]`로 표현해:

```json
{
  "paragraphs": ["첫 번째 문단", "두 번째 문단"]
}
```

---

## JSONL이 뭐야?

JSONL = JSON Lines. **한 줄에 하나의 기사**가 들어가는 형식이야.

```
{"id": "kma_10007027_003", "title": "이황이 상소를 올리다", ...}
{"id": "kma_10010022_002", "title": "이기가 이황이 죄가 없음을 아뢰다", ...}
{"id": "kma_10108016_002", "title": "이황에게 관직을 제수하다", ...}
```

- 파일 하나에 여러 기사가 들어감
- 각 줄이 독립된 JSON이라 한 줄만 읽어도 완전한 데이터야
- fathom의 수집 결과 파일이 `articles.jsonl`인 이유가 이거야

---

## fathom v3.1 공통 필드

어떤 DB에서 수집하든 이 필드들은 항상 있어:

| 필드 | 설명 | 예시 |
|------|------|------|
| `schema_version` | 스키마 버전 | `"3.1"` |
| `id` | 기사 고유 ID | `"kma_10007027_003"` |
| `source` | DB 출처 | `"sillok"`, `"sjw"`, `"itkc"` |
| `metadata.title` | 기사 제목 | `"이황이 상소를 올리다"` |
| `metadata.date` | 날짜 정보 | reign, year, month, day, ganzhi |
| `original.paragraphs` | 한문 원문 | 문단 배열 |
| `translation.paragraphs` | 국역 | 문단 배열 |
| `has_translation` | 국역 존재 여부 | `true` 또는 `false` |
| `footnotes` | 주석 | 주석 번호, 용어, 설명 |
| `url` | 원본 사이트 URL | 웹 주소 |
| `crawled_at` | 수집 시각 | ISO 8601 형식 |
| `appendix` | DB별 확장 필드 | 아래 참고 |

### metadata.date 구조

날짜는 이렇게 생겼어:

```json
{
  "reign": "명종",
  "year": 0,
  "month": 7,
  "day": 27,
  "ganzhi": "정해",
  "article_num": 3
}
```

- `reign`: 왕대 (명종, 선조, 인조 등)
- `year`: 재위 연도 (즉위년 = 0)
- `ganzhi`: 간지 (정해, 갑자 등)
- `article_num`: 같은 날 몇 번째 기사인지

---

## DB별 차이

같은 v3.1 스키마인데 DB마다 metadata에 고유 필드가 있어.

### 실록 (sillok)

| 필드 | 설명 |
|------|------|
| `metadata.sillok_name` | 실록 이름 (명종실록, 선조실록 등) |
| `metadata.volume` | 권수 |
| `metadata.page_info.taebaek` | 태백산사고본 쪽 정보 |
| `metadata.page_info.gukpyeon` | 국편영인본 쪽 정보 |

### 문집 (itkc)

| 필드 | 설명 |
|------|------|
| `metadata.dci` | ITKC 고유 식별자 |
| `metadata.seo_myeong` | 서명 (문집 이름) |
| `metadata.gwon_cha` | 권차 |
| `metadata.mun_che` | 문체 (서, 소, 시, 기 등) |
| `metadata.author` | 저자 |

### 승정원일기 (sjw)

| 필드 | 설명 |
|------|------|
| `metadata.western_year` | 서기 연도 |
| `metadata.chinese_era` | 중국 연호 |

---

## 왜 이 구조인가?

세 가지 이유야:

1. **일관성**: 어떤 DB에서 수집하든 기본 구조가 같아. 실록 기사든 문집 기사든 같은 방식으로 다룰 수 있어.
2. **재현성**: `crawled_at`이랑 번들의 `provenance.json`에 수집 조건이 기록돼. 나중에 "이 데이터를 언제, 어떤 조건으로 모았지?" 확인할 수 있어.
3. **확장성**: `appendix` 필드로 DB별 특수 정보를 추가할 수 있어. 기본 구조를 깨지 않으면서 확장하는 거지.
