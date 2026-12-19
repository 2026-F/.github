<h1 align="center">ArtBid</h1>

<p align="center">
  <a href="https://github.com/2026-F/frontend"><strong>Frontend</strong></a> ·
  <a href="https://github.com/2026-F/Artbid"><strong>Backend</strong></a>
</p>

<p align="center">
  <strong>신진 작가와 새로운 컬렉터를 연결하는 실시간 미술품 경매 플랫폼</strong>
</p>

## 서비스 소개

ArtBid는 신진 작가와 소규모 갤러리의 작품을 발견하고, 실시간 온라인 경매를 통해 소장할 수 있는 미술품 거래 서비스입니다.

미술품 구매 경험이 적은 컬렉터도 작품과 작가의 이야기를 살펴보고 라이브 방송에서 작품을 감상하며 경매에 참여할 수 있습니다. 3D 뷰어와 공간 미리보기 기능은 작품을 자신의 공간에 배치해 보는 경험을 제공해 구매 결정을 돕습니다.

작가와 갤러리는 작품 위탁부터 경매 진행, 판매 내역 및 정산 관리까지 한곳에서 이용할 수 있습니다.

<br>

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 작품 탐색과 사전 관람 | 카테고리, 작가 및 작품 정보를 살펴보고 경매 시작 전 작품을 미리 관람합니다. 관심 작품을 저장해 다시 확인할 수 있습니다. |
| 실시간 온라인 경매 | 입찰 가격, 현재 최고가, 입찰 현황과 남은 시간을 실시간으로 확인하며 경매에 참여합니다. 마감까지 30초 이하인 시점에 유효한 입찰이 들어오면 기존 마감 시각을 30초 연장합니다(Anti-Sniping). |
| 라이브 방송과 채팅 | 경매 진행자가 작품을 실시간으로 소개하고, 시청자는 방송을 보면서 채팅과 입찰에 참여합니다. 한 번의 라이브 방송에서 여러 작품의 경매를 순차적으로 진행할 수 있습니다. |
| 3D 및 AR 작품 미리보기 | 3D 뷰어로 작품을 여러 각도에서 감상하고, 카메라 또는 사진을 활용해 자신의 공간에 작품을 배치해 볼 수 있습니다. 지원 기기에서는 AR 기능도 이용할 수 있습니다. |
| 결제 및 배송·정산 관리 | 낙찰 이후 토스페이먼츠 결제, 배송 정보 확인, 위탁자의 판매 내역 및 정산 관리를 지원합니다. |
| 위탁 및 심사 관리 | 위탁자는 작품 정보와 미디어를 등록하고, 관리자는 등록된 작품을 심사하며 경매 개설과 운영을 관리합니다. |
| 마이페이지 | 관심 작품, 입찰 내역, 결제 및 주문 내역과 소장 작품을 확인하고 회원 정보를 관리합니다. |
| 디지털 작품 보증서 | 작품 정보를 기반으로 서명된 보증서를 발급하고, 일련번호와 서명을 통해 발급 정보의 진위를 검증하는 API를 제공합니다. |

<br>

## 서비스 아키텍처

![ArtBid 서비스 아키텍처](assets/service-architecture.png)

### 실시간 입찰 처리

```mermaid
sequenceDiagram
    participant U as 입찰자
    participant B as Spring Boot
    participant R as Redis
    participant P as PostgreSQL
    participant V as 경매 구독자

    U->>B: 입찰 요청
    B->>R: Lua 스크립트로 입찰 판정
    R-->>B: 입찰 판정 결과
    alt Redis 입찰 판정 통과
        B->>P: 조건부 UPDATE 및 입찰 기록 저장
        alt 데이터베이스 반영 성공
            P-->>B: 트랜잭션 커밋
            B-->>V: SSE 경매 상태 이벤트
            B-->>U: 입찰 성공 응답
        else 데이터베이스 반영 실패
            P-->>B: 반영 실패
            B-->>U: 실패 응답
        end
    else 입찰 조건 미충족
        B-->>U: 입찰 거절
    end
```

### 배포 및 모니터링

