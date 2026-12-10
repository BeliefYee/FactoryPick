# FactoryPick

> 전국 공장과 생산 제품 정보를 한눈에 탐색하는 지도 기반 웹 서비스

FactoryPick은 공장의 위치, 기업 정보, 생산 제품을 연결해 원하는 제조업체를 찾고 지역·업종별 산업 분포를 확인할 수 있는 프로젝트입니다. 공공데이터와 CSV로 확보한 공장 정보를 검색, 지도, 상세 정보, 통계 화면으로 제공하며, 관리자 화면에서 데이터를 관리할 수 있습니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 지도 기반 탐색 | 카카오 지도에 공장을 업종별 아이콘으로 표시하고, 현재 지도 영역의 공장을 조회 |
| 복합 검색 | 지역·시군구·카테고리·생산 제품과 공장명·기업명·주소 조건으로 검색 |
| 공장·제품 상세 | 공장별 생산 제품과 제품별 생산 공장을 연결해 조회 |
| 지도 클러스터링 | 같은 주소와 가까운 위치의 공장을 묶어 표시하고, 확대 또는 선택 목록으로 개별 공장 탐색 |
| 분포 통계 | DB에 등록된 전체 데이터를 기준으로 지역별·카테고리별·제품별 공장 수 시각화 |
| 관리자 기능 | 로그인·로그아웃, 공장·제품 등록·수정·삭제, 공장과 생산 제품의 연결 관리 |
| 데이터 수집 | 공공데이터 API 수집, CSV 업로드, 중복 데이터 갱신 및 CSV 처리 이력 조회 |
| 주소 좌표 변환 | 카카오 로컬 API로 주소를 위도·경도로 변환하고 처리 상태 관리 |

## Architecture

### Runtime Architecture

아래는 저장소에 구성된 로컬 개발 환경의 실행 구조입니다.

```mermaid
flowchart LR
    User[사용자 / 관리자] --> UI[React SPA]
    Vite[Vite 개발 서버 :5173] -->|프론트엔드 제공| UI
    UI -->|/api 요청| Vite
    Vite -->|개발 프록시| API[Spring Boot REST API :8080]
    UI -->|지도 표시| Maps[Kakao Maps JavaScript SDK]
    API -->|Spring JDBC| DB[(MySQL)]
    API -->|공장 정보 수집| Public[공공데이터포털 API]
    API -->|주소 좌표 변환| Local[Kakao Local REST API]
```

- React SPA에서 지도·목록·상세·통계·관리 화면을 구성하고, 백엔드 REST API로 데이터를 조회합니다.
- 개발 환경에서는 Vite가 `/api` 요청을 Spring Boot로 프록시합니다.
- 백엔드는 Controller·Service·Repository 계층으로 구성하며, `NamedParameterJdbcTemplate`을 사용해 SQL을 실행합니다. 통계 등 단순 조회는 Controller에서 Repository를 직접 호출합니다.
- 지도 표시와 클러스터링은 프론트엔드에서 처리하고, 백엔드는 지도 영역과 검색 조건에 해당하는 공장의 좌표·주소·카테고리를 제공합니다.
- 공공데이터 수집과 주소 좌표 변환은 백엔드에서 외부 API를 호출해 처리합니다.

### Authentication

```mermaid
sequenceDiagram
    participant C as 관리자 브라우저
    participant A as Spring Boot
    participant D as MySQL
    C->>A: 아이디 / 비밀번호로 로그인
    A->>D: 관리자 비밀번호 해시 조회
    A->>A: BCrypt 검증 및 UUID 토큰 발급
    A-->>C: 토큰과 만료 시각
    C->>C: sessionStorage에 저장
    C->>A: Authorization Bearer 토큰으로 관리 요청
    A->>A: Interceptor에서 토큰과 만료 검증
    A-->>C: 처리 결과
```

- 비밀번호는 BCrypt 해시로 관리합니다.
- 관리자 토큰과 만료 시각은 서버 메모리에 저장하며, 로그아웃 시 토큰을 제거합니다. 서버 재시작 시 기존 토큰은 유효하지 않습니다.
- 프론트엔드는 브라우저 탭의 `sessionStorage`에 인증 정보를 보관하고, 만료 또는 401 응답 시 세션을 해제합니다.

### Data Architecture

공장·기업·지역·제품·카테고리를 분리하고, 공장과 제품의 다대다 관계를 연결 테이블로 관리합니다.

```mermaid
erDiagram
    company o|--o{ factory : owns
    region o|--o{ factory : locates
    factory ||--o{ factory_industry : has
    factory ||--o{ factory_product : produces
    product ||--o{ factory_product : links
    category o|--o{ product : classifies
```

| 테이블 | 역할 |
| --- | --- |
| `company` / `region` | 기업과 지역 기준 정보 |
| `factory` | 공장 기본 정보, 주소·좌표, 공공데이터 원본, 동기화·좌표 변환 상태 |
| `factory_industry` | 공장별 업종 코드 |
| `product` / `category` | 제품과 제품 분류 |
| `factory_product` | 공장과 생산 제품의 다대다 연결 |
| `admins` | 관리자 계정과 비밀번호 해시 |
| `data_imports` | 데이터 등록 결과와 처리 이력 |

사업자번호·공장관리번호와 제품명·카테고리 조합에 유일성 제약을 두고, 외래 키로 데이터 관계를 관리합니다.

### Build & Deployment

