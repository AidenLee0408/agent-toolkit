---
type: skills
status: active
owner: Founder
last_reviewed: 2026-11-29
---

# Skills

플러그인 전체가 아닌 개별 스킬의 출처·설치 위치·담당 작업·의존성을 기록한다. 기존 29개에 `logo-design`을 추가해 총 30개를 관리한다. 사용자 승인으로 파일을 설치했으며 **시험 사용** 상태다. 원문과 필요한 참고 파일을 확인했지만 실제 작업 효과는 검증하지 않았다. 개인 스킬 연결과 고정 커밋의 원문 일치, 필요한 참고 파일 읽기를 확인했다. 2026-11-29 기존 29개 중 `explain-interface`·`interface-review`를 제외한 27개는 Codex 스킬 목록에서 확인했다. 두 명시 요청 전용 스킬은 등록과 원문 읽기를 확인했지만 목록에서는 확인하지 못했다. 이번 `logo-design`은 파일 설치와 목록 발견을 별도로 확인한다. 실제 호출과 결과물 품질은 미검증이다. 파일 설치와 외부 연결·실행 성공은 구분한다.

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
| `refero-design` | 디자인 리서치 전문가가 레퍼런스를 조사하고 주요 특징·선택 근거를 정리한다. 방향을 정하거나 레퍼런스와 결과물을 비교할 때 고른다 | frontend-design·impeccable·ui-ux-pro-max와 범위가 겹친다. 조사 중심 작업에 선택한다 | 파일 설치·Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `emil-design-eng` | 디자인 엔지니어링 전문가가 버튼 반응·팝오버 기준점·툴팁 타이밍·전환을 다듬는다. 컴포넌트의 상호작용과 마감을 함께 검토할 때 고른다 | impeccable의 모션·마감과 겹친다. 끊김 측정은 fixing-motion-performance로 구분한다 | 파일 설치·Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `better-ui` | UI 구현 전문가가 표면의 모서리·그림자·아이콘·광학 정렬을 다듬는다. 상호작용은 정상인데 시각적 세부가 어긋날 때 고른다 | impeccable의 polish와 겹친다. 기존 토큰·라이브러리·밀도를 유지하는 좁은 마감에 선택한다 | 파일 설치·Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `better-typography` | 타이포그래피 전문가가 서체 로딩·위계·행간·줄바꿈·말줄임·숫자 정렬을 검토한다. 텍스트 때문에 읽기 흐름이나 레이아웃이 흐트러질 때 고른다 | ui-ux-pro-max·impeccable의 타이포그래피와 겹친다. 렌더링 세부 점검에 선택한다 | 파일 설치·Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `explain-interface` | 레퍼런스 분석 전문가가 URL·스크린샷의 화면이나 효과가 구현된 원리를 설명한다. 사용자가 특정 사이트나 효과의 구현 분석을 명시적으로 요청할 때 고른다 | extract-design-md는 시스템 문서 추출, 이 스킬은 구현 원리 설명이다. 품질 판정·자동 복제와 구분한다 | 등록·원문 읽기는 확인했다. 목록 발견·실제 효과는 미확인이다 |
| `prototype` | 프로토타입 전문가가 격리된 화면에 서로 다른 시안과 선택기를 만든다. 사용자가 여러 방향의 동작 시안을 비교하자고 명시적으로 요청할 때 고른다 | Stitch 변형 생성과 목적이 일부 겹치지만 프로젝트 맥락의 동작 구현을 비교한다. 대안 variant는 설치하지 않는다 | 파일 설치·Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `break-ui` | UI 품질 검증 전문가가 현실적인 극단 데이터로 넘침·누락·빈 상태를 시험한다. 데모 데이터에서는 보이지 않는 UI 예외를 찾을 때 고른다 | web-quality-audit·impeccable의 감사와 겹치지만 데이터 경계와 실제 표시 실패에 집중한다 | 파일 설치·Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `apple-design` | 디자인 엔지니어링 전문가가 드래그·스와이프·시트와 속도 전달·스프링·중단 가능한 모션을 구현·검토한다. 물리적으로 연결된 웹 인터랙션이 필요할 때 고른다 | emil-design-eng·impeccable과 겹친다. 제스처·물리 모션에 범위를 좁히며 성능 측정은 fixing-motion-performance로 구분한다 | 파일 설치와 Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `frontend-ui-engineering` | 프런트엔드 전문가가 제품 UI의 컴포넌트 구조·상태·반응형·접근성·마지막 검증을 맡는다. 화면을 실제 제품에 맞게 구현하거나 고칠 때 고른다 | frontend-design·ui-ux-pro-max·impeccable과 겹친다. 미감 방향보다 디자인 시스템을 따르는 구현·상태·검증에 선택한다 | 파일 설치와 Codex 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `web-design-guidelines` | UI 검토 전문가가 지정 파일을 Web Interface Guidelines와 대조한다. UI 코드의 규칙 준수 여부를 빠르게 확인할 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `better-interface` | 종합 UI 검토 전문가가 화면·흐름을 일곱 분야로 검토하고 한 보고서로 정리한다. 전체 화면이나 사용자 흐름의 문제를 우선순위로 정리할 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `interface-review` | 변경 UI 검토 전문가가 브랜치·PR·미커밋 변경이 만든 UI 문제와 회귀를 구분한다. 사용자가 변경 범위 검토를 명시적으로 요청할 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 등록·원문 읽기를 확인했다. 목록 발견과 효과는 미확인이다 |
| `better-colors` | 컬러 시스템 전문가가 팔레트·의미 토큰을 만들고 실제 대비를 측정한다. 색 체계를 만들거나 역할·대비 문제가 있을 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `better-layout` | 레이아웃 전문가가 그룹·정렬·간격·반응형을 설계하고 크기·번역·RTL에 견디는지 검토한다. 구조를 만들거나 겹침·잘림·읽기 순서를 고칠 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `accessibility` | 접근성 전문가가 WCAG 2.2 기준으로 감사하고 수정 후 같은 항목을 다시 검증한다. 실제 페이지의 접근성 트리·키보드·자동 감사 결과를 함께 확인할 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `better-accessibility` | 접근성 전문가가 이름·포커스·키보드·입력·모션·터치 대상을 검토하고 수정한다. 컴포넌트를 접근성 기준에 맞게 만들거나 세부 동작을 고칠 때 고른다 | 종합 감사와 분야별 진단을 목적에 맞게 나누며 같은 범위를 중복 적용하지 않는다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `build-design` | 디자인 구현 전문가가 Figma·시안 이미지를 기존 토큰과 컴포넌트로 구현한다. 승인된 디자인을 제품 코드로 옮길 때 고른다 | Stitch 변환은 Stitch 원격 절차, 이 스킬은 주어진 Figma·이미지와 기존 제품 코드의 일치를 다룬다. 새 미감 방향을 정하는 스킬과 구분한다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `animate` | 모션 구현 전문가가 목적·빈도에 맞는 도구·속성·곡선·시간을 정해 모션을 구현한다. 새 애니메이션을 만들거나 구체적인 동작을 추가할 때 고른다 | emil-design-eng·apple-design·impeccable과 모션 기준이 겹친다. 구체적인 새 모션 제작에 선택한다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `review-animations` | 모션 검토 전문가가 모션 코드의 목적·타이밍·중단 가능성·접근성과 정적 성능 위험을 검토한다. 사용자가 애니메이션 검토를 명시적으로 요청할 때 고른다 | better-interface의 종합 검토와 겹치지만 모션에 집중한다. fixing-motion-performance의 병목 진단·측정과 구분한다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `brainstorming` (jwynia/agent-skills) | 발상 지원 전문가가 막힌 발상을 풀거나 아이디어의 씨앗을 사용자와 함께 확장한다. 같은 방식의 아이디어만 반복되거나 기존 아이디어를 넓히고 싶을 때 고른다 | 발산·방법 선택·제품 탐색의 목적을 나누고 기존 superpowers·제품 기획 기능과 출처를 구분한다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `creative-ideation` | 창의 기획 전문가가 상황에 맞는 발상법을 골라 구체적 메커니즘과 다음 행동을 제안한다. 새 방향·뜻밖의 조합·분야별 아이디어가 필요할 때 고른다 | 발산·방법 선택·제품 탐색의 목적을 나누고 기존 superpowers·제품 기획 기능과 출처를 구분한다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `product-brainstorming` | 제품 기획 전문가가 사용자 문제·해결 방안·가정을 대화로 탐색하고 검증 과제를 정리한다. 무엇을 풀지 불명확하거나 제품 아이디어의 전제를 검토할 때 고른다 | 발산·방법 선택·제품 탐색의 목적을 나누고 기존 superpowers·제품 기획 기능과 출처를 구분한다 | 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 |
| `logo-design` | 로고·브랜드 시스템·자산 전문가가 제작 모드, 별도 로고 검토 전문가가 Critique를 맡는다. 새 로고·리디자인·아이콘·비평 요청에 고른다 | 기존 UI 방향 스킬과 일부 겹치지만 로고 식별성·형태·소형 재현·납품에 집중한다 | 파일 설치. 목록 발견과 실제 효과는 별도로 확인한다 |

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

