# 감정 일기 서비스 API 명세서 상세 설명

### 1. 일기 관련 API (/api/diaries)

## 1.1 주요 기능

- **조회** (GET /api/diaries/{date})
    - 특정 날짜의 일기 정보 조회
    - 감정, 내용, 태그, 이미지 목록 반환
- **작성** (POST /api/diaries/{date})
    - 감정과 태그는 필수
    - 감정 8가지: HAPPY, SAD, ANGRY, SCARED, SURPRISED, INTERESTED, DISGUSTED, ASHAMED
    - 태그 1-3개, 내용 1000자 제한

## 1.2 수정 기능의 PUT/PATCH 차이

- **PUT (전체 수정)**:
    
    ```json
    PUT /api/diaries/2024-12-06
    {
      "emotion": "HAPPY",
      "content": "오늘은...",
      "tags": ["행복", "데이트"]
    }
    // 모든 필드 필수, 누락 시 null로 처리
    ```
    
- **PATCH (부분 수정)**:
    
    ```json
    PATCH /api/diaries/2024-12-06
    {
      "emotion": "HAPPY"// 필요한 필드만 전송 가능
    }
    // 전송한 필드만 수정, 나머지는 기존 값 유지
    ```
    
- **이미지 관리**:
    - 업로드: POST /api/diaries/{date}/images
    - 삭제: DELETE /api/diaries/{date}/images/{imageId}

### 2. 통계 관련 API (/api/reports)

## 2.1 API 경로 형식 차이점 설명

- **일기 API**: 날짜 포맷 사용 (/api/diaries/2024-12-06)
    - 하루 단위 일기 관리에 적합
    - 캘린더 UI와 직접 연동 용이
    - REST API에서 날짜 표현이 자연스러움
- **리포트 API**: year/month 분리 (/api/reports/2024/12)
    - 월간 통계에 더 적합
    - 월 단위 이동이 쉬움 (2024/12 → 2025/1)
    - 통계 쿼리 작성이 용이
    - 프론트엔드에서 월 이동 구현이 편리

## 2.2 통계 종류

- 월간 감정 통계: GET /api/reports/emotions/{year}/{month}
- 월간 태그 통계: GET /api/reports/tags/{year}/{month}
- 월간 요약 통계: GET /api/reports/summary/{year}/{month}

### 3. 공통 사항

- JWT 인증 필요 (Authorization: Bearer {token})
- 응답은 모두 JSON 형식
- 서버: localhost:8080
- Swagger 문서: https://app.swaggerhub.com/apis/rlagustn9797/emotion-diary-api/1.0.0


