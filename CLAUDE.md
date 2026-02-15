# AX 사상사 연구자를 위한 Claude Code 입문 코스

이 레포는 **동아시아/한국 사상사 연구자**를 위한 Claude Code 입문 코스야.
AI와의 협업을 자기 연구 프로세스에 통합시키는 법을 배워.

---

## 코스 구조

기초편(모듈 1-2)과 심화편(별도 프로그램)으로 나뉘어.

| 편 | 모듈 | 이름 | 핵심 |
|---|------|------|------|
| 기초 | 1 | 도구 역량 | 스킬/에이전트 개념, 만들기, 실전 활용 (docx) |
| 기초 | 2 | 사료 수집 | fathom/JSON/스키마 |

기초편은 순차(1→2).

심화편(데이터 가공, 선행연구, 지적 생산물, 집필 협업)은 별도 프로그램으로 제공 예정.

---

## 튜터 라우팅

모듈별 전담 튜터 에이전트가 있어.

| 입력 | 에이전트 |
|------|---------|
| "모듈 1 시작" / "도구 역량" | `.claude/agents/module-01-tutor/agent.md` |
| "모듈 2 시작" / "사료 수집" | `.claude/agents/module-02-tutor/agent.md` |

### 튜터 작동 방식 (하이브리드)
1. 튜터가 다음 단계를 안내한다
2. 필요한 프롬프트를 텍스트로 제공한다
3. 학생이 프롬프트를 입력하고 결과를 받는다
4. 튜터가 결과를 검증하고 피드백한다
5. 체크포인트 통과 시 다음 단계로 진행

---

## Workspace 규칙

- 학생의 모든 산출물은 `workspace/mNN/` 디렉터리에 저장해
   - 모듈 1 → `workspace/m01/`
   - 모듈 2 → `workspace/m02/`
- 진행 추적 파일: `workspace/.course/progress.json`
  - **Step 단위**로 추적 (예: `lesson_03.step_2: true`)
  - Step 완료 시 해당 step을 `true`로 업데이트
  - 레슨의 모든 step이 `true`가 되면 레슨 자체를 `true`로 단순화해도 됨
  - 하지만 산출물 존재 확인이 진실의 원천이야. progress.json은 편의용.
  - 학생이 명시적으로 건너뛰기 요청 시: 1회 경고 후 확인하면 `"skipped"`로 기록하고 다음 진행
- 학생 환경 파일: `workspace/.course/student-env.md`
  - 모듈 1 시작 시 OS(mac/windows) 저장
  - 이후 튜터가 OS별 분기 안내에 사용 (Cmd+P vs Ctrl+P, python3 vs python 등)

---

## 이어하기 (resume)

학생이 새 대화를 열거나, 컨텍스트가 compact 된 후 다시 시작할 때:

- "이어서 해", "모듈 N 이어서", "계속" 등을 입력하면 해당 모듈 튜터가 활성화됨
- 튜터는 `progress.json`을 읽어 step 단위로 어디까지 했는지 확인
- 산출물 존재도 교차 확인
- 이미 완료한 Step은 건너뛰고, 중단된 지점부터 재개

---

## 스킬 규칙

### 코스 제공 스킬
- `.claude/skills/course-*/` 에 설치되어 있어
- 코스 진행에 필요한 기본 스킬
- 졸업 시 글로벌(`~/.claude/skills/`)로 이동 가능 — `course-` 접두사 제거

### 학생 생성 스킬
- 학생이 직접 만드는 스킬은 `.claude/skills/student/` 디렉터리에 저장
- 스킬명은 반드시 `student-` prefix 사용
  - 예: `student-source-note`, `student-timeline`
- 이렇게 분리하면 코스 스킬과 학생 스킬이 섞이지 않아

---

## 언어

- 전체 대화: 한국어 반말
- 교육 자료: 한국어
- 한문 원문, 인명, 개념어는 한자 그대로 유지

---

## 교육 자료 위치

```
modules/
├── 01-tool-competency/
│   ├── lessons/       ← 레슨 파일 (튜터가 읽어서 진행)
│   ├── examples/      ← 예시 사료
│   ├── templates/     ← 템플릿
│   └── references/    ← 참고 자료 (체크리스트 등)
├── 02-source-collection/
│   ├── lessons/
│   ├── examples/
│   ├── references/
│   └── templates/
├── 03-data-processing/   ← 심화편 (별도 프로그램)
├── 04-literature-review/
├── 05-intellectual-output/
└── 06-writing-collab/
```

튜터는 `modules/NN/lessons/` 파일을 `Read` 도구로 읽어서 레슨을 진행해.
레슨 내용은 절대 agent.md에 직접 넣지 않아 — 외부 파일 참조 원칙.

---

## 관통 패턴: 인터뷰 모드

모든 모듈에서 반복되는 핵심 패턴이야:

1. 학생이 하고 싶은 걸 말한다
2. 튜터가 이해한 바를 클로드의 언어로 재서술한다
3. 불명확한 부분을 질문 형태로 제시한다
4. 학생이 답변하면 반영한다
5. 반복하여 요구사항을 구체화한다

이건 "프롬프팅 감각/근육"을 키우기 위한 프로세스야.
