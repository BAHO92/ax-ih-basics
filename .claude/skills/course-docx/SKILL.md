---
name: course-docx
description: >
  마크다운(.md)을 워드 문서(.docx)로 변환하는 스킬. pandoc을 사용한다.
  "워드로 변환해줘", "docx로 만들어줘", ".docx", "Word" 등의 요청 시 발동.
  PDF, 슬라이드, 스프레드시트 작업에는 사용하지 않는다.
---

# course-docx: 마크다운 → 워드 변환

## 도구

- **pandoc**: 마크다운 → docx 변환 엔진

## 기본 변환

```bash
pandoc input.md -o output.docx
```

## 스타일 적용 변환

사용자가 폰트, 여백, 줄간격 등을 지정하면 pandoc reference doc을 활용한다:

### 1단계: 기본 reference.docx 생성

```bash
pandoc -o reference.docx --print-default-data-file reference.docx
```

### 2단계: reference.docx의 스타일을 수정

- Word에서 reference.docx를 열고 스타일(제목, 본문, 인용문 등)을 원하는 폰트/크기로 수정
- 또는 python-docx로 프로그래밍 방식으로 수정 가능

### 3단계: 스타일 적용 변환

```bash
pandoc input.md --reference-doc=reference.docx -o output.docx
```

## 한문/한글 문서 주의사항

- 한글 폰트(바탕체, 신명조 등)는 reference.docx 스타일에서 지정
- 한문 원문(古文)은 인용문(blockquote) 스타일로 처리하면 별도 포맷 가능
- CJK 문자가 포함된 문서는 폰트 임베딩 확인

## pandoc 설치 확인

```bash
pandoc --version
```

없으면:
- macOS: `brew install pandoc`
- Windows: https://pandoc.org/installing.html 또는 `choco install pandoc`

## 고급 옵션

- 여백: reference.docx의 페이지 레이아웃에서 설정
- 페이지 번호: reference.docx의 헤더/푸터에서 설정
- 표 스타일: pandoc이 기본 표를 생성, 세부 스타일은 reference.docx로 제어
- 목차: `--toc` 옵션

## 제한사항

- 복잡한 레이아웃(다단, 텍스트박스)은 pandoc으로 어려움
- 이미지 삽입은 마크다운의 `![](path)` 문법 사용
- 매크로나 VBA는 지원하지 않음
