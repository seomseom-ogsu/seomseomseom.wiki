## 브랜치 종류

| 브랜치    | 역할           | 규칙                                                                                                    |
|----------|----------------|---------------------------------------------------------------------------------------------------------|
| main     | 배포 브랜치     | - 삭제하지 않는다. <br /> - 사용자에게 배포될 버전을 관리한다. <br /> - `develop` 브랜치가 머지될 브랜치이다. |
| develop  | 개발 브랜치     | -삭제하지 않는다. <br /> - feature 브랜치가 머지될 브랜치이다. |
| feature  | 기능 구현 브랜치 | -브랜치 이름은 feature/{기능이름}으로 한다. <br /> ex. feature/login |

## Merge 규칙
- `feature -> develop` Merge는 `Squash and Merge`로 한다.
- `develop -> main` Merge는 `Rebase & Merge`로 한다.

## Pull Request 규칙
- 모든 Pull Request명은 요약하여 간결하게 작성하되, 템플릿 내에 내용은 자세히 작성한다.

## 커밋 메세지 규칙
- 커밋 메세지는 [Angular JS Commit Convention](https://gist.github.com/stephenparish/9941e89d80e2bc58a153)을 따른다.
- 추가적으로 해당 브랜치에서 어떠한 작업인 지를 파악할 수 있도록 대략적인 작업을 명시한다.
- 해당 기능에 관련된 Issue가 있을 경우, Commit Message 뒤에 해당 이슈 번호를 명시한다.

```markdown
커밋 메시지 헤더
<type>(<scope>): <short summary>
  │       │             │
  │       │             └─⫸ 명령문, 현재 시제로 작성합니다. 대문자를 사용하지 않으며, 마침표로 끝내지 않습니다.
  │       │
  │       └─⫸ Commit Scope: animations|bazel|benchpress|common|compiler|compiler-cli|core|
  │                          elements|forms|http|language-service|localize|platform-browser|
  │                          platform-browser-dynamic|platform-server|router|service-worker|
  │                          upgrade|zone.js|packaging|changelog|dev-infra|docs-infra|migrations|
  │                          ngcc|ve
  │
  └─⫸ Commit Type: build|ci|docs|feat|fix|perf|refactor|test
The <type> and <summary> fields are mandatory, the (<scope>) field is optional.
```

### type에 들어갈 수 있는 항목
* feat: 새로운 기능 추가
* fix: 버그 수정
* docs: 문서 관련
* style: 스타일 변경 (포맷팅 수정, 들여쓰기 추가, 문장 수정 등..)
* refactor: 코드 리팩토링
* test: 테스트 관련 코드
* infra: CI/CD, 빌드 관련 파일 설정
* perf: 성능 개선
* chore: 그 외 자잘한 수정
* remove: 파일 및 폴더 삭제
* move: 파일 및 폴더 이동
* ex.
  - **branch** - feature/login
  - **commit** - `feat(layout): 로그인 레이아웃`