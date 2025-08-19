
작업 타입 | 작업내용
-- | --
🎯 feat | 해당 파일에 새로운 기능이 생김
✨ update | 기존에 있던 기능에서 새로운걸 추가
🎉 add | 없던 파일을 생성함, 초기 세팅
🐛 bugfix | 버그 수정
♻️ refactor | 코드 리팩토링
🩹 fix | 코드 수정
🚚 move | 파일 옮김/정리
🔥 del | 기능/파일을 삭제
🍻 test | 테스트 코드를 작성
💄 style | css
🙈 gitfix | gitignore 수정
🔨script | package.json 변경(npm 설치 등)
🌱merge | 다른 브랜치와의 병합


<!-- notionvc: c31ad2c5-51ce-4dce-a1a6-ea13a24dc15f -->

**주석**

- 주석 최대한으로 작성! (service단에서 Javadoc 이용하기!)
- 전체 주석은 Javadoc 한줄 주석은 //

**네이밍 컨벤션**

- 클래스명 : 파스칼 케이스. `MemberResponseDto`
- 변수명 : 카멜 케이스. `memberResponseDto`
- 필드명: 카멜 케이스. `userName`
- URL : 케밥 케이스. `member-response-dto`
- JSON : 스네이크 케이스. `i_am_good_person`
- 상수명 : 어퍼 케이스. `I_AM_GOOD_PERSON`
- DB 테이블 : 스네이크 케이스. `i_am_good_person`
- DB 컬럼명 : 스네이크 케이스. `i_am_good_person`


**포멧팅**

- 필요한 import문은 삭제하고 커밋
    - MAC : Ctrl + Option + O
    - Window : Ctrl + Alt + O
- 코드 한 번 포맷팅하고 커밋 (중괄호 등의 형식을 맞추기 위해서!)
    - MAC : Command + option + L
    - MAC : Command + option + L
    - Window : Alt + Control + L