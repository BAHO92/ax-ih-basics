# 스킬 검토 체크리스트

Anthropic 스킬 가이드 기반, 모듈 1 수준 7개 항목

---

## 검토 항목

- [ ] **1. 폴더명**: kebab-case인가?
  - 좋은 예: `my-skill`, `source-note`, `doc-converter`
  - 나쁜 예: `MySkill`, `source_note`, `Source Note`
  - 왜: 클로드가 폴더명으로 스킬을 찾기 때문

- [ ] **2. SKILL.md**: 파일명이 정확히 `SKILL.md`인가?
  - 대소문자 정확해야 함 (`skill.md` ❌, `Skill.md` ❌)
  - 왜: 클로드가 정확히 이 이름으로 탐색

- [ ] **3. frontmatter**: `---`로 시작하고 끝나는 YAML 블록이 있는가?
   - 필수 필드: `name`, `description`
   - 왜: 메타데이터 → 지침 순서로 클로드가 읽음 (Progressive Disclosure)

- [ ] **4. name**: kebab-case, 공백 없음, 대문자 없음
  - 좋은 예: `source-note`, `doc-converter`, `text-analyzer`
  - 나쁜 예: `Source Note`, `sourceNote`, `source_note`

- [ ] **5. description**: "무엇을(WHAT)" + "언제(WHEN)" 두 가지가 모두 있는가?
  - 좋은 예: "사료를 구조화된 노트로 변환하는 스킬. '사료 정리해줘', '노트 만들어줘' 요청에 사용."
  - 나쁜 예: "사료 관련 스킬" (WHAT만, WHEN 없음)
  - 보너스: 네거티브 트리거 ("번역에는 사용하지 않는다")

- [ ] **6. XML 금지**: 본문에 `<`나 `>` 태그가 없는가?
  - 왜: SKILL.md에서 XML 태그를 쓰면 클로드가 혼동할 수 있음
  - 마크다운 문법만 사용 (`**굵게**`, `*기울임*`, `[링크](url)`)

- [ ] **7. 트리거 테스트**: "이 스킬이 언제 쓰여야 해?"라고 물었을 때 클로드가 제대로 답하는가?
  - 테스트 방법: 스킬 설치 후 "이 스킬 언제 쓰는 거야?" 질문
  - description이 잘 쓰여있으면 클로드가 정확히 답함
  - 못 답하면 description 개선 필요

---

## 사용 방법

1. 자신이 만든 스킬 폴더를 열기
2. 위 7개 항목을 하나씩 확인하며 체크박스 표시
3. 모든 항목이 체크되면 스킬 완성
4. 7번 항목은 실제로 클로드에게 물어보며 테스트
