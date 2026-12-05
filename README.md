# Deep Dive 로컬 MVP
index.html을 브라우저로 열면 규칙 기반 추천, 보고서 작성, 로컬 저장, 붙여넣기 표시, 활성 시간 추정, 제출, 교사 열람 및 재생, HTML ZIP/CSV 내보내기를 시험할 수 있습니다. PDF는 브라우저 인쇄에서 PDF 저장을 선택합니다. 실제 개인정보를 입력하지 마세요. 교사 화면은 인증되지 않은 데모입니다.

AI 및 학술 검색 시험: Node.js 22에서 `OPENAI_API_KEY=... node server.mjs` 실행 후 http://localhost:3000 접속. Windows PowerShell: `$env:OPENAI_API_KEY='...'` 후 `node server.mjs`. API 비용 발생 가능. 키는 서버에만 설정. Crossref/Open Library 검색은 관련성을 보장하지 않으며 검색 결과가 부족할 수 있습니다. 외부 API는 실제 키로 테스트하지 않았습니다.

활성 시간은 마지막 편집 후 30초 이내의 포커스 상태를 합산한 추정치입니다. 붙여넣기 표시와 기록은 브라우저 편집 동작에 따라 손실될 수 있으며 조작 방지 기능이 없습니다. AI 사용 여부는 판정하지 않습니다.

## 운영판 설계 (미구현)
Next.js/Tiptap + Supabase Auth/PostgreSQL: courses, memberships, reports, report_events, feedback 테이블을 구성하고 모든 조회에 담당 교사/본인 RLS 적용. 교사 역할은 학교 관리자만 부여. 보고서 변경 이벤트는 서버에서 순서 및 권한 검증. 학생 안내, 보관 기간 및 삭제 절차 필요. Google Cloud 프로젝트에서 Classroom/Drive API 활성화, OAuth 동의 화면 및 학교 관리자 승인, 서버 측 토큰 저장 후 courses.list, courses.students.list, coursework 및 studentSubmissions API 권한별 연결. 과제 첨부/제출은 API 권한과 과제 생성 프로젝트 제약 확인. 현재 Google 연동, OAuth, 다중 사용자 DB, DOCX, 표/이미지 삽입, 실제 배포, 정식 보안 검증은 구현되지 않았습니다. 서버는 로컬 테스트 전용입니다.
