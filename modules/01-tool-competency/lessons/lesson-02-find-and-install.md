# 레슨 2: 남의 스킬 가져다 쓰기

## 학습 목표

이 레슨을 마치면:
- GitHub에서 스킬을 찾아 설치할 수 있다
- 좋은 description의 조건 3가지를 말할 수 있다
- 간단한 스킬과 복잡한 스킬의 구조 차이를 설명할 수 있다

---

## Step 1: 개별 레포에서 스킬 설치 — fathom

**튜터 안내**:
세상에 이미 만들어진 스킬이 엄청 많아. 다른 사람이 만든 걸 가져다 쓰는 법을 배워보자.

첫 번째 방법은 **GitHub에서 직접 설치**하는 거야. fathom이라는 스킬을 설치해볼 건데, 이건 조선왕조실록이나 승정원일기 같은 역사 사료를 수집하는 스킬이야. 지금은 설치만 하고, 실제로 쓰는 건 모듈 2에서 할 거야.

**학생 과제**: 클로드에게 자연어로 설치를 요청해봐.

**프롬프트 예시**:
```
GitHub에서 BAHO92/fathom을 찾아서 설치해줘
```

클로드가 알아서 GitHub에서 레포를 찾고, 설치 방법을 파악해서 설치해줄 거야. **이 과정을 눈으로 지켜봐** — 클로드가 어떤 단계를 밟는지 관찰하는 게 중요해:
1. GitHub 레포를 찾는다
2. README나 install.sh를 읽는다
3. 설치를 실행한다

> 💡 **핵심**: GitHub 주소(`https://github.com/BAHO92/fathom`)를 붙여넣거나, `배포자명/레포이름` 형태(`BAHO92/fathom`)만 알려줘도 클로드가 찾아와. 나중에 다른 스킬을 설치할 때도 같은 방식이야.

**튜터 안내 (설치 후)**:
설치 됐으면, VS Code **좌측 패널(Explorer)**에서 `.claude/skills/` 폴더를 찾아서 펼쳐봐. `fathom` 폴더를 클릭해서 안에 뭐가 있는지 직접 확인해봐.

**확인했으면 알려줘.**

레슨 1에서 봤던 course-docnote랑 구조를 비교해보자:

```
.claude/skills/course-docnote/       .claude/skills/fathom/
├── SKILL.md  ← 이것만 있음         ├── SKILL.md
                                     ├── scripts/
                                     │   ├── sillok_crawler.py
                                     │   ├── sjw_crawler.py
                                     │   └── itkc_crawler.py
                                     ├── dbs/
                                     │   └── ...
                                     └── install.sh
```

왼쪽은 파일 하나짜리 스킬. 오른쪽은 스크립트와 데이터가 딸린 복잡한 스킬. **둘 다 스킬이야** — SKILL.md가 있으면 스킬이고, 복잡한 작업은 스크립트를 붙이는 거지.

이제 fathom의 SKILL.md를 열어봐. `Cmd+P` (Windows: `Ctrl+P`) → `fathom/SKILL` 검색 → 선택.

**열었으면 알려줘.** YAML frontmatter(name, description)가 보이지? course-docnote랑 같은 구조야.

교훈: **GitHub 주소나 `배포자명/레포이름`만 알면 클로드에게 설치를 맡길 수 있어.**

**체크포인트**:
- `.claude/skills/fathom/SKILL.md`가 존재하는가?

