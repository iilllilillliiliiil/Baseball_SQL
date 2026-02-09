# 데이터베이스 개요
* 사용 DBMS : Oracle Database, H2
* 주요 객체 : Tables, Sequences, Constraints (PK, FK, Unique, Check)
* 설계 특징
    * 회원 권한별(USER/ADMIN) 구분 및 접근 제어 설계
    * 좌석 등급 및 구역별 가격 차등 정책 반영
    * 예매 기록 및 결제 상태의 무결성을 위한 관계 설정

# 테이블 설계 (ERD 구성 요소)
1. 사용자 및 권한 관리
   * MEMBERS : 회원 정보 및 관리자 여부(ADMIN_YN) 관리
   * MEMBER_LOG : 로그인 이력 기록

2. 구장 및 좌석 정보 (Seats)
    * SEAT_LIST : 구장 내 모든 좌석의 위치 및 상태 관리
    * TICKET_PRICE : 좌석 등급(VIP, 내야, 외야) 및 요일별 가격 정책 저장
    * STADIUM_INFO : 구장 기본 정보 및 구역 데이터

3. 예매 및 결제 프로세스
    * RESERVATION : 사용자의 티켓 예매 정보 및 상태(예약중, 완료, 취소)
    * PAYMENT : 결제 수단 및 금액, 결제 일시 기록

4. 부대 서비스 (Food & Goods)
    * FOODS : 야구장 내 식음료 메뉴 및 재고 관리
    * PRODUCTS : 유니폼, 모자 등 구단 굿즈 데이터
    * ORDERS : 음식 및 상품 주문 통합 관리

# 주요 SQL 기능 및 특징
* 무결성 제약 조건 (Integrity)
    * Primary Key / Foreign Key : 테이블 간의 참조 무결성을 엄격히 제한하여 데이터 중복 및 누락 방지
    * Check Constraints : 티켓 가격이 0원 이하가 되거나, 좌석 번호가 범위를 벗어나는 것을 방지하는 로직 포함

* 자동화 (Automation)
    * Sequences : RESERV_SEQ, FOOD_SEQ 등을 사용하여 기본키(PK) 값을 자동 생성, 동시성 문제 해결

* 데이터 초기화 (DML)
    * 프로젝트 구동 즉시 테스트가 가능하도록 표준 구장 데이터 및 샘플 메뉴 데이터 포함
