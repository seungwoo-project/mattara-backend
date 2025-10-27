# Git Branch Strategy

## 브랜치 구조
- `main`: 운영 환경 배포 브랜치
- `develop`: 개발 환경 통합 브랜치
- `feature/기능명`: 기능 개발 브랜치
- `hotfix/버그명`: 긴급 버그 수정 브랜치

## 작업 플로우
1. `develop`에서 `feature/기능명` 브랜치 생성
2. 기능 개발 후 `develop`으로 PR
3. 코드 리뷰 후 머지
4. `develop` 테스트 완료 후 `main`으로 머지

## 커밋 메시지 규칙
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드
- `chore`: 빌드 업무, 패키지 매니저 설정

예시: `feat: 사용자 회원가입 API 구현`
