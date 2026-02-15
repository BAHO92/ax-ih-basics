# ax-ih-basics

AX(AI Transformation) for Intellectual History (Basics) - 사상사 연구자를 위한 Claude Code 기초 코스.

(예제 및 실습은 한국/동아시아 사상사 연구를 대상으로 설계되었습니다. 그러나 코스를 통해 학습하는 내용은 모든 필드의 사상사/지성사 연구에 적용될 수 있습니다.)

## 이게 뭔데?

**도구를 써서 도구를 배우는 코스다.**

이 레포를 클론하고 Claude Code 대화창에 "모듈 1 시작"이라고 치면, AI 튜터가 레슨을 진행한다. 설명을 읽고 → 직접 해보고 → 검증받는 걸 Claude Code 안에서 반복한다. 별도의 웹사이트, 영상, 교재가 없다. **Claude Code 자체가 교육 매체다.**

코스를 마치면 이런 걸 할 수 있게 된다:

- **스킬(SKILL.md)** 을 이해하고, 남의 것을 가져다 쓰고, 직접 만든다
- **에이전트(agent.md)** 가 뭔지 안다
- 연구 노트를 학회 제출용 워드 파일로 자동 변환하는 **나만의 스킬**을 설계한다
- 한문 개념어(四端, 七情, 理, 氣, 敬...) 처리 규칙을 AI에게 **레퍼런스로 전달**하는 법을 안다
- **Progressive Disclosure** — AI가 필요한 만큼만 읽도록 스킬을 3단계로 설계하는 원칙을 직접 구현한다

한마디로, **"AI한테 시키는 법"을 연구자 맥락에서 체계적으로 배운다.**

## 누구를 위한 건데?

- 한국/동아시아 사상사 연구자 (메인 타깃)
- 한문 원전을 다루는 인문학 연구자
- Claude Code를 연구 워크플로에 통합하고 싶은 사람

코딩 경험은 필요 없다. 터미널을 처음 여는 사람도 따라올 수 있다.

## 필요한 것

