# sns

## 📌 개요

Instagram과 유사한 간단한 SNS 서비스 백엔드 구현<br>
~~도메인 주소: https://wlsh-sns.duckdns.org/ <br>~~

<ul>
  <li><a href="https://github.com/wlsh44/sns/wiki">Home</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D">기술 스택</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/API">API</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EB%B0%8F-CI-CD">아키텍쳐 및 CI/CD</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/DB-Schema">DB Schema</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/%EB%B8%8C%EB%9E%9C%EC%B9%98-%EB%B0%8F-%EC%BB%A4%EB%B0%8B-%EC%A0%84%EB%9E%B5">브랜치 및 커밋 전략</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%8A%A4%EC%BC%88%EB%A0%88%ED%86%A4">페이지 스켈레톤</li>
  <li><a href="https://github.com/wlsh44/sns/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8">테스트</li>
</ul>
<!--
- 트러블 슈팅
  - [좋아요, 팔로우 시 db 과부화 걸리는 현상](https://github.com/wlsh44/sns/wiki/%EC%A2%8B%EC%95%84%EC%9A%94,-%ED%8C%94%EB%A1%9C%EC%9A%B0-%EC%8B%9C-db-%EA%B3%BC%EB%B6%80%ED%99%94-%EA%B1%B8%EB%A6%AC%EB%8A%94-%ED%98%84%EC%83%81)
  - [[WARN] firstResult maxResults specified with collection fetch; applying in memory!](https://github.com/wlsh44/sns/wiki/%5BWARN%5D-firstResult-maxResults-specified-with-collection-fetch;-applying-in-memory!)
  - [좋아요 캐싱 문제](https://github.com/wlsh44/sns/wiki/%EC%A2%8B%EC%95%84%EC%9A%94-%EC%BA%90%EC%8B%B1-%EB%AC%B8%EC%A0%9C)
  - [좋아요 동시성 문제](https://github.com/wlsh44/sns/wiki/%EC%A2%8B%EC%95%84%EC%9A%94-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C)

- <a href="https://github.com/wlsh44/sns/wiki/%ED%9A%8C%EA%B3%A0">회고</a>

- <a href="https://github.com/wlsh44/sns/wiki/%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8">성능 테스트</a>
  - <a href = "https://github.com/wlsh44/sns/wiki/%EC%B5%9C%EC%8B%A0-%ED%94%BC%EB%93%9C-%EA%B2%80%EC%83%89">최신 피드 검색</a>
  - <a href = "https://github.com/wlsh44/sns/wiki/%EC%A2%8B%EC%95%84%EC%9A%94-%EC%BA%90%EC%8B%B1">좋아요 캐싱</a>
-->
## 📌 프로젝트 목표 및 중점 사항

- SNS 서비스 설계 및 구현
- JPA 활용과 N + 1 문제 경험 및 쿼리 튜닝을 통한 해결  
- Junit을 이용하여 높은 커버리지의 단위 테스트 작성을 통해 리팩터링 등의 과정에도 코드의 신뢰성 경험
- CI/CD를 적용하여 자동화 된 빌드와 무중단 배포 경험
- 성능 테스트을 경험하고, 개선을 통한 차이 확인
- 캐싱을 적용하여 과부화가 걸릴 것이라 판단되는 시나리오의 성능 개선(진행 중)

## 📌 주요 기능

- 인증 및 인가 기능
- 게시글 기능
- 댓글 기능
- 팔로우 기능
- 좋아요 기능
- 알람 기능
- 피드 기능
