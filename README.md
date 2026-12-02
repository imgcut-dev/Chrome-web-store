# 밑줄 노트

<img src="icons/icon128.png" width="96" alt="밑줄 노트 아이콘">

웹페이지에서 드래그한 문장이나 이미지를 우클릭 메뉴로 저장하고, 저장한 내용을 한 곳에서 확인할 수 있는 Chrome 확장 프로그램입니다.

**현재 버전:** `1.2.4`  
**확장 포맷:** Manifest V3

## 주요 기능

- 웹페이지의 선택한 문장 또는 이미지를 우클릭 메뉴로 저장
- 저장한 문장과 페이지 연결 링크 보관
- 페이지의 OG 이미지 또는 Twitter 이미지 자동 가져오기
- 저장한 항목을 팝업, 독립 창, 사이드 패널 중 선택한 방식으로 확인
- 저장한 웹사이트별 카테고리 필터
- 저장 날짜별 달력 보기
- 저장한 문장 복사 및 삭제
- Chrome 텍스트 프래그먼트를 사용해 원문 페이지의 해당 문장 위치로 이동
- 독립 창의 위치와 크기 기억

## 표시 방식

확장 프로그램 아이콘을 누르는 방식은 설정 화면에서 변경할 수 있습니다.

| 방식 | 설명 |
|---|---|
| 팝업 | 툴바 아이콘 아래에서 열림 |
| 새 창 | 이동·크기 조절이 가능한 독립 창으로 열림 |
| 사이드 패널 | Chrome 사이드 패널에서 열림 |

사이드 패널은 지원하지 않는 브라우저에서는 새 창 방식으로 전환됩니다.

## 사용 방법

1. Chrome에서 웹페이지를 열어 저장할 문장을 드래그합니다.
2. 선택한 문장에서 마우스 우클릭 후 **밑줄 노트**를 선택합니다.
3. 이미지를 저장하려면 이미지 위에서 마우스 우클릭 후 **밑줄 노트**를 선택합니다.
4. Chrome 툴바의 밑줄 노트 아이콘을 누르면 저장된 항목을 확인할 수 있습니다.

## 로컬 설치

Chrome의 개발자 모드를 사용해 이 저장소를 직접 설치할 수 있습니다.

1. 이 저장소를 다운로드하거나 복제합니다.
   ```bash
   git clone https://github.com/imgcut-dev/Chrome-web-store.git
   ```
2. Chrome에서 `chrome://extensions`를 엽니다.
3. 오른쪽 상단의 **개발자 모드**를 활성화합니다.
4. **압축해제된 확장 프로그램을 로드합니다**를 선택합니다.
5. 복제한 저장소 폴더를 선택합니다.

## 프로젝트 구조

```text
Chrome-web-store/
├── manifest.json   # 확장 프로그램 설정 및 권한
├── background.js   # 우클릭 메뉴, 저장소, 창·패널 관리
├── popup.html      # 저장 목록 및 설정 화면 UI
├── popup.js        # 목록, 카테고리, 달력 및 필터 기능
├── icons/          # 확장 프로그램 아이콘
└── docs/
    ├── privacy-policy.html
    ├── privacy-policy-en.html
    └── store/
```

## 사용 권한

이 확장 프로그램은 다음 Chrome 권한을 사용합니다.

- `contextMenus`: 문장 및 이미지를 저장하는 우클릭 메뉴 생성
- `storage`: 저장한 문장, 표시 방식, 창 위치 저장
- `activeTab`: 현재 활성 탭의 OG 이미지 조회
- `scripting`: 제한된 범위의 페이지 메타데이터 조회 및 상태 토스트 표시
- `sidePanel`: 사이드 패널 표시 지원

## 개인정보

사용자가 저장한 문장과 이미지 주소는 Chrome의 로컬 저장소에 보관됩니다. 별도의 서버로 전송되지 않습니다.

- [개인정보 처리방침 — 한국어](docs/privacy-policy.html)
- [Privacy Policy — English](docs/privacy-policy-en.html)

## 기술 정보

- JavaScript
- HTML
- Chrome Extension Manifest V3
- Chrome Storage API
- Chrome Context Menus API
- Chrome Side Panel API

## 라이선스

현재 저장소에 라이선스 파일이 포함되어 있지 않습니다. 저장소 코드를 재배포하거나 상업적으로 활용하기 전에 저장소 소유자와 확인해 주세요.
