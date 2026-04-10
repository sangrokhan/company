# AI coding CLI 입출력 추상화 개발 Spec

이 문서는 지금까지 합의된 `AI coding CLI 입출력 추상화 설계`의 v1 개발 기준 spec이다.
이미 확정된 결정사항은 본문에 반영했고, 후속 검토 항목만 별도 체크리스트로 남긴다.

## 1. 목적

Claude Code, Codex CLI, Gemini CLI를 하나의 공통 인터페이스 아래에서 실행할 수 있는 runner 계층을 만든다.

이 계층의 목표는 다음과 같다.

- 도구별 실행 옵션 차이를 adapter로 감춘다.
- 상위 호출자는 공통 입력 스펙만 전달한다.
- 파일 기반 작업 지시를 공통 방식으로 취급한다.
- 결과를 `final-json` 형태로 일관되게 수집한다.
- 이후 오케스트레이션, 큐잉, 병렬 실행, 재시도 로직을 쉽게 얹을 수 있도록 한다.

## 2. 비목표

이번 spec 범위에서 아래는 우선 제외한다.

- GUI/TUI 기반 상호작용 지원
- 각 도구의 세션 히스토리 완전 통합
- 툴 내부 subagent 기능의 공통 추상화
- 웹 로그인, 인증 UI 자동화
- 결과 품질 평가 시스템
- 비용 최적화 정책 자동화

## 3. 핵심 설계 원칙

### 3.1 공통 입력은 파일 첨부가 아니라 프롬프트 합성으로 본다

상위 계층은 `personaFile`, `taskFile`, `contextFiles[]`를 입력으로 받되, 실제 CLI 전달 전에는 하나의 합성 프롬프트로 만든다.

### 3.2 공통 출력은 stdout 기준으로 본다

기본 출력 채널은 stdout으로 통일한다.
필요하면 wrapper 내부에서 파일 저장, 파싱, 후처리를 수행한다.

### 3.3 도구 차이는 adapter에 한정한다

아래 차이는 adapter 레이어에서만 처리한다.

- 명령어 이름
- cwd 지정 방식
- JSON 출력 옵션
- stdin 처리 방식
- stream-json 여부

### 3.4 병렬 실행은 런타임 격리로 해결한다

병렬 실행 시 각 run은 서로 다른 디렉터리 또는 worktree를 사용해야 한다.

## 4. 사용자 관점 요구사항

상위 호출자는 최소한 아래 정보만 주면 된다.

- 사용할 도구 종류
- 작업 디렉터리
- 페르소나 파일 경로
- 작업 내용 파일 경로
- 추가 컨텍스트 파일 목록
- 선택적 모델 지정
- 선택적 도구별 추가 인자

## 5. 기능 요구사항

### FR-1. 도구 선택

v1 시스템은 다음 도구를 지원해야 한다.

- Codex CLI
- Gemini CLI

Claude Code는 분석 대상에는 포함하지만, 구현 범위에서는 제외한다.

### FR-2. 작업 디렉터리 지정

시스템은 실행별로 cwd를 지정할 수 있어야 한다.

### FR-3. headless 모델 지정

시스템은 headless 실행 시 모델을 명시적으로 지정할 수 있어야 한다.

- `model?: string`
- 지정하지 않으면 각 도구의 기본 모델 또는 profile/config 값을 사용
- 지정하면 adapter가 해당 도구의 모델 지정 플래그로 매핑

### FR-4. 파일 기반 입력 스펙 지원

시스템은 아래 파일 입력을 받을 수 있어야 한다.

- `personaFile?: string`
- `taskFile: string`
- `contextFiles?: string[]`

### FR-5. 프롬프트 합성

시스템은 위 파일 내용을 읽어 하나의 표준 프롬프트 문자열로 합성해야 한다.

### FR-6. JSON 출력 표준

v1의 표준 출력은 `final-json`으로 고정한다.

- 상위 호출자는 도구별 스트림 형식을 직접 다루지 않는다.
- wrapper가 도구별 출력을 정규화해 최종 JSON 객체로 반환한다.
- `event-stream` 지원은 v2 이후 확장 항목으로 남긴다.

### FR-7. 실행 결과 수집

시스템은 아래 결과를 반환해야 한다.

- stdout
- stderr
- exitCode
- parsed output if available

### FR-8. 도구별 adapter 분리

각 도구별 명령 생성 로직은 독립 adapter로 분리되어야 한다.

### FR-9. 병렬 실행 대응 가능 구조