> 💡 참고로 Anthropic이 공식 배포하는 스킬 모음([anthropics/skills](https://github.com/anthropics/skills))도 있어 — docx, pdf, pptx, skill-creator 같은 것들이야. 이 코스에는 `course-docx`(워드 변환)와 `course-skill-creator`(스킬 생성 가이드)가 설치되어 있어. 나중에 졸업할 때 광역(`~/.claude/skills/`)으로 옮기고 싶으면 말해 — `course-` 접두사도 빼줄게.

---

## Step 2: description 읽고 판단하기

**튜터 안내**:
스킬에서 가장 중요한 부분이 뭘까? 바로 **description**이야. 클로드가 제일 먼저 읽는 부분이거든. 이걸 보고 "이 스킬을 지금 쓸까 말까" 판단해.

Anthropic이 공식 배포하는 스킬 5개의 frontmatter를 보여줄게. 각각 읽어보고, **사상사 연구에 쓸 수 있는 것**의 번호를 말해봐.

### ① docx

```yaml
---
name: docx
description: "Use this skill whenever the user wants to create, read, edit,
  or manipulate Word documents (.docx files). Triggers include: any mention
  of 'Word doc', 'word document', '.docx', or requests to produce professional
  documents... Do NOT use for PDFs, spreadsheets, Google Docs, or general
  coding tasks unrelated to document generation."
---
```

### ② skill-creator

```yaml
---
name: skill-creator
description: "Guide for creating effective skills. This skill should be used
  when users want to create a new skill (or update an existing skill) that
  extends Claude's capabilities with specialized knowledge, workflows, or
  tool integrations."
---
```

### ③ doc-coauthoring

```yaml
---
name: doc-coauthoring
description: "Guide users through a structured workflow for co-authoring
  documentation. Use when user wants to write documentation, proposals,
  technical specs, decision docs, or similar structured content. Trigger
  when user mentions writing docs, creating proposals, drafting specs."
---
```

### ④ algorithmic-art

```yaml
---
name: algorithmic-art
description: "Creating algorithmic art using p5.js with seeded randomness
  and interactive parameter exploration. Use this when users request creating
  art using code, generative art, algorithmic art, flow fields, or particle
  systems."
---
```

### ⑤ slack-gif-creator

```yaml
---
name: slack-gif-creator
description: "Knowledge and utilities for creating animated GIFs optimized
  for Slack. Use when users request animated GIFs for Slack like 'make me
  a GIF of X doing Y for Slack.'"
---
```

---

**학생 과제**: 이 5개 중에서 사상사 연구에 쓸 수 있을 것 같은 건? 번호나 이름으로 말해봐.

**튜터 피드백** (학생이 답한 후):
내 판단을 공유할게:

- **① docx** ★★★ — 논문을 워드로 제출할 때 필수. description에 WHAT(Word 문서 작업) + WHEN(트리거 키워드) + **네거티브 트리거**(PDF에는 쓰지 마)까지 다 있어. 좋은 description의 본보기야.
- **② skill-creator** ★★★ — "스킬을 만들어주는 스킬". 다음 레슨에서 만나게 될 거야!
- **③ doc-coauthoring** ★★ — 논문이나 연구 제안서를 같이 쓸 때 유용할 수 있어.
- **④ algorithmic-art** ☆ — 제너러티브 아트. 사상사 연구에는 필요 없어.
- **⑤ slack-gif-creator** ☆ — Slack GIF 만들기. 사상사 연구에는 필요 없어.

### 정리: 좋은 description의 3가지 조건

방금 본 5개를 다시 봐. ①번 docx의 description이 제일 잘 쓰여 있어. 왜냐면:

1. **WHAT** — 이 스킬이 뭘 하는가 → "create, read, edit Word documents"
2. **WHEN** — 어떤 키워드에서 발동하는가 → "'Word doc', '.docx'"
3. **네거티브 트리거** — 언제 쓰면 안 되는가 → "Do NOT use for PDFs, spreadsheets"

이 세 가지가 다 있으면 클로드가 정확한 타이밍에 스킬을 발동해. 레슨 3에서 직접 스킬을 만들 때 이 기준으로 description을 쓸 거야.

---

## Step 3: 정리 + 체크포인트

**튜터 안내**:
오늘 배운 것 정리하자.

1. **스킬 설치**: GitHub 주소나 `배포자명/레포이름`을 알려주면 클로드가 알아서 설치해줌
2. **구조 차이**: 간단한 스킬은 SKILL.md 하나, 복잡한 스킬은 scripts/ 등이 추가
3. **좋은 description**: WHAT + WHEN + 네거티브 트리거

그리고 Anthropic 공식 스킬 중에 **skill-creator**라는 게 있어 — "스킬을 만들어주는 스킬"이야. 다음 레슨에서 직접 스킬을 만들 건데, 이런 도구가 있다는 것만 기억해둬.

**체크포인트 질문**:

**질문 1**: fathom의 SKILL.md 경로를 **직접 복사해서** 여기에 붙여넣어봐.

> 💡 **파일 경로 복사하는 법** — 클로드랑 대화하다 보면 경로를 복사해서 넘겨줄 일이 많아. 지금 연습해두자.
>
> **방법 1: 우클릭** (Mac/Windows 공통)
> VS Code 좌측 패널에서 파일을 **우클릭** → **Copy Path** (절대 경로) 또는 **Copy Relative Path** (상대 경로)
>
> **방법 2: 단축키**
> - Mac: 파일 선택 후 `Cmd+Ctrl+C`
> - Windows: 파일 선택 후 `Shift+Alt+C`
>
> 상대 경로(`./claude/skills/fathom/SKILL.md`)든 절대 경로(`/Users/.../SKILL.md`)든 상관없어 — 클로드는 둘 다 알아들어.

**질문 2**: 좋은 description의 3가지 조건은?

**기대 답변**:
1. `.claude/skills/fathom/SKILL.md` (경로가 맞으면 OK — 절대/상대 무관)
2. WHAT(뭘 하는가) + WHEN(언제 쓰는가) + 네거티브 트리거(언제 안 쓰는가)

→ 다 맞추면 레슨 2 완료! 다음 레슨에서는 드디어 **자기만의 스킬을 직접 만들어볼** 거야.
