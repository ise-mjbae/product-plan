# AI 쏙쏙 알림 기능 기획서

## 1. 개요

AI 쏙쏙 서비스에 알림 기능을 도입하여 학습 완료율 향상 및 운영 효율성을 제고한다.

## 2. 기능 구성

### 2.1 학습 미이수자 관리 기능

#### 2.1.1 기본 기능
- **설정 방법**: 학습 등록/수정 시 '이수율 푸시알림 관리' 체크박스 제공
- **발송 시점**: 학습 마감 5일/3일/1일 전 자동 발송
- **알림 메시지**: "⏰ 마감이 {N}일 남은 학습이 있어요!" (고정 문구)
- **수신 대상**: 앱 푸시알림을 허용한 미이수자

#### 2.1.2 사용자 경험
- 푸시알림 클릭 시 앱 실행 후 해당 학습으로 직접 이동
- 앱 내 알림 설정에서 '필수학습' 알림 토글 제공

#### 2.1.3 확장 기능 (선택사항)
- 알림 발송 일정 및 메시지 커스터마이징 기능

### 2.2 공지 기능

#### 2.2.1 캠페인 관리
- **생성**: 알림 내용, 발송 시간, 수신 대상 설정
- **수정**: 발송 전 캠페인 내용 변경 가능
- **삭제**: 발송 전 캠페인 삭제 가능
- **조회**: 전체 캠페인 목록 및 상세 정보 확인

#### 2.2.2 예약 발송
- 특정 시간 예약 발송 기능
- 시간 미설정 시 임시저장 가능

#### 2.2.3 발송 분석
- **생성 단계**: 예상 수신자 수 표시
- **발송 완료 후**: 
  - 총 발송 건수
  - 총 확인 건수
  - 사용자별 발송 내역 및 성공 여부

## 3. 기술 요구사항

### 3.1 시스템 구성요소
- 푸시 알림 서비스 연동
- 예약 작업 스케줄러
- 알림 발송 이력 관리 시스템
- 사용자 알림 설정 관리

### 3.2 데이터 관리
- 캠페인 정보 저장
- 발송 이력 및 성과 데이터 수집
- 사용자별 알림 설정 상태 관리

## 4. 시스템 구성도

### 4.1 전체 시스템 아키텍처

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile App]
        B[Admin Web]
    end
    
    subgraph "API Layer"
        C[Learning API]
        D[Notification API]
        E[Campaign API]
    end
    
    subgraph "Service Layer"
        F[Learning Service]
        G[Notification Service]
        H[Campaign Service]
        I[Scheduler Service]
    end
    
    subgraph "External Services"
        J[Push Notification Service<br/>FCM/APNS]
    end
    
    subgraph "Database"
        K[(Learning DB)]
        L[(Notification DB)]
        M[(Campaign DB)]
    end
    
    A --> C
    A --> D
    B --> E
    C --> F
    D --> G
    E --> H
    F --> K
    G --> L
    G --> J
    H --> M
    I --> G
    I --> H
```

### 4.2 학습 미이수자 알림 플로우

```mermaid
sequenceDiagram
    participant Admin as 관리자
    participant System as 스케줄러
    participant DB as 데이터베이스
    participant Push as 푸시 서비스
    participant User as 사용자
    
    Admin->>DB: 학습 등록 (알림 설정 ON)
    System->>DB: 매일 미이수자 체크
    DB-->>System: 마감임박 미이수자 목록
    System->>Push: 푸시 알림 발송 요청
    Push->>User: "⏰ 마감이 N일 남은 학습이 있어요!"
    User->>System: 푸시 알림 클릭
    System->>User: 해당 학습으로 이동
```

### 4.3 공지 캠페인 플로우

```mermaid
sequenceDiagram
    participant Admin as 관리자
    participant API as Campaign API
    participant DB as 캠페인 DB
    participant Scheduler as 스케줄러
    participant Push as 푸시 서비스
    participant Users as 사용자들
    
    Admin->>API: 캠페인 생성
    API->>DB: 캠페인 정보 저장
    API-->>Admin: 예상 수신자 수 표시
    
    Scheduler->>DB: 예약된 캠페인 확인
    DB-->>Scheduler: 발송 대상 캠페인
    Scheduler->>Push: 푸시 알림 발송
    Push->>Users: 공지 알림 전송
    Push-->>Scheduler: 발송 결과
    Scheduler->>DB: 발송 이력 저장
    
    Admin->>API: 캠페인 성과 조회
    API->>DB: 발송/확인 통계 조회
    DB-->>API: 통계 데이터
    API-->>Admin: 성과 리포트 제공
```