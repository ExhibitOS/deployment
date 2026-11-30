# ExhibitOS deployment

Deployment adapters. OCI/compose, Generic SSH, DNS/TLS, OpenTofu와 provider adapter의 plan/apply/status/rollback을 담당한다.

## 현재 상태

읽기 전용 Compose 컨테이너 진단 도구를 구현했습니다. Node24.21.0에서
`npm test`로 경계 검사를 실행합니다. 외부 package와 설치 단계는 없습니다.
명시적으로 요청하면 확인된 로컬 Docker 연결과 관찰한 localhost 포트에서 Platform HTTP readiness를 확인합니다. 원격 Docker 연결의 HTTP 검사는 거부합니다.
로컬 self-host 설치와 변경은 기존 Manager에 위임하는 소스 어댑터를 제공합니다. Generic SSH의 plan/install/start/stop/restart/retry/status/logs 진입점과 수동 DNS·HTTPS readiness 관찰도 소스로 구현했습니다. SSH 실행에는 준비된 Linux bundle·이미지·비공개 runtime 설정이 필요합니다. 실제 원격 배포·DNS/TLS·방화벽·중단 복구 검증은 미실행이며 rollback은 기존 signed Manager 원래 백업 전체 복원·health·activation·선택 확인 계약에 연결하며 실제 SSH 복구 검증은 미실행입니다. [사용 조건과 검증 한계](docs/generic-ssh.md)를 확인하세요. 소스 검사 통과는 전체 T10-01/T10-02 또는 운영 배포 완료를 뜻하지 않습니다.

```sh
node bin/diagnose.mjs --project exhibitos-example --services platform,database
```

`--services`에는 필요한 서비스 전부를 명시합니다. 실제 사용 중인 Compose
project 이름을 사용하며 예제 project는 설치 대상이 아닙니다.
[진단 결과와 한계](docs/diagnostics.md)를 읽어 실행 도구·누락·건강 상태를 구분하세요.

## 운영자가 시작할 곳

[배포 준비 확인](docs/preflight.md)에서 현재 실행 가능한 공개 OED 형식 검사와
환경·비용·복원 확인 항목을 읽습니다. [확인 기록 양식](docs/preflight-record-template.md)에
증거와 미확인 항목을 분리하여 남깁니다. 이 문서의 준비 확인은 서버 배포를 실행하지 않습니다.

## 책임과 계약

spec의 OED와 공개 platform OCI image를 사용하고 manager가 adapter를 호출한다.

이 저장소는 초기 문서에서 비공개인 공개 후보로 계획되었으며 현재 GitHub에서는 공개 저장소입니다. operations 및 Capture 저장소는 빌드·설치·CI 의존성이 될 수 없다. private submodule, private package와 secret을 필수 조건으로 추가하지 않는다. 공개 전환·라이선스 적용은 별도 기록과 검토 후 수행한다.

## 구현 순서

T10-01 → T10-02 → T10-03은 과거 작업 순서입니다. 현재 작업은 배정된 이슈와 승인된 담당자 인계를 따릅니다.

기존 T00-02 준비 계획과 별개로 현재 명령은 아래에 기록합니다. 각 작업에는 해당 코드·오류 검사·사용법과 검증 증거를 함께 작성합니다. 관련 변경은 secret-free dry-run/plan, 건강 상태 검사, 재실행, 실패한 migration과 rollback, provider 없이 Generic SSH 흐름을 검증합니다.

진단 검사: `npm test`. 문서 검사는 `git diff --check`를 사용합니다. 진단은 Docker CLI 읽기 명령만 실행하며 제품 설치·업데이트 또는 credential 조회는 수행하지 않습니다.

## 기여와 보안 보고

작업 전 [AGENTS.md](AGENTS.md)를 읽고 `codex/<작업명>` 브랜치와 PR로 변경한다. 일반 문제는 이 저장소의 Issue/PR에서 다룬다. 취약점·토큰·비공개 작품을 일반 Issue에 게시하지 않는다. GitHub private vulnerability reporting이 활성화돼 있으면 사용하고, 없으면 조직 관리자에게 비공개 보고한다. 아직 전용 보안 연락처나 security reporting 기능이 설정됐다고 가정하지 않는다.

기획·상태 조정 자료는 접근 권한이 있는 에이전트가 operations에서 확인한다. 제품의 빌드와 배포는 이 운영 문서 없이 실행할 수 있어야 한다.

## 라이선스

프로젝트가 소유하는 코드·설정·스크립트와 문서는 [Apache-2.0](LICENSE)으로 제공합니다.
외부 코드·package·폰트·이미지·작품과 함께 배포하는 platform은 각각 원래 조건을 유지합니다.
원본 LICENSE와 관련 copyright·NOTICE를 보존하고 수정 파일에는 변경 고지를 남깁니다.
이 라이선스는 상표 허락이나 사용자 작품의 display/export 권한을 부여하지 않습니다.
진단 코드에는 외부 dependency가 없습니다. OpenTofu AWS reference와 provider plan/apply/status/destroy interface를 구현했으며 actual cloud apply·cleanup은 초기 0 KRW 비용 통제/isolated account 검증 전 차단됩니다. 기존 Manager·준비된 배포 image를 사용할 때도 출처와 재배포 조건을 유지합니다.

Generic SSH source entry point and its current qualification limits are documented in [docs/generic-ssh.md](docs/generic-ssh.md).

[OpenTofu pinned reference, secret-free dry-run and cloud mutation limits](docs/providers.md). Mock conformance uses `node --test tests/provider-adapter.test.mjs`; passing mocks does not establish a real cloud deployment.
