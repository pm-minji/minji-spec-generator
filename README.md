# 민지야 (Spec Generator) 🎀

PM 수준의 기획 문서를 자동 생성하는 AI 스킬입니다.

## ✨ 특징

- **3개 문서 자동 생성**: requirements.md, design.md, tasks.md
- **안전한 개발 순서**: FE → BE (DB 변경은 마지막)
- **요구사항 추적**: 모든 작업에 요구사항 번호 연결
- **기존 자산 우선**: 새로 만들기보다 재사용 권장

## 📦 설치

### 방법 1: Git Clone

```bash
cd your-project
git clone https://github.com/{username}/minji-spec-generator.git /tmp/minji
cp -r /tmp/minji/spec-generator .agent/skills/planning/
rm -rf /tmp/minji
```

### 방법 2: 수동 복사

1. 이 저장소에서 `spec-generator` 폴더를 다운로드
2. 프로젝트의 `.agent/skills/planning/` 폴더에 복사

## 🚀 사용법

```
"민지야, 캘린더 공유 기능 기획해줘"
```

또는

```
"민지야, 푸시 알림 시스템 기획해줘.
- 공연 D-1, 당일 알림
- 사용자가 on/off 가능"
```

## 📄 결과물

```
docs/specs/{feature-name}/
├── requirements.md  # 요구사항 + 수락 기준
├── design.md        # 설계 + 코드 예시
└── tasks.md         # 작업 체크리스트 (FE→BE 순서)
```

### requirements.md 예시

```markdown
### 요구사항 1: 알림 설정 관리

**사용자 스토리:** 팬으로서, 알림 종류별로 on/off 설정을 하고 싶습니다.

#### 수락 기준

1. THE System SHALL 알림 타입별 설정을 저장한다
2. WHEN 사용자가 알림을 끄면 THE System SHALL 해당 알림을 발송하지 않는다
```

### tasks.md 예시

```markdown
- [ ] 1. 알림 설정 UI [FE]
  - [ ] 1.1 설정 페이지 컴포넌트 [필수]
    - _요구사항: 1.1, 1.2_
  - [ ]* 1.2 스토리북 작성 [선택]

- [ ] 2. 체크포인트 - UI 검증
```

## 🎯 설계 원칙

### 1. 기존 자산 우선

```
우선순위:
1. 기존 기능 그대로 사용
2. 기존 기능 확장
3. 기존 패턴 따라 새로 생성
4. 새로운 패턴 도입 (마지막 수단)
```

### 2. 점진적 변경

- ❌ 기존 컬럼 삭제/변경
- ✅ 새 컬럼 추가 → 병행 운영 → 검증 → 레거시 제거

### 3. 안전한 순서

```
FE (UI) → BE (API) → BE (DB) → FE (연결)
```

DB 변경은 되돌리기 어려우므로 가장 마지막에!

## 📁 파일 구조

```
spec-generator/
├── SKILL.md              # 메인 스킬 문서
└── templates/
    ├── requirements.md   # 요구사항 템플릿
    ├── design.md         # 설계 템플릿
    └── tasks.md          # 작업 템플릿
```

## 🤝 기여

이슈와 PR 환영합니다!

## 📜 라이선스

MIT License
