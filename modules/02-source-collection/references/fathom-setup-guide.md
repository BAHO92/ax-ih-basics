# fathom 설치 가이드

> fathom은 조선왕조실록, 승정원일기, 한국고전종합DB(문집)를 수집하는 Claude Code 스킬이야.

---

## 전제조건

다음이 설치되어 있어야 해:

- **Python 3.8 이상**: `python3 --version`으로 확인
- **Git**: `git --version`으로 확인
- **pip3**: Python과 함께 설치됨

---

## 자동 설치 (자연어)

클로드에게 자연어로 요청하면 돼:

```
GitHub에서 BAHO92/fathom을 찾아서 이 프로젝트의 .claude/skills/fathom에 설치해줘
```

클로드가 하는 일:
1. GitHub에서 레포를 찾음
2. `.claude/skills/fathom/` 에 코드 설치
3. 의존성 패키지 설치 (requests, beautifulsoup4, lxml, pyyaml)

> ⚠️ "이 프로젝트의 .claude/skills/"를 명시해야 프로젝트 내 설치가 돼. 안 하면 광역(~/.claude/skills/)에 갈 수 있어.

---

## 수동 설치

자동 설치가 안 되면 직접 해도 돼:

```bash
# 1. 코드 받기
git clone https://github.com/BAHO92/fathom.git .claude/skills/fathom

# 2. 의존성 설치
pip3 install requests beautifulsoup4 lxml pyyaml
```

---

## 설치 확인

```bash
ls .claude/skills/fathom/SKILL.md
```

파일이 보이면 설치 완료야.

---

## 온보딩 (첫 실행 시)

fathom을 처음 쓰면 자동으로 온보딩이 시작돼. **3단계를 순서대로** 진행해야 해.

### Step 1: 저장 경로

"사료 데이터를 어디에 저장할까요?"

- 기본값: `~/DB`
- 그냥 Enter 치면 기본값으로 설정돼

### Step 2: 활성 DB 선택

"어떤 DB를 사용하시겠습니까?"

- sillok: 조선왕조실록
- sjw: 승정원일기
- itkc: 한국고전종합DB (문집)
- 여러 개 선택 가능. 잘 모르면 전부 켜도 돼.

### Step 3: Appendix 필드

"DB별 추가 필드를 선택해주세요."

- 각 DB마다 선택할 수 있는 추가 필드가 있어
- 잘 모르면 Enter로 스킵해도 괜찮아

> **중요**: 반드시 한 단계씩 순서대로 진행해야 해. Step 2 결과에 따라 Step 3에서 보여줄 선택지가 달라지거든.

온보딩이 끝나면 `config.json`이 생성되고, 그 다음부터는 바로 수집할 수 있어.

---

## fathom이 지원하는 DB

| DB ID | 이름 | 사이트 |
|-------|------|--------|
| `sillok` | 조선왕조실록 | sillok.history.go.kr |
| `sjw` | 승정원일기 | sjw.history.go.kr |
| `itkc` | 한국고전종합DB (문집) | db.itkc.or.kr |

---

## 참고

- fathom은 모든 사용자 대면 출력에서 **존댓말**을 사용해. 크롤러인데 예의 바르지.
- 업데이트가 필요하면 같은 curl 명령을 다시 실행하면 돼 (기존 설치를 자동 업데이트해).