| 필수 | 설명 |
|------|------|
| **Claude Code** | [설치 가이드](https://docs.anthropic.com/en/docs/claude-code). Claude Pro 또는 Max 구독 필요. **이게 없으면 코스 자체가 작동하지 않는다.** |
| VS Code | Claude Code가 실행되는 에디터 |
| Git | 이 레포를 클론하는 데 필요 |
| pandoc | 워드 변환 실습에 사용. Mac: `brew install pandoc` / Windows: [pandoc.org](https://pandoc.org/installing.html) |

## 시작하기

### 방법 1: 터미널에서

```bash
git clone https://github.com/BAHO92/ax-ih-basics.git
code ax-ih-basics
```

VS Code가 열리면 Claude Code를 실행하고, 대화창에 **"모듈 1 시작"**이라고 입력한다.

### 방법 2: Claude Code 대화창에서

이미 Claude Code가 실행 중이라면:

```
GitHub에서 BAHO92/ax-ih-basics 클론해서 열어줘
```

클론이 완료되면 **"모듈 1 시작"**이라고 입력한다.

## 코스 구조

| 편 | 모듈 | 이름 | 상태 |
|---|------|------|------|
| 기초 | 1 | 도구 역량 — 스킬/에이전트 개념, 만들기, progressive disclosure 실습 | 배포됨 |
| 기초 | 2 | 사료 수집 — fathom 스킬로 실록/승정원일기/문집 크롤링, JSON 스키마 | 준비 중 |

기초편은 순차(1→2). 심화편(데이터 가공, 선행연구, 지적 생산물, 집필 협업)은 별도 프로그램으로 제공 예정.

### 모듈 1: 도구 역량 (5 레슨)

| 레슨 | 한 줄 요약 |
|------|-----------|
| L1 | 스킬이 뭔데? — SKILL.md를 직접 열어보고, progressive disclosure 이론을 배운다 |
| L2 | 남의 스킬 가져다 쓰기 — GitHub에서 스킬을 찾아 설치하고, description을 판단한다 |
| L3 | 내 스킬 만들기 — 인터뷰 모드로 요구사항을 구체화하고, skill-creator로 생성한다 |
| L4 | 에이전트란? — agent.md 구조, 스킬과 에이전트의 차이를 이해한다 |
| L5 | 스킬에게 시키기 — 퇴계집 연구 노트를 워드로 변환하면서, 스킬을 3단계로 진화시킨다 |

## 작동 방식

```
학생이 "모듈 1 시작" 입력
  │
  ▼
CLAUDE.md가 module-01-tutor 에이전트로 라우팅
  │
  ▼
튜터가 lesson-01.md를 읽어서 레슨 진행
  │
  ▼
학생이 프롬프트 입력 → 결과 생성 → 튜터가 검증 → 다음 스텝
  │
  ▼
progress.json에 진행 기록 → 중단해도 이어서 가능
```

교재를 읽는 게 아니라, **대화하면서 배운다.**

## 디렉토리 구조

```
ax-ih-basics/
├── CLAUDE.md                    ← 코스 전체 설정 (튜터 라우팅, 규칙)
├── .claude/
│   ├── agents/                  ← 모듈별 튜터 에이전트
│   │   ├── module-01-tutor/
│   │   └── module-02-tutor/
│   └── skills/                  ← 코스 제공 스킬
│       ├── course-docnote/      ← 사료 노트 구조화
│       ├── course-docx/         ← pandoc 워드 변환
│       └── course-skill-creator/← 스킬 생성 도구 (Anthropic)
├── modules/
│   ├── 01-tool-competency/      ← 모듈 1 레슨 + 예시 사료 + 참고자료
│   └── 02-source-collection/    ← 모듈 2 (준비 중)
└── workspace/                   ← 학생 산출물
    ├── .course/                 ← 진행 추적 (progress.json)
    ├── m01/                     ← 모듈 1 산출물
    └── m02/                     ← 모듈 2 산출물
```

---

## 라이선스 및 어트리뷰션

이 프로젝트의 코스 콘텐츠(레슨 파일, 에이전트 설정, 예시 사료, 튜터 로직)는 독립적으로 기획·작성된 저작물입니다.

### 영감의 출처

#### Carl Vellotti — Claude Code PM Course

- **출처**: [carlvellotti/claude-code-pm-course](https://github.com/carlvellotti/claude-code-pm-course)
- **원본 라이선스**: CC BY-NC-ND 4.0 (Copyright © 2025 Carl Vellotti)
- **관계**: 이 프로젝트는 "Claude Code를 교육 매체로 활용하는" 일반적 컨셉에서 영감을 받았으나, 원본 프로젝트의 코드, 텍스트, 에셋, 교육 스크립트를 복사·포함·번역·수정하지 않았습니다. 대상 도메인(동아시아/한국 사상사 연구), 교육 콘텐츠, 기술 구현, 교수법이 모두 독립적으로 새로 작성되었습니다. 이 프로젝트와 원본은 제휴(affiliated) 또는 보증(endorsed) 관계가 아닙니다.

### 포함된 서드파티 컴포넌트

#### Anthropic Skills (`anthropics/skills`)

- **출처**: https://github.com/anthropics/skills
- **라이선스**: Apache License 2.0
- **포함된 파일**: `.claude/skills/course-skill-creator/` 디렉토리 전체
- **관계**: Anthropic이 공식 배포하는 `skill-creator` 스킬을 **원본 그대로** 포함합니다. 학생이 스킬 생성 방법을 배울 때 사용합니다.

### 외부 참조 (미포함)

#### fathom (`BAHO92/fathom`)

- **출처**: https://github.com/BAHO92/fathom
- **관계**: 이 코스에서 fathom 스킬은 **직접 포함하지 않습니다**. 코스 진행 중 학생이 GitHub에서 직접 설치하는 실습을 합니다.

#### 퇴계집 사료 (교육용 예시)

- **출처**: 한국고전종합DB (https://db.itkc.or.kr), 퇴계집(退溪集)
- **관계**: `modules/01-tool-competency/examples/`의 사료 텍스트(한문 원문 및 국역)는 한국고전번역원이 제공하는 퇴계집 번역을 기반으로 합니다. 교육 목적으로 발췌·재구성한 것이며, 원문의 저작권은 한국고전번역원에 있습니다.

### 자체 저작물

이 프로젝트의 다음 구성 요소는 모두 독립적으로 새로 작성되었습니다:

- **코스 설계 및 교육 콘텐츠**: 모든 레슨 파일, 튜터 에이전트, 코스 설정
- **course-docx 스킬**: pandoc 기반 워드 변환
- **course-docnote 스킬**: 사료 구조화 노트
- **student 스킬 템플릿**: student-source-note, student-person-card, student-hanja-translate

### 요약

| 컴포넌트 | 출처 | 관계 |
|---------|------|------|
| 코스 컨셉 | Carl Vellotti (`claude-code-pm-course`) | 아이디어 수준의 영감 (코드/콘텐츠 미포함, 비제휴) |
| course-skill-creator/ | Anthropic (`anthropics/skills`) | 원본 포함 (Apache 2.0) |
| course-docx/ | 자체 작성 | 신규 |
| course-docnote/ | 자체 작성 | 신규 |
| 레슨/에이전트/코스 설계 | 자체 작성 | 신규 |
| fathom | BAHO92 | 미포함, 학생이 직접 설치 |
| 퇴계집 원문/국역 | 한국고전번역원 | 교육 목적 발췌 |
