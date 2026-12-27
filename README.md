# 공인중개사 동차 학습실

공인중개사 제38회(2027년) 1차·2차 동차 합격을 준비하는 설치형 웹앱입니다.

- 앱 주소: https://yonseikimminchan.github.io/realtor-study/
- 홈 화면에 추가하면 인터넷 없이도 볼 수 있습니다.
- 로그인하면 기기끼리 학습 기록이 이어집니다.

`index.html`, `data/`, `files.json`은 자동으로 만들어지는 파일이라 직접 고치지 않습니다. 비밀번호나 개인정보는 이 저장소에 올리지 마세요.

## index.html에 바로 넣은 것

원본에서 다시 만들 때 빠지지 않게 옮겨 주세요.

- 상태바 띠(2026. 12. 27.): iPhone·iPad 홈 화면 앱에서 맨 위가 흐려지는 것을 막는다. `<style>` 끝의 `#sb`·`.ios` 규칙, `</head>` 앞의 `navigator.standalone` 스크립트, `<body>` 바로 뒤의 `<div id="sb">`와 스크립트까지 셋이 한 묶음이다. 같은 내용이 patent-study의 `src/app/app.css`와 `src/app/build.py`에도 있다.
