<img width="1669" height="911" alt="Screenshot 2026-12-11 131135" src="https://github.com/user-attachments/assets/dae1e647-d9d9-427f-b268-436b340b40da" />

# Local LLM Tree-View Split Chat

로컬 LLM(Ollama, LM Studio) API와 연동하여, 답변 중 궁금한 텍스트를 드래그해 오른쪽으로 무한히 파생 질문 트리를 뻗어 나갈 수 있는 단일 HTML 기반 웹 채팅 UI입니다.

## 주요 기능
- **다단계 트리형 파생 질문 (Branching Thread):** 본문 또는 파생 카드의 텍스트를 드래그하면 우측 열에 연결된 질문 카드가 생성되며, SVG 베지어 곡선으로 출처와 연결됩니다.
- **내장 마크다운 렌더러:** 외부 CDN 없이 오프라인 환경에서도 코드 블록, 표, 리스트, 볼드 서식을 실시간으로 렌더링합니다.
- **패널 폭 자유 조절 및 상태 저장:** 좌측 대화 목록과 메인 채팅창의 경계선을 드래그해 너비를 조절할 수 있으며, 모든 대화와 트리 구조는 브라우저 `LocalStorage`에 자동 저장됩니다.

## 실행 방법
1. 로컬 LLM 서버를 **CORS 허용** 상태로 실행합니다.
   - **Ollama:** `set OLLAMA_ORIGINS=* && ollama serve` (Windows)
   - **LM Studio:** `Developer` 탭 → `Server Settings` → `Enable CORS` 활성화 후 서버 시작
2. 프로젝트 폴더에서 로컬 웹 서버를 실행합니다.
   ```bash
   python -m http.server 8000
   ```
3. 브라우저에서 `http://localhost:8000` 으로 접속하여 사용합니다.