초기 구현에서 병렬 실행 자체를 꼭 제공하지 않더라도, 실행 단위가 독립적이라 이후 병렬 scheduler를 붙일 수 있어야 한다.

## 6. 비기능 요구사항

### NFR-1. 예측 가능성

같은 입력 파일과 같은 옵션이면 가능한 한 동일한 실행 계약을 제공해야 한다.

### NFR-2. 추적 가능성

최소한 아래 디버깅 정보가 남아야 한다.

- 어떤 도구를 사용했는지
- 어떤 cwd에서 실행했는지
- 어떤 입력 파일이 사용됐는지
- 어떤 최종 프롬프트가 생성됐는지
- 어떤 stdout/stderr가 반환됐는지

로그는 작업 단위(run/task) JSON 아티팩트로 저장하는 것을 기본 정책으로 한다.

### NFR-3. 확장 가능성

향후 추가 CLI 도구가 생겨도 adapter만 추가하면 붙일 수 있어야 한다.

### NFR-4. 안전성

병렬 실행 또는 반복 실행 시 작업 디렉터리 충돌을 피할 수 있어야 한다.

## 7. 제안 데이터 모델

```ts
export type ToolKind = 'codex' | 'gemini';

export interface PromptFiles {
  personaFile?: string;
  taskFile: string;
  contextFiles?: string[];
  extraInstructions?: string[];
}

export interface RunRequest {
  tool: ToolKind;
  cwd: string;
  promptFiles: PromptFiles;
  model?: string;
  extraArgs?: string[];
  timeoutMs?: number;
  runId?: string;
}

export interface RunArtifacts {
  runId: string;
  compositePrompt: string;
  stdout: string;
  stderr: string;
  exitCode: number;
  parsedOutput?: unknown;
  logFilePath?: string;
}
```

## 8. 제안 모듈 구조

v1에서는 parser를 별도 모듈로 분리하지 않고, runner 내부의 얇은 `normalizeFinalJson()` 유틸로 처리한다.
이 단계에서는 복잡한 파싱 계층보다, 최종 JSON 추출과 최소 검증만 있으면 충분하다.

```ts
/core
  prompt-builder.ts
  run-types.ts
/adapters
  codex-adapter.ts
  gemini-adapter.ts
/runtime
  exec-runner.ts
  final-json.ts
  workspace-isolation.ts
/index.ts
```

## 9. 제안 처리 흐름

1. `RunRequest` 수신
2. 입력 파일 존재 여부 검증
3. 파일 읽기
4. 합성 프롬프트 생성
5. tool adapter 선택
6. 실행 명령과 인자 생성
7. cwd에서 CLI 실행
8. stdout/stderr 수집
9. final-json 기준으로 파싱 및 정규화
10. `RunArtifacts` 반환

## 10. 표준 프롬프트 합성 포맷 초안

```text
[Persona]
...
[/Persona]

[Task]
...
[/Task]

[Context File: path/to/file]
...
[/Context File]

[Extra Instructions]
Return valid JSON only.
[/Extra Instructions]
```

## 11. 도구별 adapter 계약

### Codex adapter

역할:
- `codex exec` 기반 명령 생성
- JSONL 스트림과 최종 메시지 처리 기준 정의
- 모델 지정 옵션 매핑

예상 책임:
- `codex exec`
- `-C` cwd 적용
- `-m` 또는 동등한 model override 적용
- final-json 정규화를 위한 내부 출력 수집 방식 결정
- stdin 기반 prompt 전달

### Gemini adapter

역할:
- `gemini` headless 실행 명령 생성
- output format 옵션 매핑
- 모델 지정 옵션 매핑

예상 책임:
- `-p` 또는 stdin 기반 입력 처리
- `-m` 또는 `--model` 적용
- `--output-format` 적용
- v1에서는 `include-directories` 공통화 없이 동작

## 12. final-json 정규화 정책

v1은 `final-json`만 표준 지원한다.

별도 parser 계층은 두지 않고, runner 내부의 얇은 정규화 단계에서 아래만 수행한다.

- stdout에서 최종 JSON 블록 추출
- `JSON.parse` 수행
- 최소 schema 검증
- 공통 결과 객체로 감싸기

즉, 여기서 필요한 것은 범용 parser라기보다 `final-json` 정규화 유틸이다.

예상 반환 스키마:

```ts
interface FinalJsonResult {
  tool: ToolKind;
  success: boolean;
  response: unknown;
  rawText?: string;
  usage?: unknown;
}
```

