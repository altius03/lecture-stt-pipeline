# 전사 후처리 생성기에 Claude CLI 채널 추가

## 배경
더 이상 Codex를 쓰지 않는다. 그런데 자동 교정·요약 생성기는 `codex_cli`만 지원해서, 후처리를 켜려면 Codex CLI와 ChatGPT 로그인이 반드시 있어야 했다. `transcript_delivery.enabled`는 학기·과목 폴더 분류도 함께 켜기 때문에 후처리 계층을 통째로 지우면 과목 분류까지 잃는다.

## 무엇을 할 것인가
- 생성기에 `claude_cli` 채널을 추가하고 `codex_cli`와 설정으로 고를 수 있게 한다.
- 기본값을 `claude_cli`로 바꿔 Codex가 없어도 후처리가 동작하게 한다.
- 완료 조건: Claude 채널은 Codex 실행 파일 없이 설정 검증과 교정·요약을 통과하고, Codex 채널은 기존 동작을 유지한다.

## 대안과 트레이드오프
- 후처리 계층 전체 삭제: 코드는 가장 많이 줄지만 과목 폴더 분류와 Obsidian 전달을 잃는다.
- Codex 코드 삭제 후 Claude로 교체: Codex로 돌아갈 길이 없어진다. 사용자는 두 채널 중 하나를 고르는 쪽을 원했다.
- 채널 추가(선택): 기존 큐·검증·전달 계약을 그대로 두고 생성 호출부만 나눈다.

## 결정 근거
교정·요약 계약(segment ID·개수·순서 유지, 요약 JSON 스키마, 파일 쓰기는 Python 부모가 담당)은 생성기와 무관하다. 그래서 `_run_generator_json`이 backend에 따라 `_run_codex_json` 또는 `_run_claude_json`을 부르게만 했다. Claude는 `claude -p --json-schema`의 `structured_output`으로 같은 스키마 결과를 돌려준다. 도구, MCP, 설정 파일, 슬래시 명령, 세션 저장은 모두 끈다. `ANTHROPIC_API_KEY`는 넘기지 않아 API 과금 대신 저장된 구독 로그인을 쓴다. 로그인 정보를 keychain에서 읽으려면 `USER`/`LOGNAME`이 필요해서 이 둘만 allowlist에 더했다. 이 값이 없으면 실제로 `Credit balance is too low` 오류가 났다.

## 작업 내용
- `downstream/postprocess.py`: `GENERATOR_BACKEND_CLAUDE`, `GeneratorSettings.claude_binary`와 `program`, `_run_claude_json`, `_run_generator_json`을 추가했다. 실행 파일 검증은 선택한 채널 것만 한다.
- `downstream/transcript_delivery.py`: backend 기본값을 `claude_cli`로 바꿨다. 채널별 실행 파일(`claude_binary`/`codex_binary`)과 기본 model(`sonnet`/`gpt-5.6-terra`)을 쓴다. provenance의 `generator_program`은 선택한 채널의 실행 파일이다. 실행 실패 오류 코드는 `CODEX_EXEC_FAILED`에서 `GENERATOR_EXEC_FAILED`로 바꿨다.
- `downstream/worker.py`, `config/config.example.yaml`: 기본 채널을 `claude_cli`로 바꿨다.
- 테스트: Claude 명령 플래그·환경 격리·오류 envelope·실행 파일 검증, 설정 로더 기본값 테스트를 추가했다. 기본 backend에 의존하던 `test_panel_recovery`는 `codex_cli`를 명시하도록 고쳤다.
- 문서: ARCHITECTURE, SYSTEM_HANDOFF, README의 Codex 전용 설명을 두 채널 기준으로 고쳤다.

## 결과
- `backend: claude_cli`(기본)이면 Codex 없이 교정·요약을 생성한다. `backend: codex_cli`는 기존과 같다.
- 채널을 바꾸기 전에 큐에 들어간 미완료 작업은 provenance 불일치로 `CONFLICT`가 된다.
- 운영 설정에 `backend`가 없으면 기본값이 Codex에서 Claude로 바뀐다. 지금 운영은 `transcript_delivery.enabled: false`라서 당장 영향은 없다.

## 확인 사항
- 로컬: `PYTHONPATH=src python -m unittest discover -s tests -p 'test_*.py'` → 916개 통과. `compileall` 통과. 운영 venv에 없는 `psutil`은 임시 경로에 설치해 실행했다.
- 로컬 실연동: `claude_cli` + `haiku`로 짧은 2-segment 전사에 `generate_correction`과 `generate_summary`를 직접 호출했다. 오탈자가 교정되고 7개 heading 요약이 생성됐다.
- GitHub CI: PR에서 확인한다.
- Mac mini 운영 확인: 수행하지 않았다. 운영 후처리가 꺼져 있다.

## 앞으로 할 일
- 운영에서 후처리를 켤 때 `config.yaml`에 `backend: claude_cli`와 `claude_binary` 절대경로(`~/.local/bin/claude`)를 지정하고, launchd 환경에서 keychain 로그인이 읽히는지 dry-run으로 확인한다.
