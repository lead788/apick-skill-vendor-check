# apick-skill-vendor-check

사업자번호 하나로 사업자 상태·제재 이력·통신판매업 신고를 한 번에 확인해 거래 전 점검표를 만듭니다.

[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) ![node](https://img.shields.io/badge/node-18%2B-339933) [![APICK](https://img.shields.io/badge/API-apick.app-0a7cff)](https://apick.app)

AI 자동화 스킬 · [에이픽(APICK)](https://apick.app) REST API 를 API 키로 호출하는 Node.js 명령줄 도구입니다.

## 하는 일

- 사업자 상태·과세유형 조회
- 입찰·거래 제재 이력 확인
- 통신판매업 신고 정상영업 여부

## 설치

```bash
git clone https://github.com/lead788/apick-skill-vendor-check.git
cd apick-skill-vendor-check
cp .env.example .env   # APICK_API_KEY 를 채웁니다
node bin/skill-vendor-check.mjs --help
```

Node.js 18 이상이면 됩니다. 별도 패키지 설치(`npm install`)가 필요 없습니다.

API 키는 [apick.app](https://apick.app) 가입 후 마이페이지에서 발급합니다. 키는 환경변수 `APICK_API_KEY`(또는 현재 폴더의 `.env`)로만 받으며, 명령줄 인자로는 받지 않습니다.

## 사용법

```bash
node bin/skill-vendor-check.mjs examples/sample.csv --out result.csv
```

**입력** — CSV 파일(헤더 행 필요) 또는 값을 직접 넘깁니다. 읽는 열 이름은 `사업자번호` (대체 이름: `biz_no`)이며, `--col` 로 바꿀 수 있습니다. 한 줄에 값 하나인 텍스트 파일도 읽습니다.

**옵션**

| 옵션 | 설명 | 기본값 |
| --- | --- | --- |
| `--out <파일>` | 결과 저장. 확장자(csv·json·md·html)로 형식 결정 | 표준 출력 |
| `--format <형식>` | csv · json · md · html | `md` |
| `--dry-run` | 호출하지 않고 요청 계획만 출력 | - |
| `--yes` | 10회 초과 호출 확인 | - |
| `--limit <N>` | 앞의 N건만 처리 | 전체 |
| `--delay <ms>` | 호출 사이 대기 | `0` |

## 결과 예시

아래는 모의 응답으로 만든 예시입니다(값은 가상입니다).

| 입력값 | 상호 | 사업자 상태 | 과세유형 | 제재 상태 | 제재 건수 | 통신판매 신고 수 | 플래그 | 처리상태 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 123-45-67890 | 주식회사 예시 | 계속사업자 | 부가가치세 일반과세자 | no_active_sanctions | 0 | 2 |  | 완료 |

결과 열: `입력값`, `상호`, `사업자 상태`, `과세유형`, `제재 상태`, `제재 건수`, `통신판매 신고 수`, `플래그`, `처리상태`

플래그 규칙: `사업자 상태 확인 필요`, `제재 이력 있음`

## Claude 스킬로 쓰기

이 저장소의 `skill/SKILL.md` 는 Claude(Claude Code·Claude 앱)용 스킬 정의입니다. `skill` 폴더를 `~/.claude/skills/skill-vendor-check` 에 복사하고, 같은 환경에 `APICK_API_KEY` 를 설정하면 Claude 가 요청에 맞춰 이 도구를 실행하고 결과를 요약합니다. 상시 연동은 [apick-mcp](https://www.npmjs.com/package/apick-mcp) 서버와 함께 쓰면 더 편합니다.

## 호출하는 API

`POST /rest/biz_detail`, `POST /rest/debarred_company`, `POST /rest/ecommerce_registration`

호출마다 에이픽 포인트가 차감될 수 있습니다. 실제 사용량은 응답의 사용 포인트(요약 줄에 표시)로 확인하세요. 10회를 넘는 호출은 `--yes` 없이는 실행되지 않으므로, 먼저 `--dry-run` 으로 호출 횟수를 확인하세요. 요청 제한(429)·일시 점검(503) 응답만 자동으로 다시 시도하며, 그 외 실패는 다시 시도하지 않습니다(중복 과금 방지).

## 테스트

```bash
node --test
```

시험은 모의 응답만 사용하므로 API 키·네트워크·포인트가 필요 없습니다.

## 보안

- API 키를 코드·명령줄·로그에 남기지 마세요. `.env` 는 `.gitignore` 에 포함되어 있습니다.
- CSV 로 저장할 때 `=`, `+`, `-`, `@` 로 시작하는 값은 스프레드시트 수식 주입을 막기 위해 앞에 작은따옴표를 붙입니다.
- 개인정보가 담긴 입력·결과 파일은 보관 기간과 접근 권한을 직접 관리하세요.

## 문의

[apick.app](https://apick.app) 또는 helloworld@codeline.kr

## 라이선스

[MIT](LICENSE)
