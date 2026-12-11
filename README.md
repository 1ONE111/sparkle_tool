# 스파클 툴: 광고대행사 실무 자동화 도구 모음

광고대행사 기획팀에서 인플루언서·바이럴 캠페인을 운영하며 반복되던 일을 줄이려고 직접 만든 윈도우 프로그램 7개입니다.
링크를 모아 지표를 긁고, 후보를 찾고, 원고를 검수하고, 이벤트 당첨자를 고르고, 바이럴 내역을 정리하는 일까지 캠페인 흐름 순서대로 정리했습니다.
각 프로그램의 코드·빌드 방법·이력은 저장소 링크에 있습니다.

| 단계 | 프로그램 | 하는 일 | 기술 | 저장소 |
|---|---|---|---|---|
| 섭외 | 블로거 서쳐 | 레퍼런스 블로그와 주제가 비슷한 블로거 후보 찾기 | C# (.NET Framework) | [blogger-searcher](https://github.com/1ONE111/blogger-searcher) |
| 섭외 · 결과 | 네이버 크롤러 2.0 | 카페 · 블로그 · 지식iN 지표를 URL 목록으로 모아 엑셀로 | Python, PySide6, Selenium | [naver-crawler](https://github.com/1ONE111/naver-crawler) |
| 섭외 | 인스타 크롤러 1.0 | 인스타 계정별 팔로워 + 최근 피드 · 릴스 평균 지표 | Python, PySide6 | [insta-crawler](https://github.com/1ONE111/insta-crawler) |
| 검수 | 원고 검수기 | 블로그 원고(.docx)와 게시된 글 대조 | C# (.NET Framework) | [manuscript-checker](https://github.com/1ONE111/manuscript-checker) |
| 검수 | 원고 검수기 (인스타) | 원고(.docx)와 인스타 캡션 대조, 설치 없는 HTML 한 장 | HTML, JavaScript | [insta-manuscript-checker](https://github.com/1ONE111/insta-manuscript-checker) |
| 이벤트 | 추첨 도우미 | 카페 이벤트 응답을 읽어 게시글 확인 → 당첨자 리스트 엑셀 | C# (.NET Framework) | [raffle-helper](https://github.com/1ONE111/raffle-helper) |
| 보고 | 카페초벌용 | 카페 글 링크 수천 개를 팀 바이럴 내역 양식으로 초벌 정리 | Python, tkinter | [cafe-draft](https://github.com/1ONE111/cafe-draft) |

---

## 네이버 크롤러 2.0 · [naver-crawler](https://github.com/1ONE111/naver-crawler)

![네이버 크롤러 화면](https://raw.githubusercontent.com/1ONE111/naver-crawler/main/docs/screenshot.png)

팀에서 쓰던 크롤링 프로그램이 크롬 115 이후 실행되지 않아 새로 만든 버전입니다.

- 카페 정보 · 카페 게시글 · 카페 평균 조회수 · 블로그 정보 · 블로그 포스팅 · 지식iN, 6가지 지표를 URL 목록으로 수집
- 글이 섞인 텍스트나 txt · csv · xlsx 파일에서 링크만 골라 읽고, naver.me 단축 링크도 처리
- 결과를 팀 리스트 양식 그대로 엑셀로 저장. 방문자 위젯이 없는 블로그는 멈추지 않고 '제외 목록' 시트로
- 블로그는 크롬 없이 여러 개를 동시에 처리하고, 빈 값만 크롬 화면으로 다시 확인
- 네이버 화면이 바뀌어도 화면 요소 → 내부 API 응답 → 본문 텍스트 순으로 여러 방법을 시도

## 인스타 크롤러 1.0 · [insta-crawler](https://github.com/1ONE111/insta-crawler)

![인스타 크롤러 화면](https://raw.githubusercontent.com/1ONE111/insta-crawler/main/docs/insta-screenshot.png)

인플루언서 후보 계정의 팔로워와 최근 반응을 한 번에 비교하려고 만들었습니다.

- 프로필 링크 · @아이디 · 앱 공유 링크를 넣으면 계정별 팔로워와 최근 게시물 평균 좋아요 · 댓글 · 조회수를 수집
- 피드 / 릴스 기준을 토글로 나누고, 기준마다 따로 엑셀 저장
- 좋아요를 숨긴 게시물, 비공개 계정, 게시물이 모자란 경우를 비고에 남김
- 로그인은 크롬 창에서 한 번만 하고, 수집은 저장된 로그인 정보로 크롬 없이 진행

## 블로거 서쳐 · [blogger-searcher](https://github.com/1ONE111/blogger-searcher)

![블로거 서쳐 화면 (예시 데이터)](https://raw.githubusercontent.com/1ONE111/blogger-searcher/main/docs/preview.png)

네이버 크롤러와 이어 쓰는 앱입니다.

- 레퍼런스 블로그 주소를 넣으면 최근 공개 글 제목의 단어 빈도를 비교해 주제가 겹치는 블로거 후보를 찾음
- 이미 컨택한 블로그 목록은 결과에서 제외
- 고른 후보 주소를 TXT로 저장 → 네이버 크롤러에 넣어 바로 지표 수집
- 로그인 없이 공개 검색을 쓰고, 원하면 네이버 검색 API로 바꿀 수 있음

## 원고 검수기 · [manuscript-checker](https://github.com/1ONE111/manuscript-checker)

![원고 검수기 화면 (예시 데이터)](https://raw.githubusercontent.com/1ONE111/manuscript-checker/main/docs/preview.png)

블로거에게 보낸 수정 원고가 실제 글에 반영됐는지 하나씩 대조하던 일을 자동으로 확인합니다.

- 원고(.docx)의 표시를 읽음: 빨간 취소선은 지울 곳, 노란 형광펜은 고친 문구, 워드 변경 내용 추적까지
- 게시된 블로그 글과 비교해 삭제 · 수정 미반영, 링크 누락 · 주소 끝 공백, 태그 누락 · 오타, 표 숫자 · 취소선, 깨진 글자를 찾음
- 결과를 게시일별 시트의 검수 엑셀 양식으로 저장. 수정할 곳이 있는 행은 빨간색으로 표시
- 별도 설치 없이 Windows에 들어 있는 C# 컴파일러로 빌드

## 원고 검수기 (인스타) · [insta-manuscript-checker](https://github.com/1ONE111/insta-manuscript-checker)

원고 검수기의 인스타 버전입니다. 설치 없이 HTML 파일 하나를 브라우저로 엽니다.

- 원고(.docx)와 붙여 넣은 캡션을 대조해 블로그 버전과 같은 규칙으로 검수
- 인스타 규칙에 맞춘 확인: 해시태그 · @멘션 누락과 오타, 캡션 2,200자 · 해시태그 30개 한도
- 원고와 캡션은 브라우저 안에서만 읽고, 작업 내용은 새로고침해도 유지

## 추첨 도우미 · [raffle-helper](https://github.com/1ONE111/raffle-helper)

카페 소문내기 이벤트 응답(네이버폼 raw)을 넣으면 게시글을 확인해 당첨자 리스트 엑셀을 만듭니다.

- 네이버 카페 · 디시 글을 자동으로 읽어 조회수, 카페 가입자 수, 링크 · 이미지 · 표 여부를 확인
- 판정 규칙: 제외 대상(작은 카페, 개인 채널, 삭제 글 등), 중복 게시글, 커뮤니티 중복, 정성도 상 · 중 · 하, 본문이 똑같은 복붙 의심
- 이벤트 글 댓글 닉네임과 응답 닉네임 대조, 자동으로 못 읽는 사이트는 '직접 검토' 화면으로
- 월별 당첨 이력을 기록해 3개월 안의 선착순 당첨자를 자동으로 제외
- 응답의 이름 · 연락처는 프로그램 밖으로 보내지 않음

## 카페초벌용 · [cafe-draft](https://github.com/1ONE111/cafe-draft)

![카페초벌용 화면](https://raw.githubusercontent.com/1ONE111/cafe-draft/main/docs/screenshot.png)

한 번에 수천 개씩 쌓이는 카페 바이럴 글을 팀 바이럴 내역 시트에 손으로 옮기던 일을 초벌로 채웁니다.

- 링크와 시작 번호만 넣으면 내역 시트 열 순서대로 한 줄씩 채우고, 같은 양식(머리글 · 필터 · 드롭다운)의 엑셀로 저장
- 본문유형 판정: 그림이 있으면 이미지형(링크 걸린 배너는 제외), 없으면 브랜드가 본문 · 댓글 중 어디 있는지와 질문인지로 댓글형 / 게시글형
- 스팟 프로모션 기간을 날짜 입력 없이 글 날짜와 행사 문구로 직접 찾음
- 제목유형 · 제목내용은 기존 제목 1,077개로 학습한 분류기(외부 라이브러리 없는 나이브 베이즈)
- 자동으로 정하지 못한 칸은 비우고 '확인 목록' 시트에 이유를 남김
- 기존 내역 1,046건으로 검증: 본문유형 95.2%, 스팟 판정 276건 중 274건, 카테고리 · 규모 · 성별 · 연령 98.9~100%

---

카페초벌용 저장소는 광고주 브랜드 이름을 가린 공개용 사본입니다.
