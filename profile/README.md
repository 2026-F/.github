<h2 align="center">
  <a href="https://github.com/2026-F/frontend">Frontend</a> |
  <a href="https://github.com/2026-F/Artbid">Backend</a>
</h2>

<p align="center">
  <a href="https://artbid-chi.vercel.app/"><strong>Artbid</strong></a>
</p>

<p align="center">
  <img src="assets/artbid-hero.png" alt="신진 작가와 새로운 컬렉터를 연결하는 실시간 미술품 경매 플랫폼, ArtBid">
</p>

## 🎨 Introduce

ArtBid는 신진 작가와 소규모 갤러리의 작품을 발견하고, 실시간 온라인 경매를 통해 소장할 수 있는 미술품 거래 플랫폼입니다.

미술품 구매 경험이 적은 컬렉터도 작품과 작가의 이야기를 살펴보고 라이브 방송에서 작품을 감상하며 경매에 참여할 수 있습니다. 3D 뷰어와 공간 미리보기 기능은 작품을 자신의 공간에 배치해 보는 경험을 제공해 구매 결정을 돕습니다.

작가와 갤러리는 작품 위탁부터 경매 진행, 판매 내역 및 정산 관리까지 한곳에서 이용할 수 있습니다.

<br>

## 🏁 Features

<table>
  <tbody>
    <tr>
      <th width="50%"><h3>작품 탐색</h3></th>
      <th width="50%"><h3>실시간 경매</h3></th>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src="assets/features/artwork-discovery.gif" width="300" alt="카테고리별 작품 탐색 및 상세 관람"></td>
      <td align="center"><img src="assets/features/realtime-auction.gif" width="300" alt="실시간 경매 현황 및 입찰 금액 선택"></td>
    </tr>
    <tr>
      <td align="center">카테고리별 작품을 탐색하고 작품과 작가 정보를 확인합니다.</td>
      <td align="center">현재가와 남은 시간, 실시간 입찰 내역을 확인하며 입찰에 참여합니다.</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th><h3>3D 작품 뷰어</h3></th>
      <th><h3>공간 미리보기</h3></th>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src="assets/features/3d-viewer.gif" width="300" alt="3D 작품 회전 및 확대·축소"></td>
      <td align="center"><img src="assets/features/space-preview.gif" width="300" alt="벽 사진에 작품 배치 및 크기 조절"></td>
    </tr>
    <tr>
      <td align="center">작품을 여러 각도에서 회전하고 확대해 감상합니다.</td>
      <td align="center">내 공간의 사진에 작품을 배치하고 크기를 조절해 미리 감상합니다.</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th><h3>마이페이지</h3></th>
      <th><h3>라이브 방송</h3></th>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src="assets/features/mypage.gif" width="300" alt="관심 작품 전시관, 입찰 내역, 소장 작품"></td>
      <td align="center"><img src="assets/features/live-auction.gif" width="300" alt="라이브 작품 소개, 채팅 및 입찰"></td>
    </tr>
    <tr>
      <td align="center">관심 작품, 입찰 내역과 소장 작품을 한곳에서 확인합니다.</td>
      <td align="center">실시간 작품 소개를 시청하며 채팅과 입찰에 참여합니다.</td>
    </tr>
  </tbody>
</table>

<br>

## 💡 Service Architecture

![ArtBid 서비스 아키텍처](assets/service-architecture.png)

### Auction & Payment Flow

![실시간 입찰, 경매 마감 및 결제 처리 흐름](assets/auction-payment-flow.png)

<br>

## 🔧 Technology Stack

| 구분 | 기술 |
| :---: | --- |
| **Frontend** | ![Next.js 14](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React 18](https://img.shields.io/badge/React_18-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white) |
| **Backend** | ![Java 21](https://img.shields.io/badge/Java_21-E76F00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot 3.3](https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white) |
| **Database** | ![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis 7](https://img.shields.io/badge/Redis_7-DC382D?style=for-the-badge&logo=redis&logoColor=white) |
| **Media & Payment** | ![Amazon IVS Real-Time](https://img.shields.io/badge/Amazon_IVS_Real--Time-FF9900?style=for-the-badge) ![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge) ![Google model-viewer](https://img.shields.io/badge/Google_model--viewer-4285F4?style=for-the-badge&logo=google&logoColor=white) ![Toss Payments](https://img.shields.io/badge/Toss_Payments-0064FF?style=for-the-badge) |
| **DevOps** | ![AWS EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) |
| **Monitoring & Test** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white) ![cAdvisor](https://img.shields.io/badge/cAdvisor-475569?style=for-the-badge) ![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge) |

<br>

## 👥 Team-F

| Name | 이용욱 | 이혜령 | 김형수 | 정혜원 |
| :---: | :---: | :---: | :---: | :---: |
| Profile | <img src="assets/members/yongwook0001-hub.png" width="140" alt="이용욱 프로필"> | <img src="assets/members/hyernglee.png" width="140" alt="이혜령 프로필"> | <img src="assets/members/mvngsu.png" width="140" alt="김형수 프로필"> | <img src="assets/members/jungjungjungdd-ai.png" width="140" alt="정혜원 프로필"> |
| Role | Team Leader,<br>Full Stack,<br>DevOps | Full Stack,<br>UI/UX | Full Stack,<br>Live Streaming | Full Stack,<br>3D/AR &amp; Media |
| GitHub | [![yongwook0001-hub](https://img.shields.io/badge/-yongwook0001--hub-181717?style=social&logo=github)](https://github.com/yongwook0001-hub) | [![hyernglee](https://img.shields.io/badge/-hyernglee-181717?style=social&logo=github)](https://github.com/hyernglee) | [![mvngsu](https://img.shields.io/badge/-mvngsu-181717?style=social&logo=github)](https://github.com/mvngsu) | [![jungjungjungdd-ai](https://img.shields.io/badge/-jungjungjungdd--ai-181717?style=social&logo=github)](https://github.com/jungjungjungdd-ai) |
