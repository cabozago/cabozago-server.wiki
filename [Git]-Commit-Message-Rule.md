#### Git 커밋 메시지를 잘 쓰려고 노력해야하는 이유
1. 더 좋은 커밋 로그 가독성
2. 더 나은 협업과 리뷰 프로세스
3. 더 쉬운 코드 유지보수

## 1. 좋은 커밋 메시지를 위한 약속
1. 제목과 본문을 한 줄 띄워 분리하기
2. 제목은 영문 기준 50자 이내로
3. 제목 첫글자를 대문자로
4. 제목 끝에 . 금지
5. 제목은 명령조로
6. 본문은 영문 기준 72자마다 줄 바꾸기
7. 본문은 어떻게보다 **무엇을, 왜**에 맞춰 작성하기

## 2. 커밋 메시지 구조
헤더는 필수이며, 범위(scope), 본문(body), 바닥글(footer)은 선택사항입니다.
~~~
<type>(<scope>): <subject>          -- 헤더
<BLANK LINE>
<body>                              -- 본문
<BLANK LINE>
<footer>                            -- 바닥글
<type>은 해당 커밋의 성격을 나타내며 아래 중 하나여야 합니다
~~~

### Header
#### type (커밋 종류)
* feat: 새로운 기능 추가
* fix: 버그 수정
* docs: 문서 수정
* style: 코드 스타일 변경 (코드 포매팅, 세미콜론 누락 등)
* design: 사용자 UI 디자인 변경 (CSS 등)
* test: 테스트 코드, 리팩토링 (Test Code)
* refactor: 리팩토링 (Production Code)
* build: 빌드 파일 수정
* ci: CI 설정 파일 수정
* perf: 성능 개선
* chore: 자잘한 수정이나 빌드 업데이트
* rename: 파일 혹은 폴더명을 수정만 한 경우
* remove: 파일을 삭제만 한 경우

#### scope
선택사항이며, 변경된 부분을 직접적으로 표기합니다.<br/>
EX) 함수가 변경되었으면 함수명, 메소드가 추가되었으면 클래스명 기입 등<br/>

#### subject
첫 글자는 대문자로 입력합니다.<br/>
마지막에는 .(period)을 찍지 않습니다.<br/>
영문 기준 최대 50자를 넘지 않습니다.<br/>
제목은 명령문의 형태로 작성합니다. (동사원형 사용)<br/>

### Body
각 줄은 최대 72자를 넘지 않도록 합니다.<br/>
어떻게 변경했는지보다, 무엇을 변경했고, 왜 변경했는지를 설명합니다.

### Footer
선택사항이며, 관련된 이슈를 언급합니다. Ex) Fixes: #1, #2 <br/>
주로 Closes(종료), Fixes(수정), Resolves(해결), Ref(참고), Related to(관련) 키워드를 사용합니다. <br/>
저는 개인 저장소에 커밋할 때는 '[feat] XX 구현', '[fix] XX 수정' 등으로 간단하게 작성합니다.<br/>

### examples
~~~
feat($browser): onUrlChange event (popstate/hashchange/polling)

Added new event to $browser:
- forward popstate event if available
- forward hashchange event if popstate not available
- do polling when neither popstate nor hashchange available

Breaks $browser.onHashChange, which was removed (use onUrlChange instead)
~~~
~~~
fix($compile): couple of unit tests for IE9

Older IEs serialize html uppercased, but IE9 does not...
Would be better to expect case insensitive, unfortunately jasmine does
not allow to user regexps for throw expectations.

Closes #392
Breaks foo.bar api, foo.baz should be used instead
~~~


### References
* https://meetup.toast.com/posts/106
* https://cbea.ms/git-commit/
* https://blog.ull.im/engineering/2019/03/10/logs-on-git.html
* https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue
* https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit