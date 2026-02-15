# ax-ih-basics

동아시아/한국 사상사 연구자를 위한 Claude Code 입문 코스.

AI와의 협업을 자기 연구 프로세스에 통합시키는 법을 배운다.

## 시작하기

1. 이 레포를 클론한다
2. VS Code에서 열고, Claude Code를 실행한다
3. 대화창에 **"모듈 1 시작"** 이라고 입력한다

## 코스 구조

| 편 | 모듈 | 이름 | 상태 |
|---|------|------|------|
| 기초 | 1 | 도구 역량 — 스킬/에이전트 개념, 만들기, progressive disclosure 실습 | 배포됨 |
| 기초 | 2 | 사료 수집 — fathom/JSON/스키마 | 준비 중 |

기초편은 순차(1→2). 심화편(데이터 가공, 선행연구, 지적 생산물, 집필 협업)은 별도 프로그램으로 제공 예정.

## 모듈 1: 도구 역량 (5 레슨)

| 레슨 | 내용 |
|------|------|
| L1 | 스킬이 뭔데? — SKILL.md 구조, progressive disclosure 이론 |
| L2 | 남의 스킬 가져다 쓰기 — GitHub에서 설치, description 판단 |
| L3 | 내 스킬 만들기 — 인터뷰 모드, skill-creator 활용 |
| L4 | 에이전트란? — agent.md, 스킬 vs 에이전트 |
| L5 | 스킬에게 시키기 — 워드 변환 실습, 스킬 진화, progressive disclosure 직접 구현 |

## 필요한 것

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (Claude Pro/Max 구독)
- VS Code
- Git
- pandoc (`brew install pandoc` / [pandoc.org](https://pandoc.org/installing.html))

## 디렉토리 구조

```
ax-ih-basics/
├── CLAUDE.md                    ← 코스 전체 설정
├── .claude/
│   ├── agents/                  ← 모듈별 튜터 에이전트
│   │   ├── module-01-tutor/
│   │   └── module-02-tutor/
│   └── skills/                  ← 코스 제공 스킬
│       ├── course-docnote/
│       ├── course-docx/
│       └── course-skill-creator/
├── modules/
│   ├── 01-tool-competency/      ← 모듈 1 교육 자료
│   └── 02-source-collection/    ← 모듈 2 교육 자료
└── workspace/                   ← 학생 산출물
    ├── .course/                 ← 진행 추적
    ├── m01/                     ← 모듈 1 산출물
    └── m02/                     ← 모듈 2 산출물
```

---

## 라이선스 및 어트리뷰션

이 프로젝트의 코스 콘텐츠(레슨 파일, 에이전트 설정, 예시 사료, 튜터 로직)는 이 프로젝트의 저작물입니다.

### 영감의 출처

#### Carl Vellotti — Claude Code PM Course

- **출처**: [carlvellotti/claude-code-pm-course](https://github.com/carlvellotti/claude-code-pm-course)
- **원본 라이선스**: CC BY-NC-ND 4.0 (Copyright © 2025 Carl Vellotti)
- **관계**: 이 프로젝트는 Carl Vellotti의 "Claude Code for Product Managers" 교육 과정으로부터 **영감**을 받아 만들어졌습니다. 구체적으로 영감을 받은 부분은:
  - "Claude Code 자체를 교육 매체로 사용하는" 인터랙티브 코스 컨셉 — 학습자가 대화창에서 명령을 입력하면 에이전트 튜터가 레슨을 진행하는 구조
  - 모듈별 에이전트 분리, CLAUDE.md를 통한 코스 전체 설정, 진행 추적 등의 교육 아키텍처 패턴
  - 레슨 파일을 에이전트가 외부에서 읽어오는 설계 원칙
- **차이점**: 이 프로젝트의 대상 도메인(동아시아/한국 사상사 연구), 교육 콘텐츠(레슨, 사료, 실습), 코드(에이전트, 스킬, 스크립트)는 모두 새로 작성되었습니다. 원본 프로젝트의 코드나 콘텐츠를 복사·포함하지 않습니다.

### 포함된 서드파티 컴포넌트

#### Anthropic Skills (`anthropics/skills`)

- **출처**: https://github.com/anthropics/skills
- **라이선스**: Apache License 2.0
- **포함된 파일**: `.claude/skills/course-skill-creator/` 디렉토리 전체
  - `SKILL.md`, `scripts/init_skill.py`, `scripts/package_skill.py`, `scripts/quick_validate.py`, `references/output-patterns.md`, `references/workflows.md`, `LICENSE.txt`
- **관계**: Anthropic이 공식 배포하는 `skill-creator` 스킬을 **원본 그대로** 포함합니다. 학생이 스킬 생성 방법을 배울 때 사용합니다.
- **참고한 설계 패턴**: SKILL.md frontmatter 작성법, progressive disclosure 3단계 로딩 원칙, 스킬 디렉토리 구조(`scripts/`, `references/`, `assets/`). 이 패턴을 참고하여 `course-docx` 등의 스킬을 **새로 작성**했습니다.

### 외부 참조 (미포함)

#### fathom (`BAHO92/fathom`)

- **출처**: https://github.com/BAHO92/fathom
- **관계**: 이 코스에서 fathom 스킬은 **직접 포함하지 않습니다**. 코스 진행 중 학생이 GitHub에서 직접 설치하는 실습을 합니다.

#### 퇴계집 사료 (교육용 예시)

- **출처**: 한국고전종합DB (https://db.itkc.or.kr), 퇴계집(退溪集)
- **관계**: `modules/01-tool-competency/examples/`의 사료 텍스트(한문 원문 및 국역)는 한국고전번역원이 제공하는 퇴계집 번역을 기반으로 합니다. 교육 목적으로 발췌·재구성한 것이며, 원문의 저작권은 한국고전번역원에 있습니다.

### 자체 저작물

- **코스 설계 및 교육 콘텐츠**: 모든 레슨 파일, 튜터 에이전트, 코스 설정
- **course-docx 스킬**: pandoc 기반 워드 변환 — 새로 작성
- **course-docnote 스킬**: 사료 구조화 노트 — 새로 작성
- **student 스킬 템플릿**: student-source-note, student-person-card, student-hanja-translate

### 요약

| 컴포넌트 | 출처 | 관계 |
|---------|------|------|
| 코스 컨셉/아키텍처 | Carl Vellotti (`claude-code-pm-course`) | 영감 (코드/콘텐츠 미포함) |
| course-skill-creator/ | Anthropic (`anthropics/skills`) | 원본 포함 (Apache 2.0) |
| course-docx/ | 자체 작성 | Anthropic 패턴 참고, 코드는 신규 |
| course-docnote/ | 자체 작성 | 신규 |
| 레슨/에이전트/코스 설계 | 자체 작성 | 신규 |
| fathom | BAHO92 | 미포함, 학생이 직접 설치 |
| 퇴계집 원문/국역 | 한국고전번역원 | 교육 목적 발췌 |
