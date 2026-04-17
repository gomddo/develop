---
name: Covision 프로젝트 작업 이력
description: Covision 검색관리시스템 전체 작업 이력 (Oracle→MS-SQL 마이그레이션, 기능 추가)
type: project
---

# Covision 검색관리시스템 작업 이력

## 환경 정보
- WAS: Apache Tomcat 9.0.116
- DB: MS-SQL Server (localhost:1433, DB명: COVI_SMART)
- Java: C:\covision\java\bin\javac.exe
- 관리자앱 경로: apache-tomcat-9.0.116/webapps/Covision_admin
- 사용자앱 경로: apache-tomcat-9.0.116/webapps/covision
- Solr 경로: C:/covision/TESS-4.7.2_CP (포트: 9988)

---

## 2026-04-03 작업 내용

### 1. DB 테이블 생성 스크립트 (`c:\covision\create_tables.sql`)
- `Covision 검색어 관리 테이블_v2.0_MSSQL.docx` 기반으로 작성
- 대상 DB: COVI_SMART (초기엔 COVISION으로 작성 후 수정)
- 생성 테이블 4개:
  - `COUNT_KEYWORD` — 인기검색어 통계 (샘플 5건)
  - `USER_KEYWORD` — 내가찾은검색어 (샘플 5건)
  - `COVISION_USER` — 사용자/관리자 정보 (샘플 5건)
  - `BANWORD` — 금칙어 관리 (샘플 3건, 금일 추가)

### 2. 통합검색 DDL 변환 (`c:\covision\통합검색_테이블_DDL_마사회_MSSQL.sql`)
- Oracle DDL → MS-SQL 변환 (9개 테이블)
- 주요 변환: VARCHAR2→NVARCHAR, NUMBER→BIGINT, DATE→DATETIME, NCLOB→NVARCHAR(MAX)
- USE COVISION → USE COVI_SMART 로 수정
- 각 테이블 샘플 10건 INSERT 추가
- 대상 테이블: TOTAL_SEARCH_USERINFO, TOTAL_SEARCH_BOARD_MESSAGE 등 9개

### 3. Oracle→MS-SQL 함수 변환 (`TESS-4.7.2_CP/pluslibS/covision_BOARD.ini`)
- `NVL2(FILEINFO,...)` → `IIF(FILEINFO IS NOT NULL,...)`
- `to_char(date,'yyyymmdd')` → `CONVERT(VARCHAR(8),date,112)`

### 4. 인기검색어 노출 문제 수정
- `covision/index.jsp`: `setPopulaKeyword()`, `updateMyKeywords()` 호출 주석 해제
- `covision/CONDB/setPopulaKeyword.jsp`: ISVISIBLE='N' → 'Y'
- `covision/CONDB/util.jsp`: 날짜 포맷 `YYYY/MM/DD` → `YYYY-MM-DD` (MS-SQL 호환)

### 5. Admin DB 연결 Oracle→MS-SQL 변환 (`Covision_admin/WEB-INF/classes/admin.properties`)
- Driver: `com.microsoft.sqlserver.jdbc.SQLServerDriver`
- URL: `jdbc:sqlserver://localhost:1433;databaseName=COVI_SMART;encrypt=false;trustServerCertificate=true;`
- 모든 SQL 쿼리 MS-SQL 문법으로 변환
- 커서 호환 문제 해결: 재귀 CTE + OPTION(MAXRECURSION) → `master.dbo.spt_values` CROSS JOIN 방식으로 교체

### 6. TCP/IP 연결 문제 해결
- SQL Server 인스턴스: MSSQLSERVER (default, not SQLEXPRESS)
- TCP/IP 활성화 PowerShell 스크립트 작성: `c:\covision\enable_mssql_tcp.ps1`
- 최종 URL: `localhost:1433` (named instance 아님)

### 7. home.jsp / status.jsp NPE 수정
- `Covision_admin/result/home.jsp`: hsVo, total, watch_log 등 null 가드 추가
- `Covision_admin/result/status.jsp`: sVo null 가드, threeMonth/sixMonth 리스트 null 가드

### 8. 금칙어(BANWORD) 관리 기능 추가 (금일 신규)
**Java 파일 (컴파일 완료)**
- `WEB-INF/classes/admin/vo/BanwordVo.java` — VO 클래스
- `WEB-INF/classes/admin/model/BanwordManager.java` — JDBC CRUD (PAGE_SIZE=20)
- `WEB-INF/classes/admin/controller/BanwordController.java` — MVC 컨트롤러

**설정 변경**
- `WEB-INF/action-mappong.properties`: `/Covision_admin/banword.do`, `/banword/view` 매핑 추가
- `WEB-INF/classes/admin.properties`: 5개 SQL 쿼리 추가 (banwordList, checkBanword, insertBanword, updateBanword, deleteBanword)

**화면/JS**
- `admin/leftMenu.jsp`: 인기검색어 위에 금칙어 메뉴 추가
- `js/admin.js`:
  - checkLoginAction: `banword`, `banwordinsert` 케이스 추가
  - checkLoginOption: `banword`, `banwordupdate`, `banworddelete` 케이스 추가
  - nth-child 위치 조정: 인기검색어 3→4, 내가찾은검색어 4→5, 검색테스트 5→6, 금칙어=3
  - `banword()`, `banwordOne()`, `page_banword()` 함수 추가
- `result/banword.jsp`: 금칙어 CRUD 페이지 신규 생성

**DB**
- `create_tables.sql`: BANWORD 테이블 + 샘플 3건 추가

---

## 주요 트러블슈팅 노트

| 증상 | 원인 | 해결 |
|------|------|------|
| 커서 형식/동시성 오류 | CTE + OPTION(MAXRECURSION)이 JDBC 스크롤 커서와 비호환 | master.dbo.spt_values 사용 |
| localhost:1433 연결 실패 | TCP/IP 비활성화 상태 | PowerShell로 레지스트리 수정 + 서비스 재시작 |
| 인기검색어 미표시 | DB명 불일치 (COVISION vs COVI_SMART) | 모든 파일 COVI_SMART로 통일 |
| status.jsp NPE | Solr 연결 실패시 StatusManager가 null 반환 | null 가드 추가 |
| home.jsp Object Error | hsVo null (Solr 미연결) | null 가드 + 안전한 getter 접근 |
| 금칙어 클릭 시 화면 미표시 | 브라우저 캐시 — Tomcat 재시작 후에도 구버전 admin.js 사용, banword case 누락 | admin_mian.jsp의 admin.js 로드에 `?v=20260403` 캐시버스팅 파라미터 추가 |

### 9. 브라우저 캐시 문제 해결 (금일 추가)
- **증상**: 금칙어 메뉴 클릭 시 checklogin.do는 200 응답, banword.do 요청 자체가 발생하지 않음
- **진단**: 액세스 로그에서 Tomcat 재시작(16:06) 이후 admin.js 재요청 없음 확인
- **원인**: 브라우저가 구버전 admin.js 캐시 사용 → `type=="banword"` 분기가 없어 banword.do AJAX 미실행
- **해결**: `admin/admin_mian.jsp` 29번 줄 변경
  - 변경 전: `src="../js/admin.js"`
  - 변경 후: `src="../js/admin.js?v=20260403"`
- **교훈**: JS 파일 수정 후에는 admin_mian.jsp의 버전 파라미터를 함께 갱신할 것
