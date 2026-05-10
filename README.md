# NotebookLM Wiki Pipeline

Drive에 있는 대용량 PDF를 Claude/Codex 컨텍스트에 직접 넣지 않고, NotebookLM이 먼저 읽게 한 뒤 결과만 받아 Obsidian Wiki 노트로 정리하는 토큰 절감 파이프라인입니다.

바이브 코딩에서 가장 비싼 실수는 "자료를 많이 넣으면 AI가 알아서 잘하겠지"라고 믿고 원문 전체를 컨텍스트에 밀어 넣는 것입니다. 이 프로젝트는 그 반대로 움직입니다. 원문 독해는 NotebookLM에 맡기고, Codex는 질문 설계, 구조화, wikilink 연결, 파일 생성을 담당합니다.

## 왜 필요한가

AI 코딩 도구의 성능이 좋아질수록 병목은 모델 지능보다 컨텍스트 관리와 토큰 비용이 됩니다. 특히 PDF, 보고서, 기준서, 매뉴얼처럼 긴 문서를 다룰 때는 원문 전체를 넣는 방식이 빠르게 한계에 부딪힙니다.

예를 들어 100페이지 PDF를 Drive MCP로 직접 읽으면 수만 토큰이 Claude 컨텍스트를 지나갑니다. 반면 이 파이프라인에서는 Claude/Codex가 PDF 본문을 직접 읽지 않습니다. Drive URL 또는 파일 ID만 NotebookLM에 넘기고, NotebookLM이 내부에서 문서를 처리합니다. Codex는 NotebookLM의 분석 결과, 보통 수백에서 수천 토큰 정도만 받아서 노트를 만듭니다.

핵심은 단순합니다.

- PDF 원문: NotebookLM이 읽음
- 질문과 결과 구조화: Codex가 담당
- 최종 산출물: Obsidian에서 바로 쓸 수 있는 Markdown 노트
- 토큰 전략: 원문 전체가 아니라 분석 결과만 컨텍스트에 진입

## 대상 사용자

이 프로젝트는 다음과 같은 사람에게 특히 잘 맞습니다.

- 바이브 코딩으로 리서치, 문서 분석, 지식 정리를 자동화하고 싶은 사람
- 긴 PDF를 AI에게 자주 읽히지만 토큰 비용과 컨텍스트 오염이 부담스러운 사람
- Google Drive, NotebookLM, Obsidian을 이미 업무 흐름에 쓰는 사람
- "대충 요약"이 아니라 나중에 다시 찾을 수 있는 개인 Wiki 노트를 만들고 싶은 사람
- Codex/Claude Code 같은 에이전트형 도구를 문서 처리 파이프라인의 조립자로 쓰고 싶은 사람

## 아키텍처

```text
Google Drive PDF
  |
  | source_add(drive_url)
  | - Codex는 URL/ID만 전달
  | - PDF 본문은 Codex 컨텍스트를 통과하지 않음
  v
NotebookLM
  |
  | notebook_query(...)
  | - 핵심 개념
  | - 핵심 주장
  | - 주요 수치
  | - 관련 주제
  | - 실무 시사점
  v
Codex / Claude Code
  |
  | Markdown 구조화
  | Obsidian wikilink 보강
  v
~/vault/00_Wiki/AI_Generated/{title}.md
```

## 토큰 절감 원리

이 파이프라인의 핵심 설계 원칙은 토큰 외주화입니다.

| 방식 | Claude/Codex 컨텍스트에 들어오는 것 | 문제 |
| --- | --- | --- |
| PDF 직접 로드 | PDF 전체 텍스트 | 긴 문서일수록 토큰 급증, 컨텍스트 오염 |
| NotebookLM 경유 | Drive URL + 분석 결과 텍스트 | 원문 독해 비용을 NotebookLM 쪽으로 이동 |

실제 체감은 문서 길이가 길수록 커집니다.

- 짧은 문서: 차이가 작을 수 있음
- 50~100페이지 PDF: 수만 토큰 절감 가능
- 여러 PDF 반복 처리: 컨텍스트 관리 난이도와 비용이 크게 줄어듦

