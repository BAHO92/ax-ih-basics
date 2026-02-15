# 문서 변환 도구 설치 가이드

> 레슨 5 (스킬에게 시키기) 실습에서 문서 변환 스킬이 사용하는 도구 안내.

---

## pandoc 설치

코스에 설치된 문서 변환 스킬(course-docx)은 pandoc을 사용해.

### 확인

```bash
pandoc --version
```

### 설치 (없을 때)

```bash
# macOS (Homebrew)
brew install pandoc

# Windows
# https://pandoc.org/installing.html 에서 다운로드
# 또는: choco install pandoc
```

---

## 작업 디렉터리 준비

모듈 1 산출물을 저장할 디렉터리:

```bash
mkdir -p workspace/m01
```

---

## 확인 스크립트

```bash
echo "=== pandoc ===" && pandoc --version
echo "=== workspace ===" && ls -d workspace/m01 && echo "OK"
```

pandoc 버전이 나오면 준비 완료.