## DesignBookmark 추천 디자인 스킬

확인일은 2026-11-28이다. 기존 일곱 스킬은 유지하며 이번에 선택한 일곱 개만 개인 검색 위치에 등록한다. 아래 세 저장소는 모두 MIT 라이선스이며 고정 커밋의 LICENSE·README와 필요한 참고 자료를 보관한다. `variant`는 설치하지 않는다. `prototype/PICKER.md`, `break-ui/CATALOG.md`, Refero의 references, better-ui·better-typography·explain-interface의 연결 문서를 보존한다. Emil의 `choreograph`는 참조용으로만 보관하고 개인 검색 경로에는 등록하지 않는다.

| 스킬과 공식 원문 | 원본 보관 위치 | 개인 검색 위치 |
|---|---|---|
| [`refero-design`](https://github.com/referodesign/refero_skill/blob/89174b88275f271584e65c6ee121252de818e5a8/skills/refero-design/SKILL.md) | `~/.codex/skill-sources/refero_skill/89174b88275f271584e65c6ee121252de818e5a8/skills/refero-design/` | `~/.agents/skills/refero-design` |
| [`emil-design-eng`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/emil-design-eng/SKILL.md) | `~/.codex/skill-sources/emilkowalski-skills/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/emil-design-eng/` | `~/.agents/skills/emil-design-eng` |
| [`better-ui`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-ui/SKILL.md) | `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-ui/` | `~/.agents/skills/better-ui` |
| [`better-typography`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-typography/SKILL.md) | `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-typography/` | `~/.agents/skills/better-typography` |
| [`explain-interface`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/explain-interface/SKILL.md) | `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/explain-interface/` | `~/.agents/skills/explain-interface` |
| [`prototype`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/prototype/SKILL.md) | `~/.codex/skill-sources/emilkowalski-skills/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/prototype/` | `~/.agents/skills/prototype` |
| [`break-ui`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/break-ui/SKILL.md) | `~/.codex/skill-sources/emilkowalski-skills/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/break-ui/` | `~/.agents/skills/break-ui` |

### 사용 조건과 기존 스킬의 선택

- **refero-design:** 내장 craft 자료와 레퍼런스 조사·방향 고정·선택 근거·구현 후 비교 절차는 계정 없이 읽을 수 있다. 실시간 스타일·화면·사용 흐름 검색은 유료 요금제·OAuth·MCP 조건을 충족해야 한다. 이번에는 연결하지 않았다. 원문의 primary/default·다른 디자인 스킬보다 우선하라는 주장을 모든 작업의 자동 우선권으로 적용하지 않는다. 기존 스킬과 작업별로 선택하며 레퍼런스 조사 결과 없이 조사 완료로 보고하지 않는다. 자료의 대량 추출 제한도 따른다.
- **emil-design-eng:** 사용 빈도와 목적에 따라 모션을 줄이거나 생략하고, 버튼·팝오버·툴팁 등 상호작용을 다듬을 때 선택한다. 원문의 Before/After/Why 검토 형식을 따른다. 성능 측정을 대체하거나 모든 화면을 다시 디자인하는 기준으로 확대하지 않는다.
- **better-ui:** 작동하는 상호작용 위에 표면·아이콘을 다듬는다. 기존 컴포넌트 라이브러리·토큰·밀도와 일관된 프로젝트 선택을 보존하며, 미감 선호를 결함으로 보고하지 않는다. 모션·접근성 전반을 검증하는 스킬로 표현하지 않는다.
- **better-typography:** 요청 없이 새 서체를 제안하지 않고 기존 스타일 체계 안에서 수정한다. 코드에서 확인한 선언과 브라우저에서 확인한 렌더링을 구분한다. 영문 중심 수치·문장부호 규칙을 한국어에 일괄 적용하지 않으며 한글 줄바꿈·폰트 대체·가독성 효과는 실제 콘텐츠로 따로 확인한다. 이번에는 한글 효과를 시험하지 않았다.
- **explain-interface:** 원문에 `disable-model-invocation: true`가 있어 명시 요청 때 사용한다. URL 분석은 실측·계산·추정을 구분하며, 스크린샷만 있으면 실제 코드 확인이 아닌 가능한 구현의 재구성으로 밝힌다. 기존 브라우저·가져오기 도구를 활용하고 새 MCP를 자동 연결하지 않는다. 외부 페이지는 근거 자료로만 취급한다.
- **prototype:** 원문에 `disable-model-invocation: true`가 있어 명시 요청 때 사용한다. 기본 세 가지의 실질적으로 다른 방향을 격리된 경로나 독립 HTML에서 비교하며, 사용자가 고르기 전 제품 코드에 합치지 않는다. 선택 후 통합하고 임시 화면은 사용자 보존 요청이 없으면 정리한다. 서버·브라우저·구현 실행은 해당 작업의 승인과 사용 가능한 도구를 확인한다.
- **break-ui:** 실제 스키마 제한이나 현실적인 가상 데이터로 시험하며 실제 개인정보를 수집하지 않는다. 데이터 입력 경계를 바꿔 검증하고 고의로 CSS를 깨뜨리지 않는다. 개발 전용 비교 토글은 제품에 배포하지 않는다. 먼저 문제와 수정안을 보고하고 수정은 요청받은 범위에서 한다. 시각적으로 확인한 결과와 코드 추정을 구분한다.

이번 설치에서 후보 코드·참고 스크립트·브라우저 시험은 실행하지 않았다. 파일 설치, Codex 목록 발견, 서비스 연결·호출 성공, 실제 결과물의 품질을 각각 구분한다. 내부 협업의 스킬 자율 선택도 명시 요청 제한과 기존 승인 경계를 우회하지 않는다.

## 인터랙션과 제품 UI 구현 스킬

확인일은 2026-11-28이다. 두 스킬도 개인 공통 위치에 연결하며 저장소마다 다시 설치하지 않는다. 두 저장소의 라이선스는 MIT이며 같은 커밋의 LICENSE·README와 함께 기존 14개 및 지원 자료를 보존한다.

| 스킬과 공식 저장소의 원문 | 원본 보관 위치 | 개인 검색 위치 |
|---|---|---|
| [`apple-design`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/apple-design/SKILL.md) | `~/.codex/skill-sources/emilkowalski-skills/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/apple-design/` | `~/.agents/skills/apple-design` |
| [`frontend-ui-engineering`](https://github.com/addyosmani/agent-skills/blob/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74/skills/frontend-ui-engineering/SKILL.md) | `~/.codex/skill-sources/addyosmani-agent-skills/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74/skills/frontend-ui-engineering/` | `~/.agents/skills/frontend-ui-engineering` |

- **apple-design:** Emil Kowalski가 Apple WWDC 자료의 원칙을 웹 인터랙션으로 정리한 스킬이며 Apple 공식 배포물이 아니다. 드래그의 직접 추적, 속도 전달, 관성·스냅, 중단·반전 가능한 스프링, 시트와 재질을 검토할 때 선택한다. 모든 제품을 Apple 시각 스타일로 바꾸는 지침으로 쓰지 않는다. 감소된 모션·투명도 선호를 반영하며 프로젝트의 기존 도구를 먼저 확인한다. 예제의 라이브러리를 자동 설치하거나 교체하지 않는다. `../animation-performance/SKILL.md`는 지원 자료로 보존하고 개인 검색 경로에는 등록하지 않는다.
- **frontend-ui-engineering:** Addy Osmani의 스킬로 컴포넌트 구조·간단한 상태 선택·디자인 시스템·반응형·키보드 접근·로딩·빈 화면·오류·성공·권한 상태와 마지막 검증을 다룬다. 기존 스택과 토큰에 맞춰 구현하며 React 예제를 다른 프레임워크로 자동 전환하는 근거로 쓰지 않는다. 저장소에 있는 테스트·타입 검사·린트를 우선하고 검증만을 위해 새 도구를 설치하지 않는다. `references/shared/accessibility-checklist.md` 등 원문에서 연결한 공통 자료를 함께 보관한다. 검증하지 못한 항목은 따로 보고한다.

두 스킬은 별도 MCP나 CLI를 필수로 요구하지 않지만 실제 검증은 프로젝트 환경에 따라 달라진다. 파일 설치와 목록 발견·실제 실행·품질 효과는 각각 구분한다. 이번에는 후보 코드와 예제 실행, 라이브러리 설치, 브라우저 검증을 하지 않았다. 기존의 작업별 스킬 선택과 승인 조건을 유지한다.

## 제작과 검토의 역할 배치

| 역할 | 스킬 | 담당 전문가와 범위 |
|---|---|---|
| 제작 | `stitch::generate-design`, `stitch::extract-design-md`, `stitch::react-components`, `taste-design`, `prototype`, `build-design`, `animate` | 디자인·디자인 시스템·프런트엔드·프로토타입 전문가가 화면, 문서, 구현과 시안을 만든다 |
| 검토·분석 | `web-quality-audit`, `web-design-guidelines`, `better-interface`, `interface-review`, `explain-interface`, `break-ui`, `review-animations` | 품질·UI 검토·레퍼런스 분석 전문가가 근거와 수정안을 보고한다. `break-ui`는 검증용 화면·데이터를 만들지만 제품 수정은 별도 요청으로 구분한다 |
| 제작과 검토 양쪽 | `fixing-motion-performance`, `refero-design`, `emil-design-eng`, `better-ui`, `better-typography`, `apple-design`, `frontend-ui-engineering`, `better-colors`, `better-layout`, `accessibility`, `better-accessibility` | 분야별 실무 전문가가 구현·수정 또는 검토를 맡는다. 검토만 요청받으면 보고 범위를 지킨다 |
| 발상·탐색 | `brainstorming` (jwynia/agent-skills), `creative-ideation`, `product-brainstorming` | 발상 지원·창의 기획·제품 기획 전문가가 요청에 맞는 방법으로 확장·선별·검증 과제를 정리한다 |
| 로고 제작과 비평 | `logo-design` | Design·Redesign·System·Assets는 제작 전문가, Critique는 독립 검토 전문가가 맡는다 |
| 제작 전 참고 | `modern-web-guidance` | 프런트엔드 전문가가 구현·검토에 필요한 최신 웹 플랫폼 지침을 먼저 조회한다 |

제작 담당은 요구 사항·레퍼런스·기존 디자인 시스템을 근거로 결과물을 만든다. 검토 담당은 검토 범위, 코드 위치·화면 상태·측정 등 근거, 사용자 영향에 따른 우선순위, 구체적인 수정안과 확인하지 못한 항목을 남긴다. 검토만 요청받은 작업은 보고·인계까지 진행하고, 수정이 요청되면 구현 담당이 반영한 뒤 관련 항목을 다시 확인한다. 읽기 전용 검토 스킬은 수정 단계의 지침으로 바꾸지 않는다.

전체 화면은 `better-interface`, 변경이 만든 회귀는 명시 요청으로 `interface-review`, 규칙 대조는 `web-design-guidelines`를 선택한다. 색·레이아웃·타이포그래피·접근성의 좁은 진단은 종합 검토를 보완한다. 같은 범위의 중복 보고를 피하고 특히 두 접근성 스킬은 목적에 맞는 하나를 주로 사용한다.

### Review and polish 목록 10개

이 분류에 속한 열 개 중 `better-ui`, `better-typography`, `break-ui`는 이미 설치했으며 나머지 일곱 개를 이번에 추가했다. 분류 이름이 검토라고 해서 모두 읽기 전용인 것은 아니다. 아래 모드는 원문의 작업 범위를 기준으로 한다. 일곱 개는 고정 커밋의 원문·라이선스·연결 자료를 보존하며, 등록 위치는 각각 `~/.agents/skills/<스킬명>`이다.

| 스킬·원문 | 모드·현재 상태 | 추천 작업·중복 구분·조건 |
|---|---|---|
| [`web-design-guidelines`](https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines/SKILL.md) | 검토. 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 | 지정 파일을 대상으로 내장 `references/command.md`를 매번 읽고 `file:line`으로 보고한다. 검토 규칙을 매번 인터넷에서 가져오지 않는다. 코드 규칙 대조이며 실제 렌더링·품질을 대신하지 않는다. |
| [`better-interface`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-interface/SKILL.md) | 검토. 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 | 화면·흐름·전체 UI를 일곱 분야로 검토한다. 기본 읽기 전용이고 사용자가 수정까지 요청하면 보고 범위로 수정·재검증한다. 빠진 분야는 Not reviewed, 실행하지 못한 검증은 Not verified로 남긴다. |
| [`interface-review`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/interface-review/SKILL.md) | 검토. 등록·원문 읽기를 확인했다. 목록 발견과 효과는 미확인이다 | `disable-model-invocation: true`로 명시 요청 때만 사용한다. 변경 전후를 읽고 Introduced·Regression·Pre-existing을 나눈다. working tree를 변경하거나 checkout·stash하지 않는다. 렌더링 검증도 opt-in이며 수정은 별도 단계다. |
| [`better-colors`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-colors/SKILL.md) | 양쪽. 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 | 팔레트 생성·의미 토큰 설계와 감사를 함께 맡는다. 실제 측정하지 않은 대비값을 보고하지 않는다. 합격 기준은 접근성 스킬이 맡는다. |
| [`better-layout`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-layout/SKILL.md) | 양쪽. 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 | 기존 토큰으로 구조를 만들고 리사이즈·번역·RTL을 검토한다. 간격 취향을 결함으로 보고하지 않고 겹침·잘림 등 근거를 요구한다. |
| [`accessibility`](https://github.com/addyosmani/web-quality-skills/blob/afa8da942115f2961fdbfa80807ea0b232ff6c00/skills/accessibility/SKILL.md) | 양쪽. 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 | 실제 페이지·접근성 트리·키보드를 검증한 뒤 수정하고 다시 확인한다. 가능한 Lighthouse·axe 도구와 수동 확인을 조합하며 자동 점수만으로 WCAG 준수를 확정하지 않는다. 새 서비스 연결은 이번 설치 범위가 아니다. |
| [`better-accessibility`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-accessibility/SKILL.md) | 양쪽. 파일 설치와 목록 인식을 확인했다. 실제 효과는 미검증이다 | 컴포넌트의 이름·역할·포커스·키보드·타깃·모션을 만들고 검토·수정한다. `accessibility`와 동일 범위를 중복 감사하기보다 작업에 맞는 하나를 선택한다. |
| [`better-ui`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-ui/SKILL.md) | 양쪽. 기존 설치와 목록 인식을 확인했다. 효과는 미검증이다 | 작동하는 UI의 표면·아이콘을 다듬고 검토한다 |
| [`better-typography`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-typography/SKILL.md) | 양쪽. 기존 설치와 목록 인식을 확인했다. 효과는 미검증이다 | 문자 렌더링·행간·줄바꿈 수정과 검토. 한글 효과는 미시험 |
| [`break-ui`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/break-ui/SKILL.md) | 검토·진단. 기존 설치와 목록 인식을 확인했다. 효과는 미검증이다 | 가상 극단 데이터·개발 전용 토글로 진단하고 먼저 보고한다. 수정은 요청 범위에서 진행한다 |

### 신규 일곱 개의 원본 보관 위치

Jakub와 web-quality-skills는 MIT LICENSE 원문을 보존한다. Vercel 저장소에는 독립 LICENSE 파일이 없고 README에 MIT가 선언되어 있어 해당 README를 보존한다.

- `web-design-guidelines`: `~/.codex/skill-sources/vercel-agent-skills/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines/`
- `better-interface`: `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-interface/`
- `interface-review`: `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/interface-review/`
- `better-colors`: `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-colors/`
- `better-layout`: `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-layout/`
- `accessibility`: `~/.codex/skill-sources/web-quality-skills/afa8da942115f2961fdbfa80807ea0b232ff6c00/skills/accessibility/`
- `better-accessibility`: `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/better-accessibility/`

Vercel 스킬 자체의 커밋과 내장 가이드의 출처는 다르다. 내장 가이드는 `vercel-labs/web-interface-guidelines`의 `434b7f91364665f2f733b310ec54809bf8f37937`을 기준으로 고정되어 있으며 스킬의 커밋을 따라 자동으로 최신 가이드가 되는 것은 아니다. 기존 web-quality-skills의 `accessibility` 지원 자료는 같은 커밋을 보존하고 이번에 해당 스킬만 검색 경로에 추가한다. better-interface가 참조하는 일곱 분야 중 기존·신규로 검색 경로에 등록한 스킬 외 `better-writing`·`better-motion`은 지원 자료로만 보관하고 검색 경로에 추가하지 않는다. 실제 검토 때 해당 원문을 읽지 못하면 전 분야를 확인했다고 보고하지 않는다.

후보 코드·스크립트·브라우저 검증은 이번 설치에서 실행하지 않았다. 실제 문제 발견과 결과물 개선 효과는 제품 작업에서 별도로 확인한다.

## 디자인 구현·모션 제작·모션 검토

확인일은 2026-11-29이다. 기존 23개와 지원 자료를 보존하고 아래 세 스킬만 개인 공통 검색 경로에 추가한다. 두 저장소는 MIT 라이선스이며 같은 커밋의 LICENSE·README와 연결 자료를 유지한다.

| 스킬·고정 커밋의 원문 | 원본 보관 위치 | 개인 검색 위치 |
|---|---|---|
| [`build-design`](https://github.com/jakubkrehel/skills/blob/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/build-design/SKILL.md) | `~/.codex/skill-sources/jakubkrehel-skills/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578/skills/build-design/` | `~/.agents/skills/build-design` |
| [`animate`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/animate/SKILL.md) | `~/.codex/skill-sources/emilkowalski-skills/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/animate/` | `~/.agents/skills/animate` |
| [`review-animations`](https://github.com/emilkowalski/skills/blob/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/review-animations/SKILL.md) | `~/.codex/skill-sources/emilkowalski-skills/64eb3deb9a5fbfa041faf783e0bc3fd635872e9c/skills/review-animations/` | `~/.agents/skills/review-animations` |

- **build-design, 제작:** Figma 링크 모드는 사용 가능한 Figma 도구와 인증이 필요하며, 이번에는 연결하지 않았다. 이미지·스크린샷 모드는 크기·간격을 추정치로 밝힌다. 기존 토큰·컴포넌트에 매핑하고 반올림·불일치·미연결 데이터·디자인에 없는 상태를 보고한다. 임의로 새 토큰·상태·주변 변경을 추가하지 않는다. Figma 조회 절차의 `figma.md`를 함께 보존한다. 구현 결과를 시안의 각 폭에서 렌더링해 비교하지 못하면 일치가 미검증임을 밝힌다. 접근성 등 원문과 충돌하는 디자인은 숨기지 말고 해당 분야의 문제로 보고한다.
- **animate, 제작:** 먼저 사용 빈도와 목적을 판단한다. 키보드·고빈도·목적 없는 모션은 생략하고 정적인 대안을 제안하는 결과도 가능하다. CSS·WAAPI·기존 모션 도구 중 필요한 방식을 고르고 중단·반전, 감소된 모션, 포인터 조건을 반영한다. `RECIPES.md`와 필요할 때 `pick-ui-library` 지원 원문을 읽되 지원 스킬의 자동 호출·추가 등록·새 라이브러리 설치로 확대하지 않는다. `pick-ui-library` 원문의 명시 호출 제한도 유지한다. 체감 판단은 느린 재생·프레임 확인·실제 기기 제스처 등 확인해야 할 항목을 남긴다.
- **review-animations, 명시 요청 검토:** `disable-model-invocation: true`를 유지한다. `STANDARDS.md`와 필요한 `choreograph` 지원 원문을 함께 보관한다. 실제 판정 전에 `STANDARDS.md`를 읽고 `Before / After / Why` 표, 영향별 설명과 `Block`·`Approve`, `file:line` 근거를 보고한다. 원문은 모션 검토에 한정되며 기능 제작·자동 수정 권한을 주지 않는다. 수정은 요청 범위에서 구현 담당에게 넘긴다. 코드로 확인한 위험과 실제 체감·프레임 측정을 구분하며 실행하지 않은 모션을 체감 검증 완료로 표현하지 않는다.

`fixing-motion-performance`는 레이아웃 측정·변경 반복, 스크롤 모션·blur 비용 같은 병목을 좁혀 수정하는 스킬이다. `review-animations`는 목적·빈도·타이밍·물리감·접근성 등 모션 완성도를 검토한다. 둘을 같은 검토의 중복 보고로 쓰지 않고 실제 증거가 필요한 부분만 보완한다. 이번 설치에서 코드·참고 스크립트·브라우저·서비스 호출은 실행하지 않았다.

## 아이디어 발상과 제품 탐색

세 스킬은 모델의 판단 능력을 대체하지 않는다. 요청과 맥락에 맞는 발상·대화 방법을 골라 쓰며 모든 방법을 순서대로 강제하지 않는다. 먼저 쓸 하나를 정하고, 방향이 정해지면 발산을 멈춰 선별·검증·구체화로 넘어간다.

| 상황과 요청 예시 | 먼저 쓸 스킬 | 담당 실무 전문가와 다음 단계 |
|---|---|---|
| “이 아이디어가 자꾸 비슷한 모양으로만 나와”, “이 씨앗을 더 넓혀보자” | `brainstorming` (jwynia/agent-skills) | 발상 지원 전문가가 기본 전제·기능·대상·시간·규모·방법을 바꿔 사용자와 함께 탐색한다. 서로 다른 접근을 묶고 대표 후보를 선별한다 |
| “평범하지 않은 새 방향을 찾아줘”, “이 재료로 무엇을 만들까” | `creative-ideation` (NousResearch/hermes-agent) | 창의 기획 전문가가 단계·분야·제약에 맞는 방법을 선택해 적용한다. 각 안의 메커니즘·실패 조건과 지금 실행 가능한 첫 단계를 남긴다 |
| “가입 이탈에서 어떤 문제부터 풀지?”, “이 기능이 필요하다는 가정이 맞을까” | `product-brainstorming` (Anthropic) | 제품 기획 전문가가 문제·대상·대안을 대화로 탐색한다. 후보 2~3개의 가장 큰 미지수와 최소 비용의 조사·실험을 정한다 |
| 선택한 기능을 구현 가능한 설계로 구체화할 때 | 기존 `superpowers:brainstorming` | 개발·제품 실무 전문가가 합의할 설계로 구체화한다. jwynia의 발상 발산 스킬과 이름만으로 혼동하지 않는다 |

발산 중에는 즉시 실현 가능성만으로 후보를 잘라내지 않는다. 선별 단계에서는 사용자 가치·실현 가능성·전략 적합성·근거를 비교한다. 확인이 필요한 시장·사용자 사실은 조사로, 핵심 가정은 작은 실험으로 검증한다. 발상 결과를 검증된 수요나 실제 성과로 표현하지 않는다.

### 출처와 개인 공통 설치 위치

확인일은 2026-11-29이다. jwynia는 원문 frontmatter의 MIT 선언을 보존하며 저장소 루트에는 독립 LICENSE가 없다. Hermes는 MIT, Anthropic은 Apache-2.0 라이선스이며 원문 LICENSE·README와 지원 자료를 함께 둔다. 기존 26개와 미커밋 변경을 보존한다. 개인 공통 스킬이므로 저장소마다 재설치하지 않는다.

| 스킬·공식 저장소의 원문 | 원본 보관 위치 | 개인 검색 위치 |
|---|---|---|
| [`brainstorming` (jwynia/agent-skills)](https://github.com/jwynia/agent-skills/blob/e02ec7e226a6e4f8419fd3b88a1d8e472d421b32/skills/general/ideation/brainstorming/SKILL.md) | `~/.codex/skill-sources/jwynia-agent-skills/e02ec7e226a6e4f8419fd3b88a1d8e472d421b32/skills/general/ideation/brainstorming/` | `~/.agents/skills/brainstorming` |
| [`creative-ideation`](https://github.com/NousResearch/hermes-agent/blob/5db6268e3ecb67fc1ff5a0d9be905228612ec519/optional-skills/creative/creative-ideation/SKILL.md) | `~/.codex/skill-sources/hermes-agent/5db6268e3ecb67fc1ff5a0d9be905228612ec519/optional-skills/creative/creative-ideation/` | `~/.agents/skills/creative-ideation` |
| [`product-brainstorming`](https://github.com/anthropics/knowledge-work-plugins/blob/5e504ae11498f2b8daa30d86b7dab97b2ecd8092/product-management/skills/product-brainstorming/SKILL.md) | `~/.codex/skill-sources/knowledge-work-plugins/5e504ae11498f2b8daa30d86b7dab97b2ecd8092/product-management/skills/product-brainstorming/` | `~/.agents/skills/product-brainstorming` |

### 원문 사용 조건과 중복 구분

- **brainstorming (jwynia/agent-skills):** 아이디어를 대신 완성해 넘기는 자동 생성기가 아니라 사용자와 발상을 확장하는 과정 지원이다. 막힘과 씨앗 확장 모드를 구분하고 생성과 평가를 나눈다. 원문은 무작위 제약·분야 충돌 단계에 `constraint-entropy.ts`와 Deno 실행을 제시한다. 파일을 함께 보관했다. 현재 Deno가 없어 이번에는 실행하지 않았고 새 런타임도 설치하지 않았다. 해당 단계를 사용할 때 환경·권한을 확인하고 미실행을 실행한 것으로 보고하지 않는다. 실제 사용 전 `context/output-config.md`를 확인하며 저장 설정이 없으면 저장 위치를 묻는다. 원문은 선호 기록과 탐색 결과 파일 보존을 포함하므로 조용히 새 파일을 만들지 않는다.
- **creative-ideation (NousResearch/hermes-agent):** 단계·분야·구체성·분위기 신호로 참고 방법을 고른다. 기본은 응답마다 하나이며 원문의 예외가 있을 때만 조합을 밝힌다. 선택한 방법과 출처를 알리고 단순 아이디어 목록보다 구체적인 메커니즘·상황·실패 조건을 제시한다. 최소 하나는 지금 실행할 수 있는 첫 단계를 포함한다. 사용자가 선택하면 발상을 계속 늘리지 않고 해당 제작 요청과 승인 범위에 맞춰 후속 담당에게 넘긴다. Hermes용 metadata를 보존하지만 Hermes 전체 앱이나 별도 서비스가 필요한 설치로 확대하지 않는다.
- **product-brainstorming (Anthropic):** 문제 탐색·대안 발산·가정 도전·수렴을 상황에 따라 고르는 대화형 사고 파트너다. 원문은 완성된 산출물이나 목록을 넘기는 것이 주목적이 아니라고 명시한다. 방법론을 전부 나열하지 않고 필요한 질문과 반론으로 함께 탐색하며 선택 이후 검증할 미지수와 다음 행동을 남긴다.

기존 Claude Code의 `product-management:brainstorm`는 명령이고 `product-management:product-brainstorming`는 해당 플러그인의 스킬이다. 이번 Codex 개인 스킬 `product-brainstorming`은 같은 제품 발상 기능을 Codex의 파일 기반 설치로 쓰는 층이다. 새 기능 세 개가 모두 기존에 없던 기능이라고 세지 않는다. 명령과 스킬을 같은 호출명으로 적지 않으며, 이번에는 Claude 플러그인을 중복 설치하지 않는다. `superpowers:brainstorming`과 jwynia의 `brainstorming`도 출처·목적을 함께 적어 선택한다.

원문 방법과 지원 자료는 확인했으나 실제 발상 세션·무작위 도구·스크립트를 실행하지 않았다. 설치 파일, 호스트 목록 발견, 실제 효과를 구분한다. 사용자의 맥락과 모델 판단을 바탕으로 적합한 방법을 고르며 좋은 아이디어나 제품 성공을 보장하지 않는다.

## logo-design: 제작과 독립 비평

확인일은 2026-11-29이다. 기존 29개를 보존해 총 30개로 관리한다. 원문은 [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill/blob/e9eaddc07895575253d6663320354a708f53e955/skills/logo-design/SKILL.md)의 고정 커밋 `e9eaddc07895575253d6663320354a708f53e955`다.

- 개인 검색 위치: `~/.agents/skills/logo-design`
- 원본 보관 위치: `~/.codex/skill-sources/logo-design-skill/e9eaddc07895575253d6663320354a708f53e955/skills/logo-design/`
- 보존 자료: references·templates·scripts·assets/library와 같은 커밋의 README·LICENSE·TRADEMARKS.md.
- 라이선스: 스킬·코드는 MIT지만 내장 실제 브랜드 로고는 해당되지 않는다. 라이브러리는 소유자의 상표이며 구성·유형·업종 관습을 공부하는 참고 자료다. 새 로고에 복사·트레이싱·모방하거나 제품 자산으로 재사용하지 않는다.

| 사용자 목적 | 담당 실무 전문가와 원문 모드 | 결과와 확인 범위 |
|---|---|---|
| 새 로고를 만들기 | 로고 디자인 전문가, Design | 제품·고객·경쟁사·브리프를 확인하고 개념을 탐색해 서로 다른 세 안을 만든다. 렌더링·소형·단색·반전·실사용 맥락을 확인한다 |
| 기존 로고를 바꾸기 | 로고 디자인 전문가, Redesign | 기존 자산과 인지 요소를 살핀 뒤 Design 단계로 이어간다 |
| 아이덴티티 규칙·확장을 만들기 | 브랜드 시스템 전문가, System | 사용 규칙·하위 브랜드·패턴·모션 등 요청한 체계를 만든다 |
| 기존 마크에서 파일·아이콘을 만들기 | 브랜드 자산 전문가, Assets | 선택된 마크의 단색·반전·작은 크기·앱 아이콘 등 필요한 변형과 파일을 만든다 |
| 완성안이나 기존 로고를 비평하기 | 제작과 분리된 로고 검토 전문가, Critique | 브리프 적합성·차별성·형태·작은 크기·재현성 등을 근거와 함께 검토하고 영향이 큰 수정 세 개를 우선 제안한다 |

Design·Redesign은 개념 세 안을 만들고 시험한 뒤 개요 이미지와 추천·위험을 먼저 보여 준다. 이후 사용자가 방향을 고르고 전체 키트 제작에 동의한 때 Phase 7로 넘어간다. 사용자가 중간 확인 없이 전부 납품하라고 명시한 경우는 원문의 예외를 따른다. **이번 승인은 스킬 설치와 기록까지이며 실제 로고 제작 승인은 아니다.** Critique에서 실제 수정 시안은 사용자가 원할 때 만들며 검토 보고와 제작 단계를 나눈다.

### 이번 심벌 중심 요청을 적용하는 예시

“제품·고객·경쟁사와 사용 맥락을 먼저 이해하고 비문자 심벌 세 안을 제시한다. 이니셜·워드마크는 첫 시안에서 제외하며 앱 아이콘, 16px와 헤더에서 확인한다. 선택 후 필요한 키트를 제안한다.”

이는 이번 요청 맥락의 예시이며 모든 미래 로고에서 문자를 금지하는 규칙이 아니다. 원문은 워드마크·모노그램 등 여러 마크 유형과 타이포그래피를 다룬다. 사용자 브리프가 유형·산출물 범위보다 우선하며 원문 자체를 바꾸지 않는다. 기술 회사라는 이유로 추상 기하학만 강제하지 않고 제품·고객·경쟁사와 브랜드 성격에 맞는 표현을 판단한다.

### 사용 조건과 기존 도구의 관계

기존 frontend-design·taste·Refero는 UI 방향·레퍼런스와 일부 겹치지만 이 스킬은 로고 식별성·형태·광학 보정·소형 재현·납품을 다룬다. 실제 로고 제작·비평에 선택하고 웹 UI 검토 전체를 대체하지 않는다. 제작 담당의 자기 점검과 독립 검토 담당의 Critique를 구분하며 본 크기·배경·단색·경쟁사 비교 등 실제 확인 범위를 보고한다. 점수 합계가 높아도 작은 크기에서 읽히지 않거나 경쟁사와 혼동되는 문제를 숨기지 않는다.

도우미는 Python 3.8 이상에서 쓰는 스크립트다. SVG 렌더링에는 사용 가능한 CairoSVG·rsvg-convert·Inkscape·헤드리스 브라우저·macOS Quick Look 등의 렌더러가 필요하며 HTML 화면 캡처는 브라우저 조건을 확인한다. 현재 Python 3.9.6·Chrome 앱·macOS Quick Look의 존재만 확인했으며 실제 렌더링 성공은 확인하지 않았다. 스크립트 파일 설치가 렌더링 가능·결과 확인을 뜻하지 않는다. 이번에는 후보 스크립트·렌더링·로고 제작을 실행하지 않았고 새 패키지·서비스도 연결하지 않았다. 원문 라이브러리와 방법은 읽었으나 실제 품질 개선은 미검증이다.

## 설치와 검증 범위

공식 `skill-installer` 도구로 각 저장소의 지정 커밋을 임시 폴더에 내려받았다. 필요한 형제 자료도 같은 커밋으로 받았으며, 보관할 전체 문서의 상대 참조가 빠지지 않는지 확인했다. 후보의 코드·훅·분석 스크립트는 실행하지 않았다.

확인한 것과 아직 확인하지 않은 것은 구분한다. 파일·라이선스·상대 참조를 읽을 수 있는 것과 실제 제품에서 효과가 좋은 것은 다르다. 2026-11-28 Codex가 기존 일곱 스킬을 목록에서 인식하는 것을 확인했다. 목록 인식은 Stitch 연결·CLI 호출·실제 결과물 품질의 검증을 뜻하지 않는다. 사용 결과가 쌓이면 [Reports](../reports/) 또는 허브 작업 기록을 근거로 상태와 선택 기준을 갱신한다.
