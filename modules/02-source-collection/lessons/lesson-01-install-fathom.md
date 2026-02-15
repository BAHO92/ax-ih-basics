# 레슨 1: fathom 설치하기

> 사료 수집 도구 fathom을 설치하고, 첫 실행을 위한 온보딩을 완료한다.

---

## 학습 목표

이 레슨을 마치면:
- fathom 스킬을 설치하고 설치 확인을 할 수 있다
- 온보딩 3단계를 이해하고 완료할 수 있다
- fathom SKILL.md의 구조를 모듈 1에서 배운 패턴으로 읽을 수 있다

---

## Step 1: fathom 설치

모듈 1에서 스킬을 배우고, 직접 만들고, 스킬에게 문서 변환까지 시켜봤어. 이제 진짜 사료를 수집할 거야.

스킬 설치하는 거, 모듈 1 레슨 2에서 해봤잖아. 이번엔 fathom이야. 모듈 1에서 했던 것처럼 자연어로 설치를 요청해봐.

**프롬프트 예시**:
```
GitHub에서 BAHO92/fathom을 찾아서 이 프로젝트의 .claude/skills/fathom에 설치해줘
```

> 💡 "이 프로젝트의 .claude/skills/"를 명시하는 게 중요해. 안 그러면 광역(~/.claude/skills/)에 설치될 수 있거든. 프로젝트 안에 있어야 `Cmd+P`로 바로 볼 수 있어.

설치가 끝나면 확인해봐:

```bash
ls .claude/skills/fathom/SKILL.md
```

파일이 보이면 성공이야.

> 자세한 설치 옵션(수동 설치, 전제조건 등)은 `references/fathom-setup-guide.md`를 참고해.

---

## Step 2: 온보딩 진행

fathom은 첫 실행 시 온보딩을 진행해. 3단계야.

"실록에서 뭔가 검색해줘" 같은 요청을 하면, fathom이 먼저 온보딩부터 시작할 거야.

### Step 2-1: 저장 경로

> "사료 데이터를 어디에 저장할까요?"

수집한 데이터가 저장될 폴더를 정해. 기본값은 `~/DB`야. 그냥 Enter 치면 기본값으로 설정돼.

### Step 2-2: 활성 DB 선택

> "어떤 DB를 사용하시겠습니까?"

- `sillok`: 조선왕조실록
- `sjw`: 승정원일기
- `itkc`: 한국고전종합DB (문집)

어떤 DB를 쓸지 선택해. 일단 전부 켜도 돼. 나중에 바꿀 수 있으니까.

### Step 2-3: Appendix 필드

> "DB별 추가 필드를 선택해주세요."

각 DB에 고유한 추가 정보를 수집할지 선택하는 거야. 잘 모르면 Enter로 스킵해도 괜찮아.

> **중요**: 이 3단계는 반드시 순서대로 진행해야 해. Step 2 결과에 따라 Step 3에서 보여줄 선택지가 달라지거든. fathom이 한 단계씩 물어볼 거야.

참고로, fathom은 존댓말을 써. 크롤러인데 예의 바르지?

### 온보딩 완료 확인

온보딩이 끝나면 config.json이 생성돼:

```bash
cat .claude/skills/fathom/config.json
```

이 파일에 네가 선택한 설정이 저장되어 있어.

---

## Step 3: fathom SKILL.md 살펴보기

이제 fathom의 SKILL.md를 열어보자. VS Code에서 `Cmd+P` (Windows: `Ctrl+P`) → `fathom/SKILL` 검색 → 선택.

**열었으면 알려줘.**

모듈 1 레슨 1에서 봤던 SKILL.md 구조, 기억나지?

- **frontmatter**: name(`fathom`)과 description (역사 사료 통합 수집 도구)
- **지원 DB**: sillok, sjw, itkc — 3개 DB와 각각의 셀렉터
- **3단계 워크플로우**: 의도 파싱 → Preflight → 실행+리포트
- **온보딩**: 방금 네가 한 3단계가 여기 적혀 있어
- **언어 규칙**: 존댓말 사용

이 구조가 모듈 1에서 배운 패턴 그대로야:
- description에 WHAT + WHEN
- 본문에 규칙과 절차
- scripts/ 폴더에 실행 코드

---

## Step 4: 정리

오늘 한 것:
1. fathom 스킬 설치 (자연어로 클로드에게 요청)
2. 온보딩 3단계 완료 (저장 경로 → DB 선택 → Appendix)
3. SKILL.md 구조 확인 (모듈 1 패턴 복습)

fathom은 자연어로 말하면 알아서 수집해주는 도구야. "실록에서 이황 검색해줘"처럼.

### 프로젝트 설치 vs 광역 설치

지금 fathom은 **이 프로젝트 안** (`.claude/skills/fathom/`)에 설치되어 있어. 이 프로젝트 폴더에서만 쓸 수 있지.

만약 **다른 프로젝트에서도** fathom을 쓰고 싶다면, 광역 위치로 옮기면 돼:

```bash
cp -r .claude/skills/fathom ~/.claude/skills/fathom
```

| | 프로젝트 설치 | 광역 설치 |
|---|---|---|
| **위치** | `.claude/skills/fathom/` | `~/.claude/skills/fathom/` |
| **범위** | 이 프로젝트에서만 | 어디서든 |
| **Cmd+P** | 바로 보임 ✓ | 프로젝트 밖이라 안 보임 |
| **적합** | 코스 학습, 프로젝트 전용 | 항상 쓰는 도구 |

> 💡 코스 진행 중에는 프로젝트 설치 그대로 두면 돼. 코스 끝나고 나서 광역으로 옮겨도 늦지 않아.

다음 레슨에서는 실제로 실록에서 사료를 수집해볼 거야.

---

## 체크포인트 -- 레슨 1 완료 조건

- [ ] `.claude/skills/fathom/SKILL.md` 파일이 존재한다
- [ ] fathom `config.json`이 생성되었다 (온보딩 완료)
- [ ] fathom이 지원하는 3개 DB를 말할 수 있다
