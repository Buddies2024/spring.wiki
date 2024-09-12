# 전체 작업 방식

1. `이슈 생성`
2. `브렌치 생성`
3. `PR 하기 (한 명 이상의 승인 받기)`
4. `merge 후 작업 브랜치 삭제`

---

## 브랜치 네이밍 
- 소문자와 하이픈 사용

Branch | Description | Example
-- | -- | --
`main` | 제품으로 출시될 수 있는 브렌치 <br>배포 이력 관리 | main |
| `develop` | 개발 브렌치<br>배포 가능한 상태일 때, main 브렌치로 합병 | develop |
| `feature` | 새로운 기능 개발 | back/feature/login-api |
| `bugfix` | 버그 수정 | front/bugfix/login-api |
| `release` | 출시 버전을 준비하는 브렌치 | release-1.2 |
| `hotfix` | 출시 버전에서 발생한 버그를 수정하기 위한 브렌치 | release-1.2.1 |


---

## 커밋 메시지 규칙

### 형식

```text
<타입>: <내용> (<Git 이슈번호>)
```

###  예시

```text
feat: 회원 api 구현 (#1)
```

### 타입

type | description
-- | --
feat | 새로운 기능 구현
fix | 버그 수정
docs | 문서 작성 및 수정<br>ex. README.md |  
style | 코드 스타일 관련 수정<br>ex. 들여쓰기, 세미콜론 누락 etc |  
refactor | 코드 리팩토링
test | 테스트 코드 수정
chore | 설정 추가 및 변경<br>ex. .gitignore, applicaton.properties etc |  
build | 개발 환경 구축
rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업
remove | 파일 삭제


---

## 이슈 작성법
### 이슈 제목: <작업 내용 요약>
- 예) 사용자 로그인 시스템 개선

- 깃 이슈 예시
```text
## 작업 요약
사용자 로그인 시스템의 보안성 및 사용자 경험을 개선.

## 작업 세부 사항
- [ ] 비밀번호 복구 기능 구현
- [ ] 2단계 인증 시스템 추가
- [ ] 소셜 로그인 기능 통합

## 스크린샷
```

---

## PR 작성법

### PR 제목: <작업 내용 요약>
- 예) 사용자 로그인 시스템 개선

### ISSUE 키워드
> PR 시 작성하는 메세지에서 지원되는 키워드를 사용하여 issue에 연결할 수 있습니다. 
종료 키워드는 다음과 같습니다.
    
- **close**
- **closes**
- **closed**
- **fix**
- **fixes**
- **fixed**
- **resolve**
- **resolves**
- **resolved**

### 예시

```text
## Work Description
> 한 줄 요약

- 설명 1

## ISSUE
- closed #이슈번호

## Screenshot
 - 동영상, 사진, 로그 등등
 - ex) 로그, 포스트맨 등

## To Reviewers
리뷰어에게 하고 싶은 말

## Reference
도움이 되었거나, 참고했던 사이트(코드링크)
```