# safishamsi/graphify 저장소 종합 요약

## 프로젝트 개요

**Graphify**는 코드, SQL, 문서, PDF, 이미지, 동영상 등 다양한 파일을 **쿼리 가능한 지식 그래프(Knowledge Graph)**로 변환하는 AI 코딩 어시스턴트 스킬입니다.
Claude Code, Cursor, Gemini CLI, GitHub Copilot CLI, Codex 등 주요 AI 플랫폼과 호환됩니다.

- **PyPI**: `graphifyy` (CLI 명령어: `graphify`)
- **라이선스**: MIT / **언어**: Python 100%
- **초기 릴리즈**: 2026년 4월 3일 / 약 48,000 stars

---

## 핵심 기능

| 기능 | 설명 |
|---|---|
| 지식 그래프 생성 | 파일 내 개념과 관계를 추출해 통합 그래프 구성 |
| 인터랙티브 HTML 그래프 | 검색/필터 기능이 있는 시각적 그래프 출력 |
| Markdown 리포트 | 핵심 개념과 연결 관계 요약 보고서 |
| 증분 처리 | 변경된 파일만 재처리 (`--update`) |
| 파일 감시 | 파일 변경 시 자동 재빌드 (`--watch`) |
| 위키 생성 | Wikipedia 스타일 탐색 가능한 위키 (`--wiki`) |
| 토큰 효율성 | 원본 파일 직접 읽기 대비 **최대 71.5배** 토큰 감소 |

---

## 기술 스택

- **NetworkX** — 그래프 데이터 구조
- **tree-sitter** — 로컬 AST 파싱 (31개 이상 언어 지원)
- **graspologic** — 커뮤니티 탐지
- **Leiden 알고리즘** — 클러스터링
- **vis.js** — 인터랙티브 HTML 시각화
- 선택적: `neo4j`, `pdf`, `mcp`, `watch`

---

## 파이프라인 아키텍처 (7단계)

```
detect() → extract() → build_graph() → cluster() → analyze() → report() → export()
```

각 단계는 독립 모듈로 분리되며, 모든 출력은 `graphify-out/` 디렉토리에 저장됩니다.

---

## 사용법

```bash
# 설치
pip install graphifyy && graphify install

# 주요 명령
/graphify .                   # 현재 디렉토리 분석
/graphify ./src --mode deep   # 심층 의미 추출
/graphify ./src --update      # 증분 처리
/graphify ./src --watch       # 실시간 감시
/graphify query "검색어"      # 기존 그래프 쿼리
```

---

## 외부 서비스 연결 여부

| 서비스 | 필수? | 트리거 |
|---|---|---|
| Neo4j | 선택 (옵션 설치) | 사용자가 명시적으로 `push_to_neo4j()` 호출 시 |
| Twitter/X oEmbed | 선택 | 사용자가 트윗 URL 직접 입력 시 |
| arXiv API | 선택 | 사용자가 arXiv URL 직접 입력 시 |
| unpkg.com (CDN) | 해당 없음 | 생성된 HTML을 브라우저에서 열 때 |

**없는 것들**: Sentry, Mixpanel, Datadog 등 텔레메트리/분석 도구 일절 없음. 자동 phone-home 없음.
→ 사용자가 직접 설정하지 않는 한, 메이저 AI 회사 외 다른 곳으로 데이터 전송 없음.

---

## 주목할 점

1. **로컬 AST 처리** — 코드 파싱은 tree-sitter로 완전 로컬 수행
2. **신뢰도 기반 엣지 태깅** — `EXTRACTED` / `INFERRED` / `AMBIGUOUS` 분류로 투명성 확보
3. **크로스-프로젝트 병합** — 여러 프로젝트 그래프를 합쳐 통합 지식 베이스 구성 가능
4. **MCP 서버 통합** — 생성된 그래프를 AI 에이전트가 직접 쿼리 가능
5. **빠른 성장세** — 2026년 4월 첫 릴리즈 이후 6주 만에 약 48,000 stars 달성
