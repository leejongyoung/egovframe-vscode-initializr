# VS Code Initializr · 구 포크 기록

2026-12-27 UTC 기준 · `leejongyoung/egovframe-vscode-initializr-legacy` (GitHub ID 1405033185)

이슈 15건 · 병합된 PR 9건 · 댓글 21건. 번호와 상태는 이전 저장소 기준입니다. 표에서 각 기록의 본문과 댓글을 볼 수 있습니다. 본문 속 과거 URL과 이슈 번호는 원문 그대로이며, 현재 공식 포크의 같은 번호와는 다릅니다.

[설계 초안](issues/9.md#comment-6441801866) · [현행 설계 논의](https://github.com/leejongyoung/egovframe-vscode-initializr/issues/3) · [당시 소스](https://github.com/leejongyoung/egovframe-vscode-initializr/tree/legacy) · [보관 태그](https://github.com/leejongyoung/egovframe-vscode-initializr/tags)

## 이슈

| 번호 | 제목 | 상태 | 댓글 |
|---|---|---|---:|
| [#1](issues/1.md) | fork 협업 기반: work 검증·main 미러·제출 절차 | 종료 | 1 |
| [#2](issues/2.md) | 운영 의존성 npm audit 경고 조사 | 종료 | 3 |
| [#4](issues/4.md) | [upstream][infra] 지원할 최소 VS Code 버전 정책 결정 (현재 engines.vscode ^1.84.0) | 종료 | 1 |
| [#5](issues/5.md) | [upstream][infra] 루트 의존성 갱신: 운영 패치 3건 먼저, 메이저 점프는 호환성 검증 후 | 종료 | 2 |
| [#6](issues/6.md) | [upstream][webview] webview-ui 의존성 정리·갱신: 미사용 package.json 제거(운영 audit 12→2 시험), 메이저 점프는 검증 후 | 종료 | 2 |
| [#7](issues/7.md) | [upstream][codegen] DDL 타입 매핑 누락: UUID·JSON·JSONB·TIMESTAMPTZ·INT4 등이 java.lang.Object로 생성 | 종료 | 1 |
| [#8](issues/8.md) | [업스트림 추적][프로젝트 생성] 공통컴포넌트 선택 설치 및 머신리더블 카탈로그: 이슈 #32 후속 | 종료 | 1 |
| [#9](issues/9.md) | [upstream][scaffolding] 공통컴포넌트 선택 설치: upstream 이슈 32 후속 설계 검토 | 열림 | 3 |
| [#10](issues/10.md) | [업스트림 추적][보안] 경로 조작·XSS·템플릿 주입 회귀 테스트 보강 (upstream PR 31, 30, 37, 39, 25 후속) — 근거 부족으로 닫음 | 종료 | 1 |
| [#11](issues/11.md) | [upstream][templates] Thymeleaf·JSP 템플릿 렌더링 테스트 부재 (v5.0.7 수정 3건 회귀 방지) | 종료 | 1 |
| [#12](issues/12.md) | [roadmap] 업스트림 이슈·PR 분석 기반 개선 계획 (2026-10-25) | 종료 | 1 |
| [#13](issues/13.md) | [config] Property Value 숫자 전용 검사가 문자열 속성과 External File 전환을 차단 | 종료 | 1 |
| [#21](issues/21.md) | [infra] 포크 이슈에서 업스트림 PR 상태 자동 수집 | 종료 | 0 |
| [#22](issues/22.md) | [관제] egovframe-vscode-initializr 업스트림 PR 현황 | 종료 | 1 |
| [#24](issues/24.md) | [infra] 재공개된 공식 VS Code 저장소로 포크 기준 이전 | 종료 | 0 |

## PR

| 번호 | 제목 | 상태 | 댓글 |
|---|---|---|---:|
| [#3](pulls/3.md) | chore: fork 협업 기반과 main 미러 자동화 구축 | 병합 | 0 |
| [#14](pulls/14.md) | fix: property 설정에서 문자열 값 허용 | 병합 | 0 |
| [#15](pulls/15.md) | chore: upstream main 동기화를 work에 반영 | 병합 | 0 |
| [#16](pulls/16.md) | chore: upstream main 동기화를 work에 반영 | 병합 | 1 |
| [#17](pulls/17.md) | fix: 루트 운영 의존성 보안 수정 버전 반영 | 병합 | 0 |
| [#18](pulls/18.md) | fix: webview 미사용 의존성 4건 제거 | 병합 | 0 |
| [#19](pulls/19.md) | test: JSP·Thymeleaf 렌더링 회귀 테스트 추가 | 병합 | 0 |
| [#20](pulls/20.md) | fix: PostgreSQL DDL 타입 매핑과 CHARACTER VARYING 파싱 보완 | 병합 | 0 |
| [#23](pulls/23.md) | ci: 포크 이슈에 업스트림 PR 관제 자동화 적용 | 병합 | 1 |

## 원본 데이터

[이슈와 PR](data/issues.json) · [댓글](data/comments.json) · [타임라인](data/issues) · [PR별 상세 내역과 diff](data/pulls) · [이벤트](data/events.json) · [SHA-256](SHA256SUMS)

[Git 번들](data/history.bundle)은 기존 브랜치 7개, 태그 11개와 PR 9건의 제출 시점 브랜치(`pull/<번호>`)를 포함합니다. Git LFS 실파일은 번들에 포함되지 않으며 [현행 포크](https://github.com/leejongyoung/egovframe-vscode-initializr)의 LFS에서 가져올 수 있습니다.
