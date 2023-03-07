### ✅ git-commit-convention  
하나의 수정사항 당 하나의 커밋을 생성하기

<br>

타입 | 설명
-- | --
feat | 새로운 기능 추가
add | 코드 추가
fix | 버그 수정
docs | 문서 수정
style | 코드 formatting, 세미콜론(;), 코드 변경이 없는 경우
refactor | 코드 리팩터링
test | 테스트 코드, 리팩털링 테스트코드 추가(프로덕션 코드 변경X)
design | CSS 등 사용자 UI 디자인 변경
comment | 필요한 주석 추가 및 변경
rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우
misc | merge 충돌해결
chore | 빌드 업무 수정, 패키지 매니저 수정(프로덕션 코드 변경 X),  이미지 파일 업로드, 커밋 타입 중 해당 사항이 없을때
deploy | 통합 및 배포와 관련된 작업

<br>

### ✅ commit-rules
* Subject(제목)
  * 커밋 메시지 타입 첫 글자는 대문자로 작성한다.

* Body(설명)
  * 작업 설명글을 작성한다.

* Footer
  * issue tracker ID 명시하고 싶은 경우에 작성한다.
  * 여러 개의 이슈번호는 쉼표(,)로 구분한다.
  * 이슈 트래커 유형은 다음 중 하나를 사용한다. <br>
  Fixes: 이슈 수정중 (아직 해결되지 않은 경우) <br>
  Resolves: 이슈를 해결했을 때 사용 <br>
  Ref: 참고할 이슈가 있을 때 사용 <br>
  Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우) <br>

<br>


### ✅ commit-example
```
Feat: "회원 가입 기능 구현"

SMS, 이메일 중복확인 API 개발

Resolves: #123
Ref: #456
Related to: #48, #45
```