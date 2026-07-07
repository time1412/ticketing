# 🎫 티켓팅 AI 보안관제(SOC) 실습 플랫폼

콘서트 티켓팅 웹 애플리케이션에서 발생하는 보안 이벤트를 **구조화 로그(JSON) → Splunk SIEM**으로 수집·분석하여, 매크로·크리덴셜 스터핑·비정상 행위 등을 탐지하는 **보안관제(SOC) 실습·교육용 플랫폼**입니다.

![Java](https://img.shields.io/badge/Java-1.8-007396?logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring%20MVC-4.0.4-6DB33F?logo=spring&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-3.2.6-BB2233)
![Oracle](https://img.shields.io/badge/Oracle-21c%20XE-F80000?logo=oracle&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-SIEM-000000?logo=splunk&logoColor=white)
![License](https://img.shields.io/badge/Use-Educational%20Only-important)

---

## ⚠️ 중요 안내 (반드시 읽어주세요)

> 이 프로젝트는 **보안 교육·탐지 실습을 목적**으로 만들어졌으며, 탐지 시나리오 학습을 위해 **의도적인 취약점**(예: 파일 다운로드/업로드 취약점, 인증·권한 처리 미흡 등)을 포함하고 있습니다.
>
> - ❌ **운영 환경(인터넷 노출)에 그대로 배포하지 마세요.**
> - ✅ 반드시 **격리된 로컬/폐쇄망 실습 환경**에서만 사용하세요.
> - 🔐 저장소의 DB 계정·비밀번호 등은 **로컬 실습용 예시값**입니다. 실제 사용 시 반드시 본인 값으로 교체하세요.

---

## 🏗️ 아키텍처 개요

```
 [사용자/공격 트래픽]
        │
        ▼
 ┌──────────────────────────┐        보안 이벤트를 JSON 로그로 기록
 │  Spring MVC 티켓팅 웹앱      │  ──────────────────────────────►  C:\logs\ticketing\security\*.json
 │  (인증·좌석·결제·게시판·관리자)  │                                        │  (1시간 단위 롤링)
 └──────────────────────────┘                                        ▼
        │  MyBatis                                          ┌──────────────────┐
        ▼                                                   │  Splunk Forwarder │
 ┌──────────────────┐   Splunk DB Connect (5분 배치)          └──────────────────┘
 │  Oracle 21c XE    │  ◄─────────────────────────────────────────────│
 │  log_* 파티션 테이블 │                                                 ▼
 └──────────────────┘                                        ┌──────────────────┐
                                                             │   Splunk SIEM     │
                                                             │  탐지 룰 · 대시보드  │
                                                             └──────────────────┘
```

- 웹앱은 주요 보안 이벤트를 **SLF4J + Logback + logstash-encoder**로 **JSON 라인 로그**로 남깁니다.
- 로그는 **Splunk Forwarder**가 수집하고, DB의 `log_*` 테이블은 **Splunk DB Connect**가 배치로 인덱싱합니다.
- Splunk에서 **탐지 룰·대시보드**로 이상행위(매크로 좌석 휩쓸기, 로그인 실패 폭주 등)를 분석합니다.

---

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
|------|-----------|
| Language | Java 1.8 |
| Framework | Spring MVC 4.0.4, MyBatis 3.2.6, Apache Tiles 3.0.8 |
| View | JSP / JSTL, CKEditor |
| Database | Oracle 21c XE (`ojdbc8`), Commons DBCP |
| Packaging / WAS | Maven `war` → Apache Tomcat |
| Logging | SLF4J 1.7 + Logback 1.2 + logstash-logback-encoder (JSON) |
| Auth | 이메일 인증(javax.mail), Naver OAuth(scribejava), BCrypt(spring-security-crypto) |
| SIEM | Splunk (Forwarder / DB Connect) |

---

## ✨ 주요 기능

- **회원**: 회원가입, 이메일 인증, 로그인, Naver 소셜 로그인, 마이페이지
- **콘서트/예매**: 콘서트 목록, 좌석 선택(구역 A~E), 예매, 예매 취소
- **결제**: 결제 처리 및 결제 로그 기록
- **게시판**: 공지사항, FAQ, Q&A (CKEditor 첨부)
- **관리자**: 관리자 메인, 접근 제어
- **보안 로깅**: 인증·좌석·결제·관리자 접근·게시판·행위 이벤트를 각각 JSON 로그로 기록

---

## 🔎 보안 탐지 시나리오 (SOC)

DB의 `log_*` 테이블은 Splunk 인덱싱을 전제로 설계되었습니다. (일자 단위 RANGE 파티셔닝 + 인덱스)

| 로그 테이블 | 수집 이벤트 | 대표 탐지 대상 |
|-------------|-------------|----------------|
| `log_auth` | 로그인 성공/실패, `src_ip` | 크리덴셜 스터핑, 로그인 실패 폭주(브루트포스) |
| `log_seat` | 좌석 선택 요청, 처리시간 | 매크로 좌석 휩쓸기, burst 요청 |
| `log_payment` | 결제 이벤트 | 비정상 결제 패턴 |
| `log_admin_access` | 관리자 접근 | 권한 오남용·비인가 접근 |
| `log_board` | 게시판 활동 | XSS/스팸/파일 취약점 악용 |
| `log_behavior_feature` | 행위 피처(클릭 간격 등) | 봇/자동화 행위 |

---

## 📂 프로젝트 구조

```
ticketing/
├── db/
│   └── init/                      # Oracle 계정·보안로그 테이블 DDL
├── splunk/
│   └── forwarder/                 # Splunk inputs/outputs/props.conf
├── src/main/
│   ├── java/stu/
│   │   ├── member/ concert/ seat/ booking/ payment/
│   │   ├── board/  admin/   common/
│   ├── resources/
│   │   ├── config/                # Spring / MyBatis 설정 (jdbc.properties는 제외)
│   │   ├── db/                     # 계정 생성 · DDL 스크립트
│   │   └── logback.xml             # 보안 로그(JSON) 설정
│   └── webapp/                     # JSP, 정적 리소스, CKEditor
├── run.bat                        # 보안 로그 폴더 초기화 스크립트 (Windows)
└── pom.xml
```

---

## 🚀 실행 방법 (로컬 실습)

> 사전 요구: **JDK 8**, **Maven**, **Apache Tomcat**, **Oracle 21c XE**, (선택) **Splunk**

### 1) 데이터베이스 준비
```sql
-- SYSTEM 계정(XEPDB1)으로 접속 후 실행
@src/main/resources/db/01_create_user.sql   -- ticket_dev 계정 생성 (비번은 반드시 교체)
-- ticket_dev 접속 후
@db/init/02_security_log_tables.sql          -- log_* 보안 로그 테이블 생성
-- 이후 애플리케이션 테이블 DDL 실행
```

### 2) DB 접속 정보 설정 (필수 · git 제외 대상)
`src/main/resources/config/jdbc.properties` 파일을 직접 생성합니다. (보안상 저장소에 포함되지 않습니다.)
```properties
db.driver=oracle.jdbc.OracleDriver
db.url=jdbc:oracle:thin:@localhost:1521/XEPDB1
db.username=ticket_dev
db.password=여기에_본인_비밀번호
```

### 3) 보안 로그 폴더 초기화 (Windows)
```bat
run.bat        REM  C:\logs\ticketing\security\ 하위 폴더 생성
```

### 4) 빌드 & 배포
```bash
mvn clean package -DskipTests
#  target/stu.war  →  Tomcat 에 배포 후 기동
```

### 5) (선택) Splunk 연동
- `splunk/forwarder/` 의 `inputs.conf` / `outputs.conf` / `props.conf` 를 Universal Forwarder에 적용
- JSON 로그 경로(`C:\logs\ticketing\security\...`)를 모니터링 대상으로 등록
- DB `log_*` 테이블은 Splunk DB Connect로 인덱싱

---

## 🔒 저장소에서 제외되는 항목

`.gitignore`로 다음과 같은 민감·산출물 파일을 제외합니다.

- DB 접속 정보 (`**/jdbc.properties`), 인증서·키(`*.key`, `*.pem`, `*.jks` …)
- 실제 보안 로그 데이터 (`log_*.json`, `*.log`)
- 빌드 산출물(`target/`), IDE 설정(`.classpath`, `.project`, `.settings/` …)
- 업로드 파일, Splunk 시크릿(`splunk.secret`, `passwd`) 등

---

## 📜 라이선스 / 사용 범위

교육·학습 목적의 개인/팀 실습 산출물입니다. 의도적 취약점을 포함하므로 **실제 서비스 용도로 사용하지 마세요.**
