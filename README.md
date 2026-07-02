# issue-system

Claude Code 기반 개인 이슈 관리 템플릿

GitHub Issue 없이 로컬에서 작업을 추적한다. `issues/` 폴더를 프로젝트에 복사하는 것만으로 세팅이 끝난다.

> Claude Code에 작업 컨텍스트를 넘기고, 이후 포트폴리오·성과 기록용 문서로 정리하기 쉽다.

## 사용법

**1단계: 레포 클론 (최초 1회)**

```bash
git clone https://github.com/Kjiw0n/issue-system.git ~/dev/issue-system
```

**2단계: 새 프로젝트에 복사**

```bash
cp -r ~/issue-system/issues/ /path/to/your-project/issues/
```

**3단계: `.gitignore`에 추가 (개인용으로만 쓸 경우)**

```
issues/
```

## 구성

| 파일 | 역할 |
|------|------|
| `CLAUDE.md` | Claude Code 워크플로우 규칙 |
| `README.md` | 이슈 관리 규칙 전체 설명 |
| `template.md` | 새 이슈 파일 템플릿 |
| `backlog.md` | 작업 후보 목록 |
| `items/` | 개별 이슈 파일 저장 위치 |
