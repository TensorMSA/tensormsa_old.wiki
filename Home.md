
1. 테스트계 & 개발 환경 
 - (1안) : 개인 Linux PC 구매 
 - (2안) : AWS Spot instance + Hadoop, DB 서버 ICT
 - (3안) : POSPIA VDI - Window10 Docker 설치 사용  

2. 가동계 구성 
 - 포스코 서버 3대 사용 
   . Hadoop Name Node : 1대, Hadoop Slave & DB : 1대, WAS : 1대
 - GPU 서버 
   . 포스코망에만 1대 구성 
 - 솔루션 구성 
    . CDH + HOYA 

3. 환경구성 
 - Posgresql 서버 분리 
 - Nginx 서버 적용
 - CI 환경 구성 
 - GPU 서버 환경 구성 

4. 복수 개발자 Agile 동시 개발 환경 
 - 개인 개발 환경 Docker 
 - TDD, Jenkins CI 환경 구성
 - 개발 설명회 자료 작성 
 - 개발자 가이드 작성 

4. DB 구조 변경 관련  
 - ORM 향 정리 개발 
 - JSON Field 정리 개발 
 - Train 이력 데이터 관리
 - WorkFlow 데이터 관리
 - Spark Batch Job 데이터 관리
 - Cluster 서버 정보 및 상태 관리 
 - 사용자/접속서버 권한 정보 
 - 메뉴 권한 데이터 관리 (Depth 변경) 
 - Plugin 정보 관리 
 - Odit 항목 관리 
 - 전용 신경망 설계 데이터 관리
 - 기존 File 관리 데이터 Postgres 관리 

5. REST 관련 
 - 모바일 APP Concept 설계/개발 
 - 모바일 연동 API 설계/개발 
 - Auduino 연동 설계/개발
 - Cluster 서버연동 API 
 - 추가 화면 기능 관련 API 등 

7. CORE 관련  
 - Work Flow 실행 기능 
 - 

8. 공통기능 관점 
 - 환경 설정 (hadoop IP등) UI 에서 가능 하도록 

9. 화면 관점 
 - 메뉴 구성 변경 : 최상단 메뉴 (서버 관리, 권한관리, 플러그인 관리, 배치 관리, workflow 관리, 네트워크 관리 등) 
   ※ 현메뉴->네트워크 관리 선택시 출력 메뉴 
 - 종합 모니터링 화면 : 이력 관리 기능 추가, 권한 적용, 요약 그래프 