이 방식은 "모든 것을 하나의 LLM 컨텍스트에 넣는" 접근이 아니라, 각 도구가 잘하는 일을 나눠 맡기는 방식입니다.

## 현재 프로젝트 구성

```text
.
├── CLAUDE.md
├── CONTEXT.md
├── README.md
└── docs/
    └── adr/
        └── 0001-notebooklm-mcp-approach.md
```

- `CLAUDE.md`: 프로젝트 운영 컨텍스트와 금지 패턴
- `CONTEXT.md`: 도메인 사전, 핵심 용어, MCP 역할 정의
- `docs/adr/0001-notebooklm-mcp-approach.md`: NotebookLM MCP 방식을 채택한 의사결정 기록
- `README.md`: 설치, 사용법, 운영 가이드

## 전제 조건

다음 도구가 필요합니다.

- Claude Code 또는 Codex 계열 에이전트 환경
- Google Drive 접근 권한
- NotebookLM 계정
- Obsidian Vault
- `uv`
- `notebooklm-mcp-cli`

권장 출력 위치는 다음과 같습니다.

```text
~/vault/00_Wiki/AI_Generated/
```

## 설치

`notebooklm-mcp-cli`를 설치합니다.

```bash
uv tool install notebooklm-mcp-cli
```

NotebookLM에 로그인합니다.

```bash
nlm login
```

Claude Code에 MCP 서버를 등록합니다.

```bash
nlm setup add claude-code
```

설치 후 Claude Code 또는 Codex 세션을 재시작해 MCP 도구가 노출되는지 확인합니다.

## 인증 관리

NotebookLM MCP는 쿠키 기반 인증을 사용합니다. 보통 2~4주마다 인증이 만료될 수 있습니다.

인증 오류가 나면 다음 명령을 다시 실행합니다.

```bash
nlm login
```

Free tier에서는 NotebookLM 쿼리 수에 제한이 있을 수 있습니다. 대량 처리 중 실패하면 인증 문제인지, 일일 사용량 제한인지 먼저 구분해야 합니다.

## 기본 사용 흐름

1. Google Drive에서 PDF 파일 URL 또는 파일 ID를 준비합니다.
2. Codex가 NotebookLM 노트북을 생성합니다.
3. Drive PDF를 NotebookLM source로 추가합니다.
4. NotebookLM이 PDF를 처리할 때까지 기다립니다.
5. Codex가 NotebookLM에 분석 프롬프트를 보냅니다.
6. NotebookLM의 답변을 Markdown 노트로 변환합니다.
7. 기존 `00_Wiki` 문서와 연결되는 `[[wikilink]]`를 보강합니다.
8. `~/vault/00_Wiki/AI_Generated/`에 저장합니다.

## 권장 분석 프롬프트

NotebookLM에는 원문 전체를 재출력하게 하지 말고, 구조화된 분석을 요청합니다.

```text
다음 형식으로 이 문서를 분석해줘:

## 핵심 개념
- 문서에서 정의하는 주요 개념과 용어 (3~7개)

## 핵심 주장 / 요점
- 문서의 핵심 내용과 결론 (5~10개 bullet)

## 주요 수치 / 기준
- 언급된 구체적인 수치, 비율, 기준 (있는 경우)

## 관련 주제
- 이 문서와 연결되는 개념, 법령, 기준서 목록 (Obsidian wikilink 형식으로)
  예: [[K-IFRS 1109]], [[금융상품 분류]], [[상각후원가]]

## 실무 시사점
- 감사 또는 업무에서 이 문서를 활용할 때 주의할 점
```

## 출력 노트 형식

생성되는 노트는 다음 구조를 따릅니다.

```markdown
---
source: notebooklm
drive_url: {drive_url}
created: {YYYY-MM-DD}
tags: [ai-generated, pdf-analysis]
---

# {wiki_title}

> AI 분석 요약 (원본: Google Drive PDF)
> 생성: {YYYY-MM-DD} | 도구: NotebookLM -> Codex

{NotebookLM analysis}

---
*이 노트는 pdf-to-wiki 워크플로로 자동 생성됨. 원본 PDF: [{file_name}]({drive_url})*
```

