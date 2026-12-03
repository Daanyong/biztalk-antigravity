# AGENTS.md — 업무 말투 변환기 (`biztalk_antigravity`)

이 파일은 `biztalk_antigravity` 프로젝트에서 Antigravity 에이전트가 작업을 수행할 때 반드시 따라야 할 프로젝트 개요, 구조, 개발 원칙 및 검증 규칙을 정의합니다.

---

## 1. 프로젝트 개요

- **서비스명**: 업무 말투 변환기 (One Day 프로젝트)
- **목적**: 사용자가 전달하고 싶은 원문을 입력하고 수신 대상을 선택하면, AI가 상황에 맞는 비즈니스 업무 말투로 변환해 주는 웹 서비스
- **핵심 사용자 흐름**: 원문 입력 → 수신 대상 선택(4종) → `[변환하기]` 클릭 → FastAPI → LangChain(`langchain-upstage`) → Upstage Solar 모델 호출 → 변환 결과 출력 및 `[복사하기]`
- **현재 상태**: 초기 기획·문서화 및 에이전트 환경 설정 단계 (`개요서_업무말투변환기.md`, `PRD_업무말투변환기.md`, `.agents/`, `.env`, `.gitignore` 존재. `backend/`, `frontend/`, `.venv/`는 구현 예정)

### 참고 문서
- 프로그램 개요서: `개요서_업무말투변환기.md`
- 제품 요구사항 명세서(완료 기준): `PRD_업무말투변환기.md`

---

## 2. 디렉토리 구조

### 현재 존재하는 파일/폴더
```text
biztalk_antigravity/
├── .agents/
│   ├── mcp_config.json                 # MCP 서버 설정 (github, context7, playwright)
│   └── skills/
│       ├── frontend-design/SKILL.md    # 프론트엔드 디자인 가이드 스킬
│       └── karpathy-guidelines/SKILL.md# 최소 변경·단순성 코딩 가이드 스킬
├── .env                                # 환경 변수 (API 키 등, Git 추적 제외)
├── .gitignore                          # Git 제외 목록 (현재 .env만 등록됨)
├── 개요서_업무말투변환기.md             # 프로그램 개요 및 실습 범위
└── PRD_업무말투변환기.md                # 상세 스펙, 완료 체크리스트, 구현 순서
```

### 구현 목표 구조 (`PRD_업무말투변환기.md` 기준)
```text
biztalk_antigravity/
├── .venv/                              # Python 가상환경
├── backend/
│   ├── main.py                         # FastAPI 앱, CORS, 정적 페이지(index.html) 라우팅
│   ├── requirements.txt                # 백엔드 의존성 패키지 및 최신 버전 명시
│   ├── models/
│   │   └── schemas.py                  # Pydantic 요청/응답 스키마
│   ├── prompts/
│   │   └── templates.py                # 수신 대상별 프롬프트 템플릿
│   ├── services/
│   │   └── tone_converter.py           # LangChain + Upstage Solar 연동 로직
│   └── routers/
│       └── convert.py                  # /api/convert 라우터
└── frontend/
    ├── index.html                      # 메인 UI
    ├── css/
    │   └── style.css                   # 스타일시트
    └── js/
        └── app.js                      # API 호출, 로딩 상태, 복사 기능
```

---

## 3. 기술 스택 및 핵심 스펙

| 영역 | 기술 / 사양 | 비고 |
|---|---|---|
| **프론트엔드** | HTML5 / CSS3 / Vanilla JS (ES6+) | 프레임워크 사용 안 함 |
| **백엔드** | Python 3.11+ / FastAPI / Uvicorn | Swagger UI (`/docs`) 제공 |
| **AI 연동** | `langchain`, `langchain-upstage`, Upstage Solar | `PRD`는 `Solar-Pro4`(`solar-Pro4`), `개요서` 일부는 `Solar-Pro3` 표기 — 구현 전 공식 모델명 확인 필수 |
| **환경 변수** | `python-dotenv` | `.env` 내 `UPSTAGE_API_KEY` 사용 |
| **배포** | GitHub / Vercel | 프론트엔드·백엔드 배포 연동 |

### API 및 수신 대상 스펙
- **`GET /health`**: `{ "status": "ok" }` 반환
- **`POST /api/convert`**:
  - 요청: `{ "text": string (1자 이상), "target_audience": "boss" | "colleague" | "client" | "team" }`
  - 응답(200): `{ "converted_text": string, "target_audience": string, "original_text": string }`
  - 오류: `422` (입력 검증 오류), `500` (LLM API 호출 오류)
- **정적 페이지 서빙**: FastAPI에서 `index.html` 라우팅 지원 (`PRD` §2 참고)
- **수신 대상 4종**:
  - `boss`: 상사 / 임원 (격식 있는 경어체, 공손하고 간결하게)
  - `colleague`: 타팀 동료 (정중하되 협조적인 업무 어조)
  - `client`: 고객 / 외부 (친절하고 신뢰감을 주는 서비스 어조)
  - `team`: 팀 내 동료 (간결하고 실무적인 어조)

---

## 4. Antigravity 개발 및 행동 규칙

