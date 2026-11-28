## 안녕하세요, 김진영입니다

컴퓨터공학과 4학년이고, 풀스택 개발자를 목표로 공부하고 있습니다.

### 프로젝트: BOSUN (캡스톤, 2026.09 ~ 11 · 최종 발표·졸업작품 전시 완료)

자연어로 Docker를 관리하되, 실제 실행은 정책과 사용자 승인이 정하는 서비스입니다. 4인 팀에서 **WEB(채팅 화면 + WEB 백엔드)**을 맡았습니다.

- 위험한 작업을 실행 직전에 멈추고 승인 카드로 보여 주는 채팅 화면
- Agent 스트림을 중계하고 승인 만료·중복을 처리하는 백엔드
- 허용·묻기·거부를 웹에서 옮겨 저장하는 정책 보드
- 웹과 Agent를 컨테이너 하나로 설치하는 구성
- 채팅에서 승인해 만든 볼륨 백업을 sha256 지문과 함께 보여 주는 백업 화면

커밋 110개, 가짜 Agent로 돌리는 백엔드·화면·실행 관리 테스트 258개를 만들었고, 실제 설치판으로 시연 시나리오를 돌려 찾은 문제를 팀과 함께 고쳤습니다.

- **포트폴리오**: https://rlawlsy.github.io/2026-capstone-bosun-agent/
- **코드(팀 저장소)**: https://github.com/bosun-agent/bosun-agent
- **내 포크**: https://github.com/rlawlsy/bosun-agent

### 기술

TypeScript · React · Node.js (Hono) · SQLite · Docker · Python · Java · C/C++ · SQL
