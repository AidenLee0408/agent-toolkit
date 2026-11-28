---
type: skills
status: active
owner: Founder
last_reviewed: 2026-11-28
---

# Skills

플러그인 전체가 아닌 개별 스킬의 출처·설치 위치·담당 작업·의존성을 기록한다. 아래 일곱 스킬은 사용자 승인으로 파일을 설치했으며 **시험 사용** 상태다. 원문과 필요한 참고 파일을 확인했지만 실제 작업 효과는 검증하지 않았다. 개인 스킬 연결과 고정 커밋의 원문 일치, 필요한 참고 파일 읽기를 확인했다. 2026-11-28 Codex 스킬 목록에서 일곱 스킬의 인식을 확인했다. 실제 호출과 결과물 품질은 미검증이다. 파일 설치와 외부 연결·실행 성공은 구분한다.

Claude Code 플러그인 목록과 개수는 [Plugins](Plugins.md), 작업별 선택은 [Plugin Playbook](Plugin%20Playbook.md)에 있다. 이 문서의 독립 스킬을 기존 플러그인 수나 구성 요소 수에 더하지 않는다.

개인 계정의 `~/.agents/skills/`에 공통으로 연결하므로 저장소마다 다시 설치할 필요가 없다. 원본과 지원 자료는 `~/.codex/skill-sources/<저장소>/<커밋>/`에 보관하며, 아래 표의 담당 전문가는 작업에 맞게 필요한 스킬을 선택한다.

## 담당 작업과 선택 기준

| 스킬 | 담당 전문가와 작업 | 기존 스킬과 겹치는 부분 | 상태 |
|---|---|---|---|
| `fixing-motion-performance` | UI 성능 실무 전문가가 애니메이션 끊김, 레이아웃 측정·변경 반복, 스크롤 모션과 blur 비용을 검토하고 수정한다 | `impeccable`, `ui-ux-pro-max`의 모션·성능 검토와 일부 겹친다. 전반적 디자인 대신 모션 성능 문제가 분명할 때 고른다 | 시험 사용. 실제 효과 미검증 |
| `web-quality-audit` | 웹 품질 실무 전문가가 성능·접근성·SEO·모범 사례를 실제 페이지 증거와 코드로 종합 점검한다 | `impeccable`의 UI·접근성 감사와 SEO 점검 스킬에 일부 겹친다. 여러 품질 영역을 함께 확인할 때 고른다 | 시험 사용. 실제 효과 미검증 |
| `stitch::generate-design` | UI 디자인 실무 전문가가 Stitch에서 화면 생성·수정·변형을 진행한다 | 기존 디자인 스킬은 방향·검토를 돕고, 이 스킬은 Stitch 생성 절차를 맡는다 | 파일을 설치했다. Stitch 연결·호출은 확인하지 않았다 |
| `stitch::extract-design-md` | 디자인 시스템 실무 전문가가 소스의 색·서체·간격·상태를 `.stitch/DESIGN.md`로 정리한다 | `impeccable`의 document와 겹친다. 실행할 수 없는 코드에서 시스템을 추출하거나 Stitch용 형식이 필요할 때 선택한다 | 파일 설치. 소스 읽기 모드는 외부 연결 불필요; 실제 작업 미시험 |
| `stitch::react-components` | 프런트엔드 실무 전문가가 Stitch 디자인을 Vite·React 컴포넌트로 변환하거나 동기화한다 | 일반 구현 스킬과 겹치지만 Stitch 조회·다운로드·토큰 추출 절차가 추가된다 | 파일 설치. MCP·다운로드·실행 미시험 |
| `taste-design` | UI 디자인 실무 전문가가 Stitch용 디자인 방향과 `DESIGN.md`를 작성한다 | 기존 `taste-skill:design-taste-frontend`, `impeccable`, `ui-ux-pro-max`와 크게 겹친다. 작업별로 하나를 선택한다 | 파일 설치. 실제 효과 미검증 |
| `modern-web-guidance` | 프런트엔드 실무 전문가가 구현 전에 최신 HTML·CSS·DOM 패턴과 대안을 검색한다 | 기존 UI 스킬의 접근성·성능 지침을 최신 웹 플랫폼 자료로 보충한다 | 파일 설치. CLI 실행·검색 미시험 |

같은 작업에 모든 스킬을 함께 적용하지 않는다. 주로 쓸 스킬 하나를 고르고 필요한 사전 조사·보조 스킬을 함께 쓴다. HTML·CSS·클라이언트 JavaScript 작업에 `modern-web-guidance`를 적용할 때는 구현 전에 관련 지침을 먼저 조회한다. 총괄 전문가가 사용자에게 스킬을 추천하고 사용 의사를 확인하는 원칙, 내부 작업의 자율 활용과 기존 승인 경계는 그대로 따른다.

## fixing-motion-performance

