# 권태완 개인 포트폴리오

회로 기판에 연결된 랜 케이블 이미지와 블랙·딥블루 테마로 만든 개발 포트폴리오입니다. 홈의 대표 프로젝트와 카테고리별 작업 목록에서 프로젝트 상세와 GitHub 소스를 열 수 있습니다. 이미지는 HTML에 포함되어 파일 하나만 열면 됩니다. 대표 프로젝트는 moa(모아), RLOG, MLCalculator입니다. 상세 화면에서 모아 커뮤니티와 GitHub 소개 문서, RLOG 운영 사이트, MLCalculator 최신 릴리스를 열 수 있습니다.

웹, 모바일 게임, AI, Discord Bot 프로젝트를 소개하는 개인 홈페이지입니다. 블랙·다크블루 다크 모드와 라이트 모드를 지원합니다.

![다크 모드 미리보기](docs/preview.jpg)

`index.html`을 브라우저에서 바로 열면 됩니다. 외부 패키지·빌드·서버·API 키가 필요하지 않습니다.

## 포함 기능

- 전체 / HTML / 모바일 게임 / AI / Chat Bot / 앱·도구 필터
- 프로젝트 이름·설명·기술 검색, 필터와 검색 동시 적용
- 프로젝트별 상세 모달, 실제 GitHub 저장소 링크
- 상세 화면은 해당 프로젝트의 썸네일을 위에, 제목·설명·주요 기능을 아래에 표시
- PC·태블릿·모바일 반응형, 키보드 접근과 Escape로 모달 닫기
- 프로젝트 카드의 제목·본문·이미지를 누르거나 제목을 키보드로 선택해 상세 보기
- 라이트·다크 모드 전환 및 브라우저별 설정 저장, 첫 방문 시 다크 모드
- 이름·이메일·직함·자기소개 프로필과 GitHub 방문 버튼

## 내용 수정

기본 이름은 권태완, 이메일은 darong135@gmail.com입니다. HTML의 `profile-defaults` JSON에서 기본 정보를 수정할 수 있습니다. 프로필 카드의 GitHub 버튼은 https://github.com/taewan192 를 엽니다.

`index.html` 안의 `PROJECTS` 배열에서 프로젝트를 편집하세요. `categories`에는 `html`, `mobile`, `ai`, `chatbot`, `tools`를 여러 개 지정할 수 있습니다. 카테고리 숫자는 자동 계산됩니다. 설명과 세부 기능은 2026-10-22에 확인한 각 저장소 README를 바탕으로 작성했으며 카드 그래픽은 실제 화면 캡처가 아닌 프로젝트별 그래픽입니다.

현재 연결된 프로젝트는 총 9개입니다. HTML: RLOG·개인 포트폴리오 / 앱·도구: 하루체크·MLCalculator / 모바일 게임: Neon Drop·Sudoku / AI: LDPlayer Deep RL / Chat Bot: MillionLords Bot·MillionLords 가입 봇. 하루체크와 MLCalculator는 HTML 필터에 포함하지 않습니다.

GitHub 계정: https://github.com/taewan192

Figma 디자인: https://www.figma.com/design/n90EzWm0ST8mqAI29SAskq

Figma의 디자인 화면과 HTML 소스는 각각 수정하는 파일이며 자동 동기화되지 않습니다. 현재 Sites 미리보기는 소유자만 열 수 있는 비공개 배포입니다.


## 저장소 구성

- `index.html`: HTML·CSS·JavaScript와 프로젝트 데이터가 포함된 독립 실행 파일
- `docs/preview.jpg`: 블랙·다크블루 테마 미리보기

이 저장소의 파일을 올리는 것만으로 GitHub Pages가 활성화되지는 않습니다. 파일을 내려받아 직접 열거나 정적 호스팅에 배포할 수 있습니다.


## 프로젝트 상세 화면

![썸네일과 설명이 함께 나오는 상세 화면](docs/detail-preview.jpg)
