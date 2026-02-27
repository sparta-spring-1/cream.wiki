# 프로젝트 소개
[프로젝트 설명]
본 프로젝트는 한정판 거래 플랫폼 KREAM을 바탕으로 C2C 온라인 거래 중개 플랫폼의 백엔드 시스템을 구현하는 Cream 프로젝트입니다. 
대용량 트래픽 처리와 동시 요청에 따른 데이터 정합성을 보장하는 방식을 학습하고 실제 배포·운영 레벨의 구축을 경험하는 것을 목표로
약 6주간(26. 01. 15. ~ 02. 27.) 진행되었습니다. 

---

# 기술 스택
## Backend
- Java 17(with Gradle)
- Spring Boot 3.5.10
- MySQL 8.0(JPA, Hibernate)
- Redis

안정적인 시스템, DB 구성과 인메모리 방식의 캐싱 지원으로 빠른 데이터 처리를 실현하고자 했습니다. 

## Frontend
- Stitch(UI Design)
- Antigravity(React, Vite, TypeScript, TilewindCSS)

백엔드 시스템 구현에 집중하고자 프론트엔드 페이지 디자인 및 연동은 AI 도구를 적극 활용하였습니다. 

## 인프라
- AWS(EC2, S3)
- Docker, Docker Compose
- Github Actions

---

# 주요 달성 목표
## 목표 영역 : 기본 CRUD 구현 및 성능 개선
- 상품 조회 시 동적 조건에 따른 데이터 조회 및 성능 개선
- 실시간 자동 체결 시스템 구현
- 외부 SDK 연동

## 목표 영역 : 테스트코드
- JUnit5 + Mockito기반 테스트코드 작성하기
- 다양한 부하 테스트 시나리오 작성

## 목표 영역 : 배포, CI/CD
- AWS EC2기반 무중단 배포 환경 구축
- 최초 환경 수동 구축 후 CI/CD 파이프라인 설계
- 지속적인 인프라 관리를 위한 모니터링 시스템 도입

---
# 빠른 링크
- BaseURL : [[text](https://teamcream.shop)](https://teamcream.shop)
- [API 명세서](https://api.teamcream.shop/swagger-ui/index.html)
- [Repository](https://github.com/sparta-spring-1/cream)