- 공식 원문: [ibelick/ui-skills의 스킬](https://github.com/ibelick/ui-skills/blob/49289efa4ce27c3c174f9c90731c6ce4013830eb/skills/fixing-motion-performance/SKILL.md)를 확인했다.
- 확인한 커밋: `49289efa4ce27c3c174f9c90731c6ce4013830eb`
- 개인 스킬 연결: `~/.agents/skills/fixing-motion-performance`
- 원본 보관 위치: `~/.codex/skill-sources/ui-skills/49289efa4ce27c3c174f9c90731c6ce4013830eb/skills/fixing-motion-performance/`
- 라이선스: MIT. 같은 커밋의 원문 `LICENSE`를 보관 위치의 저장소 루트에 함께 둔다.

스킬 원문만으로 구성되며 별도 참고 폴더나 실행 스크립트는 없다. 기존 애니메이션 기술 안에서 수정하며 라이브러리 교체를 자동으로 요구하지 않는다. 실제 성능이나 레이어 동작은 사용 가능한 브라우저 측정 도구로 확인해야 하고, 이번 설치에서 성능을 측정한 것은 아니다.

## web-quality-audit

- 공식 원문: [addyosmani/web-quality-skills의 스킬](https://github.com/addyosmani/web-quality-skills/blob/afa8da942115f2961fdbfa80807ea0b232ff6c00/skills/web-quality-audit/SKILL.md)를 확인했다.
- 확인한 커밋: `afa8da942115f2961fdbfa80807ea0b232ff6c00`
- 개인 스킬 연결: `~/.agents/skills/web-quality-audit`
- 원본 보관 위치: `~/.codex/skill-sources/web-quality-skills/afa8da942115f2961fdbfa80807ea0b232ff6c00/skills/web-quality-audit/`
- 라이선스: MIT. 같은 커밋의 원문 `LICENSE`를 보관 위치의 저장소 루트에 함께 둔다.

이 스킬의 폴더만 복사하면 참고 파일이 끊긴다. 같은 저장소의 `skills/` 구조를 유지해 `performance`, `core-web-vitals`, `accessibility`, `seo`, `best-practices` 폴더와 각 참고 자료를 함께 보관한다. 특히 `../performance/references/MEASUREMENT.md`를 읽을 수 있어야 한다. 형제 다섯 스킬은 지원 자료로만 보관하며 개인 스킬 검색 경로에는 별도로 등록하지 않는다.

현재 사용할 수 있는 브라우저 도구를 우선하고, 없는 MCP나 패키지 설치를 감사의 선행 조건으로 삼지 않는다. 실측과 코드에서 추정한 문제를 구분한다. 포함된 `scripts/analyze.sh`는 로컬 HTML의 정적 검사 도구이며 `jq`가 필요하다. 렌더링된 페이지의 검증을 대신하지 않는다. 이번에는 스크립트 내용을 읽었고 실행하지 않았다. 새 MCP·패키지·외부 서비스는 설치하거나 연결하지 않았다.

## Google 스킬: 출처와 설치 위치

Stitch 네 스킬은 [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills/tree/c78718b7f0515a201daf495753bc31e096b4c463)의 커밋 `c78718b7f0515a201daf495753bc31e096b4c463`, Chrome 스킬은 [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src/tree/f5f5ea4e2fad1374b52fad2a70ef81ee0133b9c0)의 커밋 `f5f5ea4e2fad1374b52fad2a70ef81ee0133b9c0`을 보관한다. 두 저장소의 라이선스는 Apache-2.0이며 원문 LICENSE와 README를 함께 둔다. 확인일은 2026-11-28이다.

| 정확한 스킬명과 원문 | 개인 검색 위치 | 원본 보관 위치 |
|---|---|---|
| [`stitch::generate-design`](https://github.com/google-labs-code/stitch-skills/blob/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-design/skills/generate-design/SKILL.md) | `~/.agents/skills/generate-design` | `~/.codex/skill-sources/stitch-skills/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-design/skills/generate-design/` |
| [`stitch::extract-design-md`](https://github.com/google-labs-code/stitch-skills/blob/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-design/skills/extract-design-md/SKILL.md) | `~/.agents/skills/extract-design-md` | `~/.codex/skill-sources/stitch-skills/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-design/skills/extract-design-md/` |
| [`stitch::react-components`](https://github.com/google-labs-code/stitch-skills/blob/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-build/skills/react-components/SKILL.md) | `~/.agents/skills/react-components` | `~/.codex/skill-sources/stitch-skills/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-build/skills/react-components/` |
| [`taste-design`](https://github.com/google-labs-code/stitch-skills/blob/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-utilities/skills/taste-design/SKILL.md) | `~/.agents/skills/taste-design` | `~/.codex/skill-sources/stitch-skills/c78718b7f0515a201daf495753bc31e096b4c463/plugins/stitch-utilities/skills/taste-design/` |
| [`modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance-src/blob/f5f5ea4e2fad1374b52fad2a70ef81ee0133b9c0/guides/modern-web-guidance/SKILL.md) | `~/.agents/skills/modern-web-guidance` | `~/.codex/skill-sources/modern-web-guidance-src/f5f5ea4e2fad1374b52fad2a70ef81ee0133b9c0/guides/modern-web-guidance/` |

등록 폴더명과 원문 frontmatter의 이름을 구분한다. Stitch 세 스킬의 `stitch::` 이름은 원문대로 유지한다. 스킬 묶음 전체를 등록하지 않는다. `manage-design-system`, `extract-static-html`, `upload-to-stitch`는 같은 커밋의 지원 자료로만 보관하며 필요할 때 원본 경로에서 읽는다. 선택한 스킬의 references·examples·resources·scripts와 상대 경로를 보존한다.

### 모드별 사용 조건

- **화면 생성·수정·변형:** `stitch::generate-design`은 Stitch 로그인과 MCP 도구가 필요하다. 프로젝트 디자인 시스템이 없으면 지원 자료 `manage-design-system`의 절차가 먼저 필요하며, 이미지 입력은 `upload-to-stitch`에 의존한다. 프로젝트 생성·자료 업로드·서비스 사용은 설치 승인에 포함되지 않는다.
- **소스에서 디자인 추출:** `stitch::extract-design-md`는 소스 파일을 읽어 문서를 만드는 모드라 MCP·빌드·실행 의존성이 없다. URL 입력 모드는 Node.js·Puppeteer로 페이지를 렌더링하므로 별도 실행 조건을 확인한다. 필요한 패키지는 사용자 프로젝트에 자동 설치하지 않는다. Stitch로 반영하는 선택 단계만 MCP가 필요하다. 소스 추출 결과를 실제 렌더링 검증으로 표현하지 않는다.
- **React 변환·동기화:** `stitch::react-components`는 Stitch MCP 조회, 제공 fetch 스크립트로 HTML·스크린샷 다운로드, 스크린샷 확인을 요구한다. 로컬 export만 읽으면 원문 절차를 충족했다고 보고하지 않는다. Node.js 18 이상, 검증 도구의 `@swc/core` 의존성이 있다. 기존 파일 갱신 여부와 검증 스크립트·개발 서버·브라우저 시험은 원문의 동의 단계를 따른다. Vite·React 중심 규칙을 다른 스택의 자동 마이그레이션 근거로 쓰지 않는다.
- **Stitch용 디자인 방향:** `taste-design`의 문서 작성과 Stitch에서 적용하는 단계를 구분한다. 원문은 Stitch 접근을 전제로 하고 MCP 통합은 선택이다. 색·서체·비대칭·지속 모션에 강한 제약이 있으므로 브랜드와 접근성·모션 요구를 먼저 확인한다. 기존 taste 스킬과 이름이 다르며 함께 무조건 적용하지 않는다. 생성 프롬프트의 토큰은 `generate-design`의 프로젝트 디자인 시스템 규칙과 맞춘다.
- **최신 웹 플랫폼 지침을 찾을 때:** `modern-web-guidance`는 `npx` 또는 `pnpx`로 패키지를 가져와 검색·조회하는 실행형 스킬이다. 스킬 파일을 고정 커밋으로 보관해도 원문의 `@latest` CLI 버전까지 고정되는 것은 아니다. 네트워크·패키지 실행 승인을 확인하고 사용 시 실행 버전을 기록한다. 전체 `legacy-scan`은 포괄적 현대화 요청 때만 사용하며 백엔드·설정 파일 수정에는 적용하지 않는다. 이번에는 CLI를 실행하지 않았다.

Stitch 인증·MCP 연결·서비스 호출·프로젝트 업로드·화면 생성은 이번 설치에서 하지 않았다. 패키지와 후보 스크립트도 실행하지 않았다. 스킬 파일을 읽을 수 있는 상태가 곧 서비스 기능을 호출할 수 있는 상태는 아니다. 기존의 사용자 사용 의사 확인과 설치·연결·결제·외부 공개 승인 경계를 유지한다.

## 설치와 검증 범위

공식 `skill-installer` 도구로 각 저장소의 지정 커밋을 임시 폴더에 내려받았다. 필요한 형제 자료도 같은 커밋으로 받았으며, 보관할 전체 문서의 상대 참조가 빠지지 않는지 확인했다. 후보의 코드·훅·분석 스크립트는 실행하지 않았다.

확인한 것과 아직 확인하지 않은 것은 구분한다. 파일·라이선스·상대 참조를 읽을 수 있는 것과 실제 제품에서 효과가 좋은 것은 다르다. 2026-11-28 Codex가 일곱 스킬을 목록에서 인식하는 것을 확인했다. 목록 인식은 Stitch 연결·CLI 호출·실제 결과물 품질의 검증을 뜻하지 않는다. 사용 결과가 쌓이면 [Reports](../reports/) 또는 허브 작업 기록을 근거로 상태와 선택 기준을 갱신한다.
