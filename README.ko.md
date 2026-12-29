<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="cubrid-xref: CUBRID GitHub PR과 JIRA 이슈 양방향 조회 및 캐시 CLI">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

`cubrid-xref`는 CUBRID GitHub PR(`CUBRID/cubrid`, `CUBRID/cubrid-testcases-private-ex`, `CUBRID/cubrid-testcases-private`, `CUBRID/cubrid-testcases`)과 CUBRID JIRA 이슈(`CBRD-*`, `LETS-*`, `APIS-*` 등)를 양방향으로 조회하고 캐싱하는 CLI입니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="대상 파싱과 SQLite WAL 캐시 조회에서 병렬 GitHub/JIRA 요청, 번들 교차 캐싱, 출력 포맷팅, 오류 종료 코드로 이어지는 cubrid-xref 동작 흐름">
  </picture>
</p>

CLI는 PR URL, PR 번호, JIRA 키를 판별해 `--refresh`나 `--no-cache`가 없으면 먼저 로컬 SQLite WAL 캐시를 확인합니다. 캐시가 없으면 GitHub와 JIRA를 병렬로 조회해 엔진 PR과 `tc/pr-<N>` 테스트케이스 PR을 묶고, 단일 이슈 PR 항목을 교차 캐싱합니다. 조회 중 경고가 발생하면 불완전한 결과가 캐시에 고정되지 않도록 저장을 건너뛰며, 결과는 기본 텍스트, `--json`, `--plain` TSV로 출력하고 미발견·사용 오류·재시도·인증 실패에 따라 종료 코드를 구분합니다.

## 빠른 시작

Python 3.10+와 [uv](https://docs.astral.sh/uv/)가 필요합니다. `just`가 있으면 레시피로 실행할 수 있습니다.

```bash
just sync
cubrid-xref CBRD-28257
just --choose
```

`just sync`(별칭 `just install`)는 `uv tool install --reinstall .`로 CLI를 설치하고 `skills/cubrid-xref` 에이전트 스킬도 함께 설치합니다. GitHub에서 CLI만 바로 설치하려면 아래 명령을 실행합니다.

```bash
uv tool install git+https://github.com/vimkim/cubrid-xref
```

## 사용법과 캐시

PR과 JIRA 대상을 자동으로 구분합니다.

```bash
cubrid-xref https://github.com/CUBRID/cubrid/pull/8693
cubrid-xref 8693
cubrid-xref cubrid-testcases-private-ex#5098
cubrid-xref CBRD-28257
cubrid-xref https://jira.cubrid.org/browse/CBRD-28257
```

모드를 명시하거나 연결된 후속 이슈를 함께 조회합니다.

```bash
cubrid-xref pr 8693
cubrid-xref pr --repo CUBRID/cubrid-testcases 4400
cubrid-xref jira CBRD-26357 --follow-links
cubrid-xref jira 28257
```

캐시를 갱신하거나 관리합니다.

```bash
cubrid-xref --refresh CBRD-28257     # force live fetch and update cache
cubrid-xref --cache-only CBRD-28257  # read cached entry offline (even if expired)
cubrid-xref --no-cache 8693          # bypass cache read and write
cubrid-xref cache status             # show cache file location, size, and counts
cubrid-xref cache clear --expired    # remove expired entries
cubrid-xref cache clear              # remove all cached entries
```

조회 결과는 XDG SQLite 데이터베이스(WAL 모드)에 저장됩니다.

- 기본 경로: `${CUBRID_XREF_CACHE_DIR:-${XDG_CACHE_HOME:-$HOME/.cache}/cubrid-xref}/cache.sqlite3`
- 권한: 디렉터리 `0700`, 데이터베이스 파일 `0600` (비공개 TC PR 제목과 URL이 들어갈 수 있음)
- 기본 TTL: **24시간** (`--ttl HOURS` 또는 `CUBRID_XREF_CACHE_TTL_HOURS`로 변경)
- 교차 캐싱: JIRA 조회 시 번들 안의 단일 이슈 PR 항목도 함께 저장해 이후 `cubrid-xref <PR>` 호출이 바로 캐시를 읽습니다.

## 옵션과 인증

| 옵션 | 설명 |
|---|---|
| `--json` | 구조화된 JSON 출력 (`{"ok": true, "schema_version": 1, "data": ...}`, 오류는 stderr) |
| `--plain` | grep/awk로 다루기 쉬운 탭 구분 행 |
| `--no-color` | ANSI 색상 비활성화 |
| `-r`, `--refresh`, `-u`, `--update` | 라이브 조회를 강제하고 캐시를 갱신 |
| `--cache-only`, `--offline` | 네트워크 없이 캐시만 조회 |
| `--no-cache` | 캐시 읽기와 쓰기를 모두 건너뜀 |
| `--ttl HOURS` | 캐시 TTL(시간 단위, 기본값 `$CUBRID_XREF_CACHE_TTL_HOURS` 또는 `24`) |
| `--cache-dir PATH` | 캐시 디렉터리 재정의 |
| `--no-jira` | JIRA API 조회 생략 (GitHub만 조회) |
| `--include-mentions` | 본문이나 댓글에 이슈 키만 언급된 PR도 포함 |
| `--follow-links` | 연결된 이슈와 하위 작업 이슈의 PR도 함께 조회 |
| `--max-related N` | `--follow-links`로 조회할 관련 이슈 수 상한 (기본값 `10`) |
| `--repo OWNER/REPO` | PR 번호만 넘길 때 쓸 기본 저장소 (기본값 `CUBRID/cubrid`) |
| `--jira-server URL` | JIRA 서버 기본 URL (기본값 `$CUBRID_JIRA_SERVER` 또는 `https://jira.cubrid.org`) |
| `--timeout SECONDS` | HTTP 타임아웃(초 단위, 기본값 `15`) |

인증 방식:

- **GitHub**: `GH_TOKEN`, `GITHUB_TOKEN`, 또는 `gh auth token`을 사용합니다.
- **JIRA**: `CUBRID_JIRA_USER` + `CUBRID_JIRA_PASSWORD`, JIRA 호스트용 `~/.netrc`, 또는 익명 GET 폴백을 사용합니다.

## 종료 코드와 에이전트 스킬

| 코드 | 의미 |
|---|---|
| `0` | 성공 |
| `1` | 대상을 찾을 수 없음, 캐시 미스(`--cache-only`), 또는 도메인 실패 |
| `2` | 잘못된 CLI 사용법 또는 대상 문법 |
| `75` | 일시적 업스트림 또는 요청 제한 실패 (재시도 가능) |
| `78` | 인증 또는 설정 누락/오류 |

`just install-skills`(`just sync`에서 호출)는 `skills/cubrid-xref/SKILL.md`를 `~/.agents/skills/cubrid-xref`에 복사하고 `~/.claude/skills`, `~/.codex/skills`, `~/.gemini/config/skills`에 심볼릭 링크를 만듭니다.

## 개발과 라이선스

```bash
just check
just test
just install-editable
```

README 다이어그램 소스는 `assets/readme/source/how-it-works.json`이며, Archify로 `assets/readme/how-it-works-light.svg`와 `assets/readme/how-it-works-dark.svg`를 생성합니다.

라이선스: MIT (`pyproject.toml`에 선언됨. 저장소 루트에 별도 `LICENSE` 파일은 없습니다).