`event-stream`은 향후 디버깅 또는 실시간 UI 요구가 생기면 별도 확장 스펙으로 추가한다.

## 13. 오류 처리 정책 초안

아래 오류를 구분한다.

- 입력 파일 없음
- CLI 바이너리 없음
- CLI 실행 실패
- 타임아웃
- stdout 파싱 실패
- 출력 형식 불일치

예상 오류 타입:

```ts
class InputFileError extends Error {}
class ToolNotFoundError extends Error {}
class ToolExecutionError extends Error {}
class OutputParseError extends Error {}
class TimeoutError extends Error {}
```

## 14. 병렬 실행 고려사항

병렬 실행 시 아래 전략을 기본 원칙으로 둔다.

- 각 실행은 별도 working directory 또는 worktree 사용
- runId 기준 임시 디렉터리 생성 가능
- stdout/stderr는 runId별 저장 가능
- 산출 파일 경로 충돌 방지

초기 구현은 단일 실행 API부터 시작하고, 이후 아래 형태로 확장 가능해야 한다.

```ts
async function runMany(requests: RunRequest[]): Promise<RunArtifacts[]>;
```

## 15. 확정 사항

이번 검토에서 아래처럼 결정한다.

- v1 구현 범위의 도구는 `codex`, `gemini`로 한정한다.
- Claude Code는 비교 분석 결과만 유지하고, adapter 구현은 후속 버전으로 미룬다.
- 입력은 `persona/task/context files`를 읽어 합성 프롬프트로 만든 뒤 stdin으로 전달한다.
- 출력 표준은 `final-json`으로 고정한다.
- parser는 별도 모듈로 분리하지 않고, runner 내부의 얇은 final-json 정규화 유틸로 처리한다.
- 로그는 작업 단위(run/task) JSON 파일로 저장한다.
- 도구별 고급 옵션은 공통 인터페이스에 최소한만 노출하고, 예외 상황은 `extraArgs`로 처리한다.
- `additionalDirectories`는 v1 공통 인터페이스에 넣지 않는다.
- 이미지 입력은 v1 범위에서 제외한다.
- 세션 재개 기능은 v1 범위에서 제외한다.
- v1은 단일 실행 컨셉 증명에 집중하고, 병렬 실행은 후속 확장으로 둔다.
- 구현 언어는 TypeScript를 사용한다.
- 테스트는 fixture 기반 테스트와 실제 CLI 연동 테스트까지 포함한다.

## 16. 권장 구현 순서

1. 타입 정의
2. prompt-builder 구현
3. codex adapter 구현
4. gemini adapter 구현
5. 단일 실행 runner 구현
6. final-json 정규화 유틸 구현
7. fixture 기반 테스트 작성
8. 실제 CLI 연동 테스트 작성
9. 병렬 실행 확장 검토

## 17. 남은 검토 체크리스트

현재 기준으로 v1 핵심 결정사항은 모두 확정되었다.

후속 검토 항목만 남긴다.

- [ ] 실제 CLI 출력 샘플을 기준으로 final-json 정규화 규칙을 보정할지 검토
- [ ] 병렬 실행 확장 시 worktree 전략과 임시 디렉터리 전략 중 기본값 선택
- [ ] Claude adapter를 후속 버전에 어떤 조건에서 다시 포함할지 검토

## 18. 현재 권장 결론

현재 확정된 v1 방향은 아래와 같다.

- 공통 입력은 파일 경로 집합으로 받는다.
- 내부에서는 합성 프롬프트로 변환한다.
- 실행은 `tool adapter + cwd` 구조로 분리한다.
- v1 도구 범위는 `codex`, `gemini`로 한정한다.
- 결과는 `final-json`으로 정규화하고, 로그는 작업 단위 JSON 파일로 남긴다.
- final-json 처리는 별도 parser 계층이 아니라 runner 내부 정규화 유틸로 처리한다.
- 도구별 고급 옵션은 최소 노출 원칙을 유지하고, 필요 시 `extraArgs`로 우회한다.
- `additionalDirectories`, 이미지 입력, 세션 재개는 v1 범위에서 제외한다.
- v1은 단일 실행 컨셉 증명과 실제 CLI 연동 테스트까지를 목표로 한다.
- 병렬성은 후속 단계에서 독립 작업 디렉터리 전략으로 확장한다.

이 문서는 현재까지 합의된 v1 구현 기준 문서다.