### 4-1. 바이브 코딩 3원칙 (`PRD` §1 준수)
1. **완료 기준 먼저 (범위 엄수)**:
   - `PRD_업무말투변환기.md` §2의 **완료 체크리스트**와 §4의 **필수 기능(`F-01`~`F-06`)** 구현에만 집중합니다.
   - **구현 제외 대상**: 로그인/회원 기능, DB 및 변환 이력 저장, 과도한 디자인 고도화, 복잡한 에러 재시도 로직 등은 사용자가 별도로 요청하지 않는 한 절대 임의로 추가하지 않습니다.
2. **조사 먼저, 구현 나중**:
   - `langchain`, `langchain-upstage`, Upstage Solar 모델 ID(`Solar-Pro4` 등) 및 패키지 최신 버전은 코드를 작성하기 전에 `context7` MCP나 공식 문서로 먼저 확인하고, 연동 방법을 설명한 뒤 구현합니다.
   - `backend/requirements.txt` 작성 시에도 추측하지 말고 `context7` 등으로 최신 버전을 확인하여 명시합니다.
3. **버그는 분석 먼저, 수정 나중**:
   - 에러가 발생하면 즉시 코드를 추측 수정하지 말고, 원인을 먼저 분석해 사용자에게 설명한 뒤 수정을 진행합니다.

### 4-2. 코딩 및 UI 설계 규칙 (`.agents/skills/` 연계)
- **Karpathy Guidelines** (`.agents/skills/karpathy-guidelines/SKILL.md`):
  - 불확실한 가정이나 문서 간 불일치(예: `Solar-Pro3` vs `Solar-Pro4`, Vercel 배포 방식 등)는 임의로 결정하지 말고 사용자에게 확인합니다.
  - 단일 용도 코드에 불필요한 추상화나 과도한 설정을 넣지 않고, 요청된 범위만 최소·정확하게 수정합니다.
- **Frontend Design** (`.agents/skills/frontend-design/SKILL.md`):
  - UI를 구현하거나 다듬을 때 해당 스킬의 타이포그래피·색상·레이아웃 원칙을 참고하되, PRD의 *"디자인 고도화 제외 / 핵심 기능 우선"* 제약을 벗어나지 않는 간결한 단일 화면 구조를 유지합니다.

### 4-3. 보안 및 환경 관리 규칙
- **`.env` 파일 보호**: `.env` 파일의 내용을 읽거나, 터미널에 출력하거나, Git에 커밋하지 않습니다.
- **`.gitignore` 보완**: 현재 `.gitignore`에는 `.env`만 등록되어 있습니다. `.venv/` 생성이나 Python 실행 전에 `.venv/`, `__pycache__/`, `*.pyc`, `.DS_Store`, `node_modules/`가 포함되도록 유지합니다.
- **CORS 설정**: 로컬 개발 시 프론트엔드 호출이 가능하도록 CORS를 허용하고, 배포 시 실제 도메인으로 제한할 수 있도록 주석/설정 포인트를 남깁니다.

### 4-4. MCP 도구 활용 (`.agents/mcp_config.json`)
- **`context7`**: `fastapi`, `langchain`, `langchain-upstage`, `pydantic` 등 패키지 버전 및 최신 API 사용법 확인에 우선 사용합니다.
- **`playwright`**: 프론트엔드 구현 후 실제 브라우저 렌더링, 수신 대상 버튼 토글, 변환 요청·결과 출력, 복사 버튼 동작을 검증할 때 사용합니다.
- **`github`**: 원격 저장소 조회·연동 시 사용하되, 사용자 확인 없이 커밋/푸시하지 않습니다.

### 4-5. 단계별 구현 및 검증 기준
구현은 PRD §8의 순서를 따르며, 각 단계마다 동작을 검증합니다.
1. **STEP 1 (환경 준비)**: `.gitignore` 정리 → `backend/requirements.txt` 작성(최신 버전 확인) → `.venv` 생성 및 패키지 설치
2. **STEP 2 (백엔드)**: `schemas.py` → `templates.py` → `tone_converter.py` → `convert.py` → `main.py` 순으로 구현 후 `uvicorn main:app --reload --port 8000` 실행, `GET /health`, `POST /api/convert`, `/docs` 접속 확인
3. **STEP 3 (프론트엔드)**: `index.html` → `style.css` → `app.js` 구현 후 브라우저에서 입력, 4종 대상 선택, 로딩 표시, 결과 출력, 클립보드 복사 동작 확인
4. **STEP 4 (배포)**: `app.js`의 `API_BASE` 및 Vercel 설정 확인 후 배포 URL에서 실제 변환 동작 확인

---

## 5. @PRD_업무말투변환기.md 문서와 AGENTS.md 문서 항상 최신화 하기
- 모든 변경사항이 발생하면 (예를 들어 기능이나 요구사항이 변경 되거나, 화면명세가 변경되거나, Source Code가 변경 되거나 라이브러리 버전이 변경되면) 관련된 markdown 문서들도 반드시 업데이트 합니다. 
- 구현이 완료된 사항들은 `@PRD_업무말투변환기.md\2. 완료 체크리스트`에 모두 체크표시를 해서 완료 되었음을 반드시 표시하세요.
- `@PRD_업무말투변환기.md\8. 단계별 구현 순서` 에서도 단계별로 구현이 완료되면 체크표시를 해서 완료 되었음을 반드시 표시하세요.