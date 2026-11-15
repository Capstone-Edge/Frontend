# SmartHome AIoT — Frontend

자연어 기반 스마트홈 AIoT 제어 시스템의 3D 시뮬레이터 프론트엔드입니다.

사용자가 음성(Edge)이나 텍스트로 명령하면 [Backend](https://github.com/Capstone-Edge/Backend)가 해석·실행하고, 바뀐 기기 상태가 WebSocket으로 이 화면에 실시간 반영됩니다.

## 주요 기능

- **3D 집 시뮬레이터** — GLB 집 모델 위에 기기 상태를 시각화하고, 로봇청소기는 구역·문 경로를 따라 이동
- **지원 기기** — 에어컨, TV, 공기청정기, 로봇청소기, 오븐, 조명, 세탁기
- **대화 패널** — 사용자 명령과 Edge·Backend 응답을 시간순으로 표시
- **실시간 동기화** — 기기 상태·대화용 WebSocket 2개로 Backend와 연결

## 기술 스택

| 구분 | 기술 |
|---|---|
| UI | React 18, TypeScript, Tailwind CSS |
| 3D | three.js, React Three Fiber, drei |
| 상태 관리 | Zustand |
| 빌드 | Vite |

## 구조

```text
src/
├─ components/
│  ├─ RoomSimulator.tsx   3D 집 모델·기기 시각화
│  └─ ChatPanel.tsx       명령·응답 대화 패널
├─ store/deviceStore.ts   기기 상태·WebSocket 연결
└─ types/                 기기 상태 타입
public/models/            3D 집 모델(GLB)
```

## 실행

```bash
npm install
npm run dev     # http://localhost:5173
```

Backend 서버(`http://localhost:8000`)가 먼저 실행되어 있어야 합니다.

```bash
npm run build   # 프로덕션 빌드
```
