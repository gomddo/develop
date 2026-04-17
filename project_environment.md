---
name: Covision 프로젝트 환경 정보
description: Covision 검색관리시스템 서버 환경, 경로, DB 접속 정보
type: project
---

# Covision 시스템 환경 정보

## 서버 구성
- **WAS**: Apache Tomcat 8.0.5
- **DB**: MS-SQL Server (default instance MSSQLSERVER, localhost:1433)
- **DB명**: COVI_SMART
- **DB 계정**: sa / test
- **Java**: C:\covision\java\bin\javac.exe
- **Solr**: localhost:9988 (TESS-4.7.2_CP)

## 주요 경로
| 항목 | 경로 |
|------|------|
| 프로젝트 루트 | c:\covision |
| 관리자 앱 | apache-tomcat-9.0.116/webapps/Covision_admin |
| 사용자 앱 | apache-tomcat-9.0.116/webapps/covision |
| Admin WEB-INF | Covision_admin/WEB-INF |
| Admin 설정파일 | Covision_admin/WEB-INF/classes/admin.properties |
| 라우팅 설정 | Covision_admin/WEB-INF/action-mappong.properties |
| Solr 설정 | TESS-4.7.2_CP/pluslibS/covision_BOARD.ini |
| DB 스크립트 | c:\covision\create_tables.sql |
| 통합검색 DDL | c:\covision\통합검색_테이블_DDL_마사회_MSSQL.sql |

## MVC 패턴
- ActionServlet이 `action-mappong.properties`를 읽어 `*.do` → Controller 클래스로 라우팅
- Controller는 `admin.properties`에서 SQL 읽어 JDBC 실행
- View: `/result/*.jsp` 로 forward

## DB 테이블 (COVI_SMART)
- COUNT_KEYWORD — 인기검색어 통계
- USER_KEYWORD — 내가찾은검색어
- COVISION_USER — 사용자/관리자
- BANWORD — 금칙어 (2026-04-03 추가)
- TOTAL_SEARCH_* — 통합검색 관련 9개 테이블

## JDBC 연결 (admin.properties)
```
admin.db.Url=jdbc:sqlserver://localhost:1433;databaseName=COVI_SMART;encrypt=false;trustServerCertificate=true;
admin.db.Driver=com.microsoft.sqlserver.jdbc.SQLServerDriver
admin.db.UserName=sa
admin.db.Password=test
```

**Why:** TCP/IP는 PowerShell 스크립트로 활성화함 (기본 비활성화 상태였음). named instance(SQLEXPRESS)가 아닌 default instance(MSSQLSERVER) 사용.
