# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 🎯 프로젝트 목적

GitHub 프로필 저장소(`SeokRae/SeokRae`). `README.md`가 GitHub 프로필 페이지에 표시되는 짧은 영문 소개를 담습니다.

## 🏗️ 저장소 구조

### 핵심 파일
- `README.md`: GitHub 프로필 페이지에 표시되는 짧은 영문 소개
- `AGENTS.md`: 로컬 전용 기여자 가이드 (`.gitignore` 대상, git이 추적하지 않음)

### 특징
- 문서 중심 저장소 (코드 실행 없음)
- 빌드/테스트 명령어 없음
- Markdown 기반 콘텐츠 관리

## 📝 콘텐츠 업데이트 가이드

### README.md 구성
- 인사 헤딩, 소개 문장 한 줄, 항목 네 줄(Work, Tools, Learning, Blog)
- 항목 형식: `- 이모지 **라벨** | 설명`
- 영문으로 짧게 유지
- 학습 목록, 스터디 일정, 프로젝트 링크 표는 없음 (이전 형식은 git 이력에서 확인)

## 🔄 Git 워크플로우

### 커밋 메시지
```bash
# README 문구 수정
"docs: Update profile README intro (#번호)"

# 안내 문서 수정
"docs: Update CLAUDE.md for profile README (#번호)"
```

### PR 생성
```bash
gh pr create --title "docs: {변경 요약}" \
  --body "Closes #{번호}"
```

## 📋 작업 시 주의사항

1. **언어**: `README.md`는 영문. 그 밖의 문서는 한국어/영어 혼용 가능 (명확성 우선)
2. **링크 검증**: 외부 링크는 HTTPS 사용
3. **일관성**: 기존 스타일 및 형식 유지
4. **간결성**: 헤딩은 짧고 명확하게

## 🚫 하지 말아야 할 것

- 빌드/테스트 명령어 추가 시도 (문서 전용 저장소)
- 민감 정보(API 키, 토큰) 추가
- `README.md`에 회사 이름, 사내 시스템 이름 추가

## 📚 참고 문서

- `AGENTS.md`: 로컬 전용 유지보수 가이드 (git이 추적하지 않음)
- 글로벌 개발 철학: `~/.claude/CLAUDE.md`
