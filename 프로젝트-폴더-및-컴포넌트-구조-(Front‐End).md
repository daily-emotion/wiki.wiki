## 레이어 기반 폴더 구조 (Layer-Based Architecture)

이 프로젝트에서는 **레이어 기반 폴더 구조 (*Layer-Based Architecture*)**가 적용되었습니다.

- 레이어 기반 폴더 구조 (*Layer-Based Architecture*)는 애플리케이션의 역할과 책임에 따라 폴더와 파일을 분리하는 방식입니다.
- **레이어 (*Layer*)**를 기반으로 설계되며, UI, 상태 관리, API 호출, 비즈니스 로직 등 각 레이어를 독립적으로 나누어 관리합니다.
- 역할이 명확히 나뉘어 있기 때문에 구조를 이해하기 쉽습니다.
- **규모가 작거나 중간 정도의 애플리케이션**에 적합합니다.


## 프로젝트 폴더 구조
```
src/
├── assets/                       # 정적 자산(이미지, 폰트, 아이콘 등)을 저장
│
├── components/                   # 재사용 가능한 UI 컴포넌트를 모아놓은 폴더
│   ├── common/                   # 공통적으로 사용하는 UI 컴포넌트
│   │   ├── Header.js             # 애플리케이션 상단 헤더 컴포넌트
│   │   ├── Footer.js             # 애플리케이션 하단 푸터 컴포넌트
│   │   ├── Buttons.js            # 다양한 스타일의 버튼 컴포넌트
│   │   ├── Icons.js              # 공통 아이콘 컴포넌트
│   │   └── Modal.js              # 모달 창 컴포넌트
│   │
│   ├── diary/                    # 다이어리 관련 컴포넌트
│   │   ├── CreateDiaryForm.js    # 다이어리 생성 폼 컴포넌트
│   │   ├── UpdateDiaryForm.js    # 다이어리 수정 폼 컴포넌트
│   │   └── DiaryDetailView.js    # 다이어리 상세보기 화면 컴포넌트
│   │
│   ├── calendar/                 # 달력 관련 컴포넌트
│   │   ├── Cell.js               # 달력 셀 컴포넌트
│   │   ├── Grid.js               # 달력 그리드 컴포넌트
│   │   └── Header.js             # 달력 헤더 컴포넌트
│   │
│   └── report/                   # 보고서 관련 컴포넌트
│       ├── Chart.js              # 데이터 시각화를 위한 차트 컴포넌트
│       └── MonthReport.js        # 월별 보고서 컴포넌트
│
├── pages/                        # 페이지 단위로 구성된 컴포넌트
│   ├── LoginPage.js              # 로그인 페이지
│   ├── DiaryPage.js              # 다이어리 페이지
│   ├── MainPage.js               # 메인 대시보드 페이지
│   └── ReportPage.js             # 보고서 페이지
│
├── services/                     # API 호출 및 비즈니스 로직을 처리하는 서비스 모듈
│   ├── api.js                    # 공통 API 설정 및 유틸리티 함수
│   ├── auth/                     # 인증 관련 API 로직
│   ├── diary/                    # 다이어리 관련 API 로직
│   ├── calendar/                 # 달력 관련 API 로직
│   ├── chart/                    # 차트 데이터 처리 API 로직
│   └── report/                   # 보고서 관련 API 로직
│
├── hooks/                        # 커스텀 훅을 저장하는 폴더
├── utils/                        # 공통적으로 사용하는 유틸리티 함수 저장
├── styles/                       # 전역 및 공통 스타일 폴더
└── stores/                       # zustand 전역 상태 관리를 위한 스토어 설정
```