- **Frontend:** Vercel
- **Backend:** AWS EC2, Docker
- **CI/CD:** GitHub Actions, GitHub Container Registry (GHCR)
- **Load Test:** k6
- **Monitoring:** Spring Boot Actuator, Micrometer, Prometheus, Grafana, cAdvisor

<br>

## 기술 스택

| 구분 | 기술 |
| :---: | --- |
| **Frontend** | ![Next.js 14](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React 18](https://img.shields.io/badge/React_18-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) <br> ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=for-the-badge) ![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white) |
| **Backend** | ![Java 21](https://img.shields.io/badge/Java_21-E76F00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot 3.3](https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) <br> ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white) |
| **Database** | ![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis 7](https://img.shields.io/badge/Redis_7-DC382D?style=for-the-badge&logo=redis&logoColor=white) |
| **Realtime & Event** | ![SSE](https://img.shields.io/badge/SSE-2563EB?style=for-the-badge) ![Redis Lua](https://img.shields.io/badge/Redis_Lua-DC382D?style=for-the-badge&logo=lua&logoColor=white) ![Redis Streams](https://img.shields.io/badge/Redis_Streams-DC382D?style=for-the-badge&logo=redis&logoColor=white) <br> ![Transactional Outbox](https://img.shields.io/badge/Transactional_Outbox-475569?style=for-the-badge) |
| **Security** | ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white) ![HMAC-SHA256](https://img.shields.io/badge/HMAC--SHA256-475569?style=for-the-badge) |
| **Live Streaming & 3D/AR** | ![Amazon IVS Real-Time](https://img.shields.io/badge/Amazon_IVS_Real--Time-FF9900?style=for-the-badge) ![IVS Web Broadcast SDK](https://img.shields.io/badge/IVS_Web_Broadcast_SDK-232F3E?style=for-the-badge) <br> ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white) ![Google model-viewer](https://img.shields.io/badge/Google_model--viewer-4285F4?style=for-the-badge&logo=google&logoColor=white) |
| **Media** | ![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge) ![AWS Elemental MediaConvert](https://img.shields.io/badge/AWS_MediaConvert-FF9900?style=for-the-badge) ![MinIO (로컬)](https://img.shields.io/badge/MinIO_(Local)-C72E49?style=for-the-badge) |
| **Payment** | ![Toss Payments](https://img.shields.io/badge/Toss_Payments-0064FF?style=for-the-badge) |
| **DevOps** | ![AWS EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white) <br> ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) <br> ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![GHCR](https://img.shields.io/badge/GHCR-181717?style=for-the-badge&logo=github&logoColor=white) |
| **Test** | ![Spring Boot Test](https://img.shields.io/badge/Spring_Boot_Test-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge) ![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white) |
| **Monitoring** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white) ![cAdvisor](https://img.shields.io/badge/cAdvisor-475569?style=for-the-badge) <br> ![Micrometer](https://img.shields.io/badge/Micrometer-4A90E2?style=for-the-badge) |

<br>

## 👥 Member

| Name | 이용욱 | 이혜령 | 김형수 | 정혜원 |
| :---: | :---: | :---: | :---: | :---: |
| Profile | <img src="assets/members/yongwook0001-hub.png" width="140" alt="이용욱 프로필"> | <img src="assets/members/hyernglee.png" width="140" alt="이혜령 프로필"> | <img src="assets/members/mvngsu.png" width="140" alt="김형수 프로필"> | <img src="assets/members/jungjungjungdd-ai.png" width="140" alt="정혜원 프로필"> |
| Role | Team Leader,<br>Full Stack,<br>DevOps | Full Stack,<br>UI/UX | Full Stack,<br>Live Streaming | Full Stack,<br>3D/AR &amp; Media |
| GitHub | [![yongwook0001-hub](https://img.shields.io/badge/-yongwook0001--hub-181717?style=social&logo=github)](https://github.com/yongwook0001-hub) | [![hyernglee](https://img.shields.io/badge/-hyernglee-181717?style=social&logo=github)](https://github.com/hyernglee) | [![mvngsu](https://img.shields.io/badge/-mvngsu-181717?style=social&logo=github)](https://github.com/mvngsu) | [![jungjungjungdd-ai](https://img.shields.io/badge/-jungjungjungdd--ai-181717?style=social&logo=github)](https://github.com/jungjungjungdd-ai) |