## 금지 패턴

이 프로젝트에서 가장 중요한 규칙은 PDF 본문을 Claude/Codex 컨텍스트로 직접 끌어오지 않는 것입니다.

사용하지 말아야 할 방식:

- Drive MCP로 PDF 본문 전체 다운로드
- 로컬에서 PDF 텍스트 추출 후 프롬프트에 붙여넣기
- OCR 결과 전체를 모델 컨텍스트에 삽입
- 서로 무관한 여러 PDF를 하나의 NotebookLM 노트북에 섞기

권장 방식:

- Drive MCP는 파일명, MIME type, URL 확인에만 사용
- PDF 1개당 NotebookLM 노트북 1개 사용
- NotebookLM source에는 Drive URL 또는 파일 ID만 전달
- Codex는 NotebookLM 답변을 구조화하고 Obsidian 노트로 저장

## 좋은 사용 사례

### 기준서와 규정 정리

K-IFRS, 감사기준, 내부회계관리제도 문서처럼 길고 반복적으로 참조되는 PDF를 Wiki 노트로 바꾸기에 적합합니다.

### 리서치 PDF 축약

논문, 리포트, 산업 분석 자료를 빠르게 핵심 개념과 실무 시사점 중심으로 정리할 수 있습니다.

### 프로젝트 지식 베이스 구축

프로젝트마다 흩어진 PDF를 NotebookLM으로 읽히고, 결과를 Obsidian의 연결형 지식 베이스로 축적할 수 있습니다.

### 바이브 코딩용 맥락 재사용

한 번 정리한 노트는 이후 코딩 세션에서 짧고 안정적인 맥락으로 재사용할 수 있습니다. 매번 PDF 전체를 다시 넣지 않아도 됩니다.

## 실패 대응

### NotebookLM 인증 오류

```bash
nlm login
```

로그인 후 세션을 재시작합니다.

### source 처리 지연

NotebookLM이 Drive PDF를 처리하는 데 시간이 걸릴 수 있습니다. 1분 정도 기다린 뒤 source 상태를 다시 확인합니다.

### Drive 접근 오류

PDF 공유 권한을 확인합니다. NotebookLM이 접근할 수 없는 파일이면 source 추가가 실패합니다.

### 쿼리 한도 초과

Free tier 제한일 수 있습니다. 다음 날 다시 시도하거나 처리량을 줄입니다.

### 답변이 너무 일반적임

프롬프트를 더 구체화합니다. 예를 들어 "감사 실무자가 사용할 수 있게", "K-IFRS 관점에서", "내부통제 설계 관점에서"처럼 사용 맥락을 명시합니다.

## 설계 결정

NotebookLM MCP 방식을 채택한 이유는 `docs/adr/0001-notebooklm-mcp-approach.md`에 정리되어 있습니다.

핵심 판단은 다음과 같습니다.

- Gemini API는 공식적이고 안정적이지만 별도 API 키와 구현이 필요합니다.
- NotebookLM MCP는 비공식 내부 API 기반이라 깨질 수 있지만, 현재 워크플로에서는 설정이 간단하고 NotebookLM의 문서 처리 경험을 그대로 활용할 수 있습니다.
- 이 프로젝트는 운영 시스템이라기보다 개인 지식 관리와 바이브 코딩 생산성을 높이는 파이프라인이므로, 현재는 NotebookLM MCP의 실용성이 더 큽니다.

## 로드맵

- `/pdf-to-wiki` 슬래시 커맨드 문서화
- 여러 PDF 일괄 처리 플로우 추가
- 생성 노트의 wikilink 후보 자동 점검
- NotebookLM 노트북 재사용 정책 정리
- 실패 케이스별 체크리스트 보강
- 샘플 입력/출력 노트 추가

## 한 줄 요약

긴 PDF는 NotebookLM이 읽고, Codex는 결과만 받아 Wiki로 정리합니다. 토큰을 아끼면서도 바이브 코딩 세션에 재사용 가능한 지식 베이스를 만드는 파이프라인입니다.
