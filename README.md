PetPlace

Android app that helps pet owners find pet-friendly restaurants in Siheung city.

Background

Since March 2026, Korean food sanitation law was revised to legalize pets in restaurants with specific facilities. However, existing services like Naver Map and Kakao Map lack pet-friendly filters and Siheung-specific data. PetPlace was built to fill that gap.

Tech Stack


Backend: Java, Spring Boot (RESTful API)
Frontend: Android Studio (Native Android)
Database: MySQL
Infra: AWS EC2
Storage: AWS S3
Collaboration: Figma, GitHub, Swagger


Team

NameRoleLee ChangminDatabase development, Server developmentJin JuwonProject planning, Frontend support, API integration, PresentationMok JunghyunFrontend development, API integration, QA, Server developmentYoon HyerinFrontend development, API integration, Server development, DesignShim DaumAPI development, Deployment

Features


Location search with filters (region, facilities, pet size)
Map view using Naver Maps showing nearby pet-friendly restaurants
Restaurant detail page with address, hours, pet policy, and facility info
Review system with star rating, text, and up to 5 photos
Community board for pet owners to share information
Owner account: manage store info, menus, notices, and reviews
Admin account: approve business accounts, handle reports and inquiries
My page: saved stores, recently viewed, my reviews, 1:1 inquiry


Demo


Presentation: https://youtu.be/XWjNw_HPX-0
Demo video: https://youtu.be/NyI1UGvLbck


How to Run

bashgit clone https://github.com/changmin1ee/petplace.git
# Set up DB and AWS credentials in application.properties
./gradlew bootRun


펫플레이스

반려동물 동반 가능 음식점 정보를 제공하는 시흥시 특화 안드로이드 앱

기획 배경

2026년 3월부터 식품위생법 시행규칙 개정으로 특정 시설을 갖춘 음식점에 반려동물 동반 입장이 합법화되었습니다. 그러나 네이버지도, 카카오맵 등 기존 서비스는 반려동물 동반 여부 필터 및 전용 탐색 기능이 없고 시흥시 특화 데이터가 부족합니다. 펫플레이스는 이 문제를 해결하기 위해 개발되었습니다.

기술 스택


백엔드: Java, Spring Boot (RESTful API)
프론트엔드: Android Studio (안드로이드 네이티브)
데이터베이스: MySQL
인프라: AWS EC2
스토리지: AWS S3
협업 도구: Figma, GitHub, Swagger


팀 구성

이름역할이창민데이터베이스 개발, 서버 개발진주원프로젝트 기획, 프론트엔드 구현 보조, API 연동, 발표목정현프론트엔드 구현, API 연동, QA, 서버 개발윤혜린프론트엔드 구현, API 연동, 서버 개발, 디자인심다움API 개발, 배포

주요 기능


장소 검색: 가게명, 지역, 편의시설, 반려동물 크기 기준 필터 검색
지도 탐색: 네이버 지도 기반 현재 위치 중심 동반 가능 가게 확인
가게 상세: 주소, 전화번호, 영업시간, 반려동물 동반 기준, 편의시설 정보 제공
리뷰: 별점, 텍스트, 사진(최대 5장) 등록 및 삭제
커뮤니티: 반려인 간 정보 공유 게시판, 댓글, 신고 기능
사장님 기능: 업장 등록 및 수정, 메뉴 관리, 공지 관리, 리뷰 관리, 1:1 문의 답변
관리자 기능: 사업자 승인 및 거절, 신고 접수 관리, 1:1 문의 관리
마이페이지: 관심 목록, 최근 본 가게, 내 리뷰, 1:1 문의


시연 영상


발표 영상: https://youtu.be/XWjNw_HPX-0
시연 영상: https://youtu.be/NyI1UGvLbck


실행 방법

bashgit clone https://github.com/changmin1ee/petplace.git
# application.properties에 DB 및 AWS 설정 입력
./gradlew bootRun
