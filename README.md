# 愛知祭 · 아이치 마츠리 가이드

일본 아이치현의 마츠리(축제) 정보를 한국어로 제공하는 웹사이트입니다.  
아이치현 공식 관광 사이트 [AichiNow](https://aichinow.pref.aichi.jp)의 이벤트 데이터를 자동으로 수집·번역하여 제공합니다.

🌐 **[사이트 바로가기](https://matsuri-project.vercel.app)**

# 서버 종료하였습니다.

---

## 주요 기능

- 현재 진행 중인 마츠리 및 곧 열릴 마츠리 목록
- 지역별 마츠리 검색
- 날짜별 마츠리 검색
- 키워드 검색
- 마츠리 상세 정보 모달 (Google Maps 지도 포함)
- 매주 월요일 자동 크롤링으로 최신 데이터 유지

---

## 기술 스택

### 프론트엔드
| 기술 | 설명 |
|------|------|
| Next.js 16 (App Router) | React 기반 프레임워크 |
| TypeScript | 타입 안전성 |
| Google Maps Embed API | 마츠리 장소 지도 표시 |
| Vercel | 배포 |

### 백엔드
| 기술 | 설명 |
|------|------|
| Java 21 | 언어 |
| Spring Boot | REST API 서버 |
| Spring Data JPA | ORM |
| PostgreSQL Driver | DB 연결 |
| Railway | 배포 |

### 데이터베이스
| 기술 | 설명 |
|------|------|
| PostgreSQL | 관계형 DB |
| Supabase | 클라우드 PostgreSQL 호스팅 |

### 크롤러
| 기술 | 설명 |
|------|------|
| Python 3.13 | 언어 |
| BeautifulSoup4 | HTML 파싱 |
| requests | HTTP 요청 |
| psycopg2 | PostgreSQL 연결 |
| Google Cloud Translation API | 일본어→한국어 번역 |
| python-dotenv | 환경변수 관리 |
| GitHub Actions | 매주 월요일 자동 실행 |

---

## 📁 프로젝트 구조

```text
matsuri-project/
├── .github/
│   └── workflows/
│       └── crawler.yml                  # GitHub Actions 크롤러 자동화
├── .gitignore                           # Git 추적 제외 설정
├── README.md                            # 프로젝트 설명 문서
│
├── frontend/                            # Next.js 프론트엔드
│   ├── app/
│   │   ├── components/                  # 공통 UI 컴포넌트
│   │   │   ├── Footer.tsx               # 하단 푸터
│   │   │   ├── Header.tsx               # 상단 헤더 및 내비게이션
│   │   │   ├── MatsuriCard.tsx          # 축제 정보 카드
│   │   │   ├── MatsuriDecor.tsx         # 축제 테마 장식 컴포넌트
│   │   │   ├── MatsuriModal.tsx         # 축제 상세 정보 모달
│   │   │   └── MatsuriSlider.tsx        # 축제 정보 슬라이더
│   │   ├── date/                        # 날짜별 검색
│   │   │   ├── DateClient.tsx           # 날짜별 검색 Client Component
│   │   │   └── page.tsx                 # 날짜별 검색 페이지
│   │   ├── lib/
│   │   │   └── api.ts                   # 백엔드 API 연동
│   │   ├── region/                      # 지역별 검색
│   │   │   ├── RegionClient.tsx         # 지역별 검색 Client Component
│   │   │   └── page.tsx                 # 지역별 검색 페이지
│   │   ├── search/                      # 키워드 검색
│   │   │   ├── SearchClient.tsx         # 키워드 검색 Client Component
│   │   │   └── page.tsx                 # 키워드 검색 페이지
│   │   ├── HomeClient.tsx               # 메인 홈 Client Component
│   │   ├── favicon.ico                  # 웹사이트 파비콘
│   │   ├── globals.css                  # 전역 스타일
│   │   ├── layout.tsx                   # 공통 루트 레이아웃
│   │   └── page.tsx                     # 메인 홈 페이지
│   ├── public/                          # 정적 리소스
│   │   ├── file.svg
│   │   ├── globe.svg
│   │   ├── next.svg
│   │   ├── vercel.svg
│   │   └── window.svg
│   ├── .gitignore                       # 프론트엔드 Git 추적 제외 설정
│   ├── README.md                        # 프론트엔드 설명 문서
│   ├── eslint.config.mjs                # ESLint 설정
│   ├── next.config.ts                   # Next.js 설정
│   ├── package-lock.json                # 의존성 버전 잠금 파일
│   ├── package.json                     # 프로젝트 의존성 및 실행 스크립트
│   ├── postcss.config.mjs               # PostCSS 설정
│   └── tsconfig.json                    # TypeScript 설정
│
├── backend/                             # Spring Boot 백엔드
│   ├── gradle/
│   │   └── wrapper/
│   │       ├── gradle-wrapper.jar        # Gradle Wrapper 실행 파일
│   │       └── gradle-wrapper.properties # Gradle Wrapper 설정
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/matsuri/backend/
│   │   │   │   ├── controller/
│   │   │   │   │   └── MatsuriController.java  # 축제 REST API 컨트롤러
│   │   │   │   ├── entity/
│   │   │   │   │   └── Matsuri.java            # 축제 데이터 엔티티
│   │   │   │   ├── repository/
│   │   │   │   │   └── MatsuriRepository.java  # 데이터베이스 접근
│   │   │   │   └── BackendApplication.java    # Spring Boot 실행 진입점
│   │   │   └── resources/
│   │   │       └── application.yaml      # Spring Boot 애플리케이션 설정
│   │   └── test/
│   │       └── java/com/matsuri/backend/
│   │           └── BackendApplicationTests.java # 애플리케이션 테스트
│   ├── HELP.md                           # Spring Boot 참고 문서
│   ├── Procfile                          # 배포 프로세스 실행 설정
│   ├── build.gradle                      # Gradle 빌드 및 의존성 설정
│   ├── gradlew                           # Gradle 실행 스크립트 (Linux/macOS)
│   ├── gradlew.bat                       # Gradle 실행 스크립트 (Windows)
│   └── settings.gradle                   # Gradle 프로젝트 설정
│
└── crawler/                              # Python 크롤러
    ├── crawler.py                        # 축제 정보 수집 스크립트
    └── requirements.txt                  # Python 패키지 의존성 목록
```

> Gradle 캐시, 빌드 결과물, 실행 로그 및 로컬 환경변수 파일은 프로젝트 구조에서 생략하였습니다.

---

## API 엔드포인트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/api/matsuris` | 전체 마츠리 목록 |
| GET | `/api/matsuris/ongoing` | 현재 진행 중인 마츠리 |
| GET | `/api/matsuris/upcoming` | 곧 열릴 마츠리 |
| GET | `/api/matsuris/cities` | 도시 목록 |
| GET | `/api/matsuris/city/{city}` | 도시별 마츠리 |
| GET | `/api/matsuris/date/{date}` | 날짜별 마츠리 |
| GET | `/api/matsuris/search?keyword=` | 키워드 검색 |
| GET | `/api/matsuris/{id}` | 마츠리 상세 |

---

## 환경변수 설정

### frontend/.env.local
```
NEXT_PUBLIC_API_URL=https://your-railway-url
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

### backend/application.yml
```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
```

### crawler/.env
```
DB_HOST=your-supabase-host
DB_PORT=5432
DB_NAME=postgres
DB_USER=your-db-user
DB_PASSWORD=your-db-password
GOOGLE_TRANSLATE_API_KEY=your-google-translate-api-key
```

---

## 자동 크롤링

GitHub Actions를 통해 **매주 월요일 오전 3시 (KST)** 에 자동으로 크롤링이 실행됩니다.  
앞으로 3개월치의 마츠리 데이터를 수집·번역하여 Supabase DB에 저장합니다.

수동 실행은 GitHub 저장소 → Actions → Weekly Crawler → Run workflow로 가능합니다.

---

## 데이터 출처

- **AichiNow** (愛知県観光コンベンション局): https://aichinow.pref.aichi.jp
- 번역: Google Cloud Translation API

---

## 브랜치 전략

```
main   → 배포 브랜치 (Railway, Vercel 자동 배포)
dev    → 개발 브랜치
feature/xxx → 기능 개발 브랜치
```