- 프론트엔드는 Vite로 빌드해 `frontend/dist`에 정적 파일을 생성합니다.
- 백엔드는 Gradle Wrapper로 Spring Boot 실행 JAR를 빌드합니다.
- 운영 환경에서는 프론트엔드 정적 파일을 제공하고 `/api` 경로를 Spring Boot로 전달하도록 웹 서버를 구성해야 합니다.
- DB 초기 스키마와 기존 DB 변경용 SQL 스크립트를 저장소에서 관리합니다.
- 현재 저장소에는 GitHub Actions 워크플로, Docker 구성, 운영 인프라 정의가 포함되어 있지 않습니다. 자동 배포 파이프라인은 이 문서의 구현 범위에 포함하지 않습니다.

## Tech Stack

버전은 저장소의 의존성 선언과 실행 문서를 기준으로 작성했습니다. `^` 표기는 패키지에 선언된 버전 범위입니다.

### Backend

| 기술 | 버전 | 사용 목적 |
| --- | --- | --- |
| Java | 17 | 백엔드 애플리케이션 실행 |
| Spring Boot | 3.5.7 | REST API 및 서버 구성 |
| Spring Web | Boot 의존성 관리 | HTTP 요청 처리와 외부 API 호출 |
| Spring JDBC | Boot 의존성 관리 | 명시적 SQL 기반 검색·CRUD·통계 조회 |
| Spring Validation | Boot 의존성 관리 | 요청 데이터 유효성 검증 |
| Spring Security Crypto | Boot 의존성 관리 | BCrypt 기반 관리자 비밀번호 해시·검증 |
| MySQL | 8 | 공장·제품·관리자·처리 이력 저장 |
| Gradle Wrapper | 8.14.3 | 의존성 관리, 테스트 및 실행 JAR 빌드 |

### Frontend

| 기술 | 버전 | 사용 목적 |
| --- | --- | --- |
| React / React DOM | ^19.2.8 | 컴포넌트 기반 SPA와 화면 상태 관리 |
| Vite | ^8.2.2 | 개발 서버, API 프록시 및 정적 파일 빌드 |
| JavaScript / CSS | - | 검색·상세·관리 화면과 대시보드 스타일 구현 |
| Fetch API | 브라우저 내장 | REST API 통신 |
| Kakao Maps JavaScript SDK | 외부 SDK | 지도 표시와 CustomOverlay 기반 공장 아이콘 |
| SVG / CSS | - | 업종별 아이콘 및 통계 시각화 |
| ESLint | ^10.9.0 | JavaScript·React 코드 정적 검사 |

### External APIs & Data

| 기술 | 사용 목적 |
| --- | --- |
| 공공데이터포털 공장등록정보 API | 산업단지별 공장 정보 수집 |
| Kakao Local REST API | 공장 주소의 좌표 변환 |
| CSV | 공장 정보 일괄 등록·갱신 |
| SQL 스키마·마이그레이션 스크립트 | 테이블 생성 및 기존 데이터 구조 변경 |

### Testing

| 도구 | 검증 대상 |
| --- | --- |
| Spring Boot Test | CSV 파서, 공공데이터 수집 서비스, 카카오 좌표 변환 클라이언트 |
| MySQL 통합 테스트 | 정규화된 데이터 구조와 DB 연동 동작 |
| Node.js 내장 테스트 러너 | 지도 클러스터링과 카테고리 아이콘 로직 |
| ESLint / Vite Build | 프론트엔드 정적 검사 및 빌드 |

## Project Structure

```text
FactoryPick/
├── frontend/
│   ├── src/
│   │   ├── components/       # 지도, 상세·통계 패널, 관리자 화면
│   │   ├── lib/              # API 통신, 지도 클러스터링, 카테고리 아이콘
│   │   └── App.jsx           # 화면 전환, 검색 조건, 인증 상태
│   └── vite.config.js        # 개발 서버 및 API 프록시
├── backend/
│   ├── src/main/java/com/factorypick/api/
│   │   ├── controller/       # REST API 엔드포인트
│   │   ├── service/          # 인증, 데이터 수집·가공, 좌표 변환
│   │   ├── repository/       # JDBC 기반 데이터 접근
│   │   ├── domain/           # 도메인 데이터 모델
│   │   ├── dto/              # 요청·응답 객체
│   │   ├── config/           # 인증 인터셉터, CORS, 비밀번호 설정
│   │   └── exception/        # 공통 오류 처리
│   ├── src/main/resources/   # 애플리케이션 설정 및 스키마
│   ├── src/test/             # 백엔드 단위·통합 테스트
│   └── migrations/           # 기존 DB 변경 SQL
└── README.md
```

## 구현 포인트

- **지도와 검색의 연동**: 같은 검색 조건을 공장 목록과 지도에 적용해 위치 탐색과 정보 조회를 연결합니다.
- **주소와 화면 거리를 고려한 클러스터링**: 같은 도로명·건물번호의 공장을 먼저 묶고, 화면에서 가까운 묶음들을 합칩니다. 같은 위치의 여러 공장은 선택 목록에서 개별 조회할 수 있습니다.
- **공장과 제품의 양방향 탐색**: 공장에서 생산 제품으로, 제품에서 생산 공장으로 이동할 수 있도록 데이터 관계와 화면을 구성했습니다.
- **수집 데이터의 관리**: 공공데이터 원본과 동기화 시각, 좌표 변환 상태를 보관하고 CSV 처리 결과를 기록합니다.

지도에는 좌표가 확인된 공장만 표시하며, 좌표가 없는 공장은 목록에서 조회할 수 있습니다. 통계는 현재 DB에 등록된 데이터를 기준으로 하며, 복수 카테고리에 속하는 공장은 분류별로 중복 집계될 수 있습니다.

## 실행 및 상세 문서

- [백엔드 실행·API·DB 설정](backend/README.md)
- [프론트엔드 실행·화면 구성](frontend/README.md)
- [카카오 지도 및 주소 좌표 변환 설정](backend/KAKAO.md)
- [DB 마이그레이션 안내](backend/migrations/README.md)
