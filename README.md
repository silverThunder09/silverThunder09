<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:8EC5FC,100:E0C3FC&height=205&section=header&text=Jeon%20Eungi&fontSize=54&fontAlignY=38&desc=Backend%20Engineering%20%7C%20Applied%20AI&descAlignY=63)

### Java·Spring Boot로 백엔드를 개발하고, LLM 기능과 AI 에이전트 워크플로를 만드는 전은기입니다.

[![Velog](https://img.shields.io/badge/Velog-20C997?style=flat-square&logo=Velog&logoColor=white)](https://velog.io/@jeoneungi/posts)

</div>

## 주요 프로젝트

### [JDSnack](https://github.com/silverThunder09/jdsnack-agent-os-project) · AI 이력서 분석 서비스

- **LLM 연동** · Gemini 기반 채용공고 매칭과 이력서 첨삭을 Spring Boot API에 연결했습니다. 두 분석을 병렬로 실행하고, 한쪽이 실패해도 성공한 결과는 반환합니다. [분석 API 설계](https://github.com/silverThunder09/jdsnack-agent-os-project/blob/main/docs/architecture/analysis-api-spec.md)
- **AI 에이전트 워크플로** · Codex의 구현과 읽기 전용 PR 리뷰를 분리했습니다. 리뷰 통과와 필수 CI 검사를 자동 병합 조건으로 설정했습니다. [PR 자동화 설계](https://github.com/silverThunder09/jdsnack-agent-os-project/blob/main/.agent-os/operations/pr-automation-loop.md)

### [알밤메이트](https://github.com/bamsongi-club/albam-mate) · 보드게임 모임 플랫폼

- **AI 모임 도우미** · AI가 모임 초안을 만들고 사용자가 확인하면 방을 생성하는 흐름을 담당했습니다. 같은 확인 요청이 동시에 들어와도 방이 하나만 생성되도록 처리했습니다. [설계와 검증](https://github.com/bamsongi-club/albam-mate/blob/main/docs/adr/room/0075-p2-ai-draft-confirmation-and-idempotent-room-command.md)
- **실시간 채팅** · WebSocket 채팅과 방 참가를 담당했습니다. Redis 연결을 분리한 뒤 k6 채팅 부하 테스트에서 HTTP 500 응답을 **700~760건에서 0건**으로 줄였습니다. [부하 테스트 결과](https://github.com/bamsongi-club/albam-mate/blob/main/docs/measurements/k6/eungi/chat-delivery-capacity-2026-08-12-after-607.md)

## 기술 스택

- **백엔드** · Java, Spring Boot, JPA, PostgreSQL, Redis, WebSocket
- **AI** · Codex, Claude, Gemini, Grok
- **자동화·검증** · GitHub Actions, Docker, k6

## GitHub Stats

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=silverThunder09&theme=vue)](https://github.com/silverThunder09)

[![GitHub Profile Summary](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=silverThunder09&theme=vue)](https://github.com/silverThunder09)

</div>

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:8EC5FC,100:E0C3FC&height=120&section=footer)

</div>
