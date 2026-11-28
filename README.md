# side-toolkit

> 1인 개발자가 Claude Code로 사이드 프로젝트를 만들면서 쓰는 **플러그인 관리 기록**입니다.
> 어떤 플러그인을 왜 골랐는지, 그 안의 스킬과 훅과 MCP가 무엇을 하는지, 작업별로 어떤 스킬을 쓰는지, 실제로 써 보니 어땠는지 정리합니다.

**English:** Notes from a solo developer on managing Claude Code plugins for side projects: what was chosen and why, what each plugin bundles (skills, hooks, MCP servers, agents, commands, output styles), which skill fits each task, and how each one held up in real work. The docs are written in Korean.

<br>

## 한눈에 보기

| 항목 | 현황 |
|---|---|
| 모든 폴더에서 사용 중인 플러그인 | 19개 (claude.ai 9개, 로컬 10개) |
| 문서 작업과 제품 저장소에서만 쓰는 플러그인 | 2개 (fluent-korean, humanize-korean) |
| 자체 제작 플러그인 | 1개 ([side-skills](#자체-제작-스킬), 스킬 2개) |
| 사용 중지한 플러그인 | 3개 (posthog, cloudflare, stripe). 필요해지면 다시 켭니다 |
| 켜진 구성 요소 | 스킬 156개, 훅 13개, MCP 서버 50개, 에이전트 23개 |
| 검토 후 제외한 플러그인 | 8개 |
| 사용 기준을 정한 작업 | 18개 |
| 변경 이력과 이슈 기록 | [Changelog](docs/Plugin%20Changelog.md), [Issues](docs/Plugin%20Issues.md) |

마지막으로 갱신한 날은 2026-10-27이며, 매주 갱신합니다. 숫자는 `python3 scripts/plugin-audit.py summary`로 뽑습니다.

<br>

## 문서

| 문서 | 이럴 때 보세요 |
|---|---|
| 📦 [**Plugins**](docs/Plugins.md) | 어떤 플러그인을 왜 설치했는지, 지금 상태는 어떤지, 기능이 겹치는 스킬은 무엇인지 궁금할 때 |
| 🧩 [**Plugin Components**](docs/Plugin%20Components.md) | 플러그인마다 어떤 스킬, 명령, 에이전트, 훅, MCP 서버가 들어 있는지 볼 때. 스킬 설명과 훅이 하는 일이 함께 나옵니다 |
| 🛠️ [**Skills**](docs/Skills.md) | 추가한 개별 스킬의 기능·담당 전문가·설치 위치·사용 조건을 볼 때 |
| 🔍 [**Plugin Review**](docs/Plugin%20Review.md) | 새 플러그인이나 업데이트를 어떤 순서로 검토하는지 볼 때 |
| 🧭 [**Plugin Playbook**](docs/Plugin%20Playbook.md) | "이 작업엔 어떤 스킬을 먼저 쓰지?" 할 때 |
| 📝 [**Plugin Changelog**](docs/Plugin%20Changelog.md) | 설치, 사용 중지, 우선순위 변경처럼 무엇이 언제 왜 바뀌었는지 볼 때 |
| ⚠️ [**Plugin Issues**](docs/Plugin%20Issues.md) | 어떤 문제가 있었고 어떻게 처리했는지 볼 때 |
| 📊 [**Reports**](reports/) | 실제 프로젝트에서 써 본 결과를 볼 때. 양식은 [_Template](reports/_Template.md)에 있습니다 |

<br>

## 영역별로 먼저 쓰는 스킬

Codex에 개별 연결한 30개 스킬은 다음과 같습니다. 출처·고정 커밋·의존성과 상세 사용 조건은 [Skills](docs/Skills.md)에 기록합니다. 기존 플러그인 개수에는 포함하지 않습니다.

| 스킬 | 기능 | 담당 실무 전문가와 맡길 작업 |
|---|---|---|
| `fixing-motion-performance` | 애니메이션의 렌더링 비용을 점검합니다 | UI 성능 전문가가 끊김, 레이아웃 측정·변경 반복, 스크롤 모션과 blur 문제를 수정합니다 |
| `web-quality-audit` | 웹 품질을 여러 영역에서 점검합니다 | 웹 품질 전문가가 성능·접근성·SEO·모범 사례를 실제 페이지 증거와 코드로 검토합니다 |
| `stitch::generate-design` | Stitch 화면을 생성·수정하고 변형안을 만듭니다 | UI 디자인 전문가가 화면 구조와 구체적인 수정안을 설계합니다. Stitch 연결이 필요합니다 |
| `stitch::extract-design-md` | 디자인 시스템을 `DESIGN.md`로 추출합니다 | 디자인 시스템 전문가가 소스의 색·서체·간격·컴포넌트 규칙을 정리합니다. 소스 읽기는 외부 연결 없이 가능하며 URL 모드는 별도 실행 조건이 있습니다 |
| `stitch::react-components` | Stitch 디자인을 Vite·React 컴포넌트로 변환·동기화합니다 | 프런트엔드 전문가가 화면과 디자인 토큰을 React 구현에 반영합니다. Stitch MCP·다운로드가 필요하며 다른 스택으로 자동 전환하지 않습니다 |
| `taste-design` | Stitch용 디자인 방향과 `DESIGN.md`를 작성합니다 | UI 디자인 전문가가 색·서체·레이아웃·모션 방향을 정합니다. 기존 taste·impeccable과 겹치므로 작업에 맞게 선택합니다 |
| `modern-web-guidance` | 최신 HTML·CSS·DOM 패턴과 대안을 검색합니다 | 프런트엔드 전문가가 구현 전에 관련 웹 플랫폼 지침을 확인합니다. CLI 패키지 실행과 네트워크가 필요합니다 |
| `refero-design` | 레퍼런스를 조사하고 주요 특징·선택 근거를 정리합니다 | 디자인 리서치 전문가가 방향을 정하거나 레퍼런스와 결과물을 비교할 때 활용합니다 |
| `emil-design-eng` | 버튼 반응·팝오버 기준점·툴팁 타이밍·전환을 다듬습니다 | 디자인 엔지니어링 전문가가 컴포넌트의 상호작용과 마감을 함께 검토할 때 활용합니다 |
| `better-ui` | 표면의 모서리·그림자·아이콘·광학 정렬을 다듬습니다 | UI 구현 전문가가 상호작용은 정상인데 시각적 세부가 어긋날 때 활용합니다 |
| `better-typography` | 서체 로딩·위계·행간·줄바꿈·말줄임·숫자 정렬을 검토합니다 | 타이포그래피 전문가가 텍스트 때문에 읽기 흐름이나 레이아웃이 흐트러질 때 활용합니다 |
| `explain-interface` | URL·스크린샷의 화면이나 효과가 구현된 원리를 설명합니다 | 레퍼런스 분석 전문가가 사용자가 특정 사이트나 효과의 구현 분석을 명시적으로 요청할 때 활용합니다 |
| `prototype` | 격리된 화면에 서로 다른 시안과 선택기를 만듭니다 | 프로토타입 전문가가 사용자가 여러 방향의 동작 시안을 비교하자고 명시적으로 요청할 때 활용합니다 |
| `break-ui` | 현실적인 극단 데이터로 넘침·누락·빈 상태를 시험합니다 | UI 품질 검증 전문가가 데모 데이터에서는 보이지 않는 UI 예외를 찾을 때 활용합니다 |
| `apple-design` | Apple WWDC의 물리적 인터랙션 원칙을 웹에 적용합니다 | 디자인 엔지니어링 전문가가 드래그·스와이프·시트·스프링·중단 가능한 모션을 다룹니다. Emil Kowalski의 해설 스킬이며 Apple 공식 배포물이 아닙니다 |
| `frontend-ui-engineering` | 제품 UI의 구조·반응형·접근성·상태를 구현하고 검증합니다 | 프런트엔드 전문가가 기존 디자인 시스템을 따르며 로딩·빈 화면·오류 등 실제 제품 상태까지 완성할 때 활용합니다 |
| `web-design-guidelines` | 지정 파일을 Web Interface Guidelines와 대조합니다 | UI 검토 전문가가 UI 코드의 규칙 준수 여부를 빠르게 확인할 때 활용합니다 |
| `better-interface` | 화면·흐름을 일곱 분야로 검토하고 한 보고서로 정리합니다 | 종합 UI 검토 전문가가 전체 화면이나 사용자 흐름의 문제를 우선순위로 정리할 때 활용합니다 |
| `interface-review` | 브랜치·PR·미커밋 변경이 만든 UI 문제와 회귀를 구분합니다 | 변경 UI 검토 전문가가 사용자가 변경 범위 검토를 명시적으로 요청할 때 활용합니다 |
| `better-colors` | 팔레트·의미 토큰을 만들고 실제 대비를 측정합니다 | 컬러 시스템 전문가가 색 체계를 만들거나 역할·대비 문제가 있을 때 활용합니다 |
| `better-layout` | 그룹·정렬·간격·반응형을 설계하고 크기·번역·RTL에 견디는지 검토합니다 | 레이아웃 전문가가 구조를 만들거나 겹침·잘림·읽기 순서를 고칠 때 활용합니다 |
| `accessibility` | WCAG 2.2 기준으로 감사하고 수정 후 같은 항목을 다시 검증합니다 | 접근성 전문가가 실제 페이지의 접근성 트리·키보드·자동 감사 결과를 함께 확인할 때 활용합니다 |
| `better-accessibility` | 이름·포커스·키보드·입력·모션·터치 대상을 검토하고 수정합니다 | 접근성 전문가가 컴포넌트를 접근성 기준에 맞게 만들거나 세부 동작을 고칠 때 활용합니다 |
| `build-design` | Figma·시안 이미지를 기존 토큰과 컴포넌트로 구현합니다 | 디자인 구현 전문가가 승인된 디자인을 제품 코드로 옮길 때 활용합니다 |
| `animate` | 목적·빈도에 맞는 도구·속성·곡선·시간을 정해 모션을 구현합니다 | 모션 구현 전문가가 새 애니메이션을 만들거나 구체적인 동작을 추가할 때 활용합니다 |
| `review-animations` | 모션 코드의 목적·타이밍·중단 가능성·접근성과 정적 성능 위험을 검토합니다 | 모션 검토 전문가가 사용자가 애니메이션 검토를 명시적으로 요청할 때 활용합니다 |
| `brainstorming` (jwynia/agent-skills) | 막힌 발상을 풀거나 아이디어의 씨앗을 사용자와 함께 확장합니다 | 발상 지원 전문가가 같은 방식의 아이디어만 반복되거나 기존 아이디어를 넓히고 싶을 때 활용합니다 |
| `creative-ideation` | 상황에 맞는 발상법을 골라 구체적 메커니즘과 다음 행동을 제안합니다 | 창의 기획 전문가가 새 방향·뜻밖의 조합·분야별 아이디어가 필요할 때 활용합니다 |
| `product-brainstorming` | 사용자 문제·해결 방안·가정을 대화로 탐색하고 검증 과제를 정리합니다 | 제품 기획 전문가가 무엇을 풀지 불명확하거나 제품 아이디어의 전제를 검토할 때 활용합니다 |
| `logo-design` | 로고의 개념·SVG·실사용 시험·변형을 만들고 비평합니다 | 로고 디자인·브랜드 시스템·자산 전문가가 제작하고 독립 로고 검토 전문가가 Critique를 맡습니다 |

이 스킬들은 개인 공통 위치인 `~/.agents/skills/`에 연결되어 있어 저장소마다 다시 설치할 필요가 없습니다. 고정 커밋의 원본과 지원 자료는 `~/.codex/skill-sources/<저장소>/<커밋>/`에 보관합니다. 저장소 안에 복사해서 배포하는 구성은 아닙니다.

2026-11-29 기존 29개 중 `explain-interface`·`interface-review`를 제외한 27개는 Codex 스킬 목록에서 확인했습니다. 두 명시 요청 전용 스킬은 등록과 원문 읽기를 확인했지만 목록에서는 확인하지 못했습니다. 이번 `logo-design`은 파일 설치와 목록 발견을 별도로 확인합니다. 실제 호출과 결과물의 품질은 아직 검증하지 않았으며, Stitch 인증·MCP 연결이나 CLI 실행은 파일 설치와 별도로 확인합니다.

Refero의 내장 자료와 조사 절차는 계정 없이 읽을 수 있으며 실시간 서비스는 유료 요금제·OAuth·MCP 연결이 필요합니다. 이번에 서비스는 연결하지 않았습니다. `prototype`과 `explain-interface`는 사용자가 명시적으로 요청할 때 사용하며, 한글 타이포그래피 적합성과 실제 품질 개선은 미검증입니다.

한 작업에는 주로 쓸 스킬 하나를 정하고, 필요한 사전 조사·보조 스킬을 함께 씁니다. HTML·CSS·클라이언트 JavaScript 작업에 `modern-web-guidance`를 적용할 때는 구현 전에 관련 지침을 먼저 조회합니다. 플러그인이 아니라 `플러그인:스킬` 단위로 적습니다. 자세한 기준, 부딪히는 스킬과 훅, 근거는 [Playbook](docs/Plugin%20Playbook.md)에 있습니다.

| 영역 | 먼저 쓰는 스킬 | 함께 비교하는 스킬 |
|---|---|---|
| 개발 절차 | [superpowers](https://github.com/obra/superpowers)`:writing-plans`, `:test-driven-development` | `ponytail:ponytail`, `caveman:lean-build` |
| 과설계 방지 | [ponytail](https://github.com/DietrichGebert/ponytail)`:ponytail` (lite) | `caveman:lean-build` |
| 랜딩 페이지 디자인 | [taste-skill](https://github.com/Leonxlnx/taste-skill)`:design-taste-frontend` | `frontend-design:frontend-design`, `impeccable:impeccable`, `ui-ux-pro-max:ui-ux-pro-max` |
| 제품 UI 디자인 | [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)`:ui-ux-pro-max` | `frontend-design:frontend-design` |
| UI 점검과 다듬기 | [impeccable](https://github.com/pbakaus/impeccable)`:impeccable` | — |
| 시장 전략 | `gtm-planner:positioning` | `product-management:brainstorm` |
| 마케팅 실행 | [marketingskills](https://github.com/coreyhaines31/marketingskills)`:launch`, `:copywriting` 등 | `marketing:campaign-plan`, `marketing:draft-content` (Anthropic) |
| 코드 리뷰 | `/code-review` | `review-council:review-council`, `caveman:caveman-review` |
| 한국어 문서 | [fluent-korean](https://github.com/snflkd/fluent-korean) (출력 스타일), `side-skills:writing-clear-korean` | [im-not-ai](https://github.com/epoko77-ai/im-not-ai)`:humanize-korean` |
| 영어 문구 | `writing-quality:writing-enforcer` | `marketing-skills:copy-editing` |

<br>

## 제작과 검토에 배치하는 기준

| 역할 | 스킬 | 담당 전문가와 범위 |
|---|---|---|
| 제작 | `stitch::generate-design`, `stitch::extract-design-md`, `stitch::react-components`, `taste-design`, `prototype`, `build-design`, `animate` | 디자인·디자인 시스템·프런트엔드·프로토타입 전문가가 화면, 문서, 구현과 시안을 만듭니다 |
| 검토·분석 | `web-quality-audit`, `web-design-guidelines`, `better-interface`, `interface-review`, `explain-interface`, `break-ui`, `review-animations` | 품질·UI 검토·레퍼런스 분석 전문가가 근거와 수정안을 보고합니다. `break-ui`는 검증용 화면·데이터를 만들지만 제품 수정은 별도 요청으로 구분합니다 |
| 제작과 검토 양쪽 | `fixing-motion-performance`, `refero-design`, `emil-design-eng`, `better-ui`, `better-typography`, `apple-design`, `frontend-ui-engineering`, `better-colors`, `better-layout`, `accessibility`, `better-accessibility` | 분야별 실무 전문가가 구현·수정 또는 검토를 맡습니다. 검토만 요청받으면 보고 범위를 지킵니다 |
| 발상·탐색 | `brainstorming` (jwynia/agent-skills), `creative-ideation`, `product-brainstorming` | 발상 지원·창의 기획·제품 기획 전문가가 요청에 맞는 한 방법으로 확장·선별·검증 과제를 정리합니다 |
| 로고 제작과 비평 | `logo-design` | Design·Redesign·System·Assets는 제작 전문가, Critique는 독립 검토 전문가가 맡습니다. Design·Redesign은 세 안을 먼저 보여 주고 선택·키트 동의 뒤 확장합니다 |
| 제작 전 참고 | `modern-web-guidance` | 프런트엔드 전문가가 구현·검토에 필요한 최신 웹 플랫폼 지침을 먼저 조회합니다 |

제작 담당은 요구 사항·레퍼런스·기존 디자인 시스템을 근거로 결과물을 만듭니다. 검토 담당은 검토 범위, 코드 위치·화면 상태·측정 등 근거, 사용자 영향에 따른 우선순위, 구체적인 수정안과 확인하지 못한 항목을 남깁니다. 검토만 요청받은 작업은 보고·인계까지 진행하고, 수정이 요청되면 구현 담당이 반영한 뒤 관련 항목을 다시 확인합니다. 읽기 전용 검토 스킬은 수정 단계의 지침으로 바꾸지 않습니다.

모션 제작은 `animate`, 명시적으로 요청한 모션 검토는 `review-animations`, 끊김과 렌더링 비용 진단은 `fixing-motion-performance`로 나눕니다. 코드에서 예상한 위험과 실제 브라우저에서 확인한 체감·측정을 구분합니다.

전체 화면은 `better-interface`, 변경이 만든 회귀는 명시 요청으로 `interface-review`, 규칙 대조는 `web-design-guidelines`를 선택합니다. 색·레이아웃·타이포그래피·접근성의 좁은 진단은 종합 검토를 보완합니다. 같은 범위의 중복 보고를 피하고 특히 두 접근성 스킬은 목적에 맞는 하나를 주로 사용합니다.

<br>

## 아이디어를 탐색할 때

막힌 생각이나 기존 씨앗을 사용자와 함께 넓힐 때는 jwynia의 `brainstorming`, 새로운 방향을 방법론으로 탐색할 때는 `creative-ideation`, 제품 문제와 대안·가정을 대화로 살필 때는 `product-brainstorming`을 먼저 선택합니다. 예를 들어 “늘 비슷한 앱 아이디어만 나온다”는 발상 확장, “이 재료로 뜻밖의 무언가를 만들고 싶다”는 창의 방법 선택, “가입 이탈에서 무엇부터 풀까”는 제품 문제 탐색에 해당합니다.

발산 후에는 후보를 선별하고 가장 큰 미지수를 조사·작은 실험으로 확인합니다. 선택한 기능의 구현 설계는 기존 `superpowers:brainstorming`으로 이어갈 수 있습니다. 같은 이름인 jwynia 스킬과 출처를 구분합니다. 기존 Claude의 `product-management:brainstorm` 명령과 Codex 개인 스킬도 구분하며, 상세 조건은 [Skills](docs/Skills.md#아이디어-발상과-제품-탐색)에 기록합니다.

<br>

## 로고를 만들거나 비평할 때

`logo-design`은 새 로고·리디자인·브랜드 시스템·자산 제작과 Critique 모드를 제공합니다. 제작 담당과 독립 비평 담당을 나누고 개념 세 안을 먼저 비교한 뒤 사용자가 선택하고 동의하면 전체 키트를 만듭니다. 이번 설치는 로고 제작 실행까지 승인한 것이 아닙니다.

이번 심벌 중심 요청의 예시는 “제품·고객·경쟁사를 이해한 뒤 비문자 심벌 세 안, 첫 시안에서 이니셜·워드마크 제외, 앱 아이콘·16px·헤더에서 확인”입니다. 모든 미래 로고를 같은 유형으로 제한하지 않습니다. 원문에는 워드마크 등 다양한 유형도 있으며 브리프에 맞게 선택합니다. 함께 보관한 실제 브랜드의 로고는 학습용 참고 자료이며 MIT로 재사용할 수 있는 자산이 아닙니다. [사용 조건과 출처](docs/Skills.md#logo-design-제작과-독립-비평)를 확인하세요.

<br>

## 자체 제작 스킬

직접 만든 스킬은 `side-skills` 플러그인으로 묶어 이 저장소에서 배포합니다.

| 스킬 | 하는 일 |
|---|---|
| [writing-concise-korean](plugins/side-skills/skills/writing-concise-korean/SKILL.md) | 한국어판 caveman입니다. 내용은 줄이되 조사와 어미는 지켜서, 짧게 써도 문장이 깨지지 않게 합니다 |
| [writing-clear-korean](plugins/side-skills/skills/writing-clear-korean/SKILL.md) | 사람이 읽는 글을 두 단계로 다룹니다. 먼저 이름과 표현을 비유나 줄여 만든 용어 없이 사실 그대로 씁니다("꺼 둠" 대신 "사용 중지"). 한국어 글이면 스캐너로 명사 나열, 영어 직역, 영어 문장 섞기, 번역투를 찾아 고칩니다 |

설치는 Claude Code에서 두 줄이면 됩니다.

```
/plugin marketplace add AidenLee0408/side-toolkit
/plugin install side-skills@side-toolkit
```

<br>

## 운영 방식

```mermaid
flowchart LR
    A[후보 발견] --> B[검토<br/>스킬 · 훅 · MCP · 외부 통신 · 라이선스]
    B -->|통과| C[설치<br/>시험 사용]
    B -->|탈락| X[제외]
    C --> D[프로젝트에서 사용]
    D --> E[이슈 기록<br/>Plugin Issues]
    D --> F[리포트<br/>Reports]
    E --> G[결정 변경<br/>Plugin Changelog]
    F --> G
    G --> H[기준 갱신<br/>Plugins · Playbook]
    H --> D
```

**규칙**

1. **설치하기 전에 검토합니다.** 스킬만 보지 않고 훅, MCP, 에이전트, 명령까지 모두 엽니다. 순서는 [Plugin Review](docs/Plugin%20Review.md)에 있고, 검토한 버전과 커밋은 [plugin-reviews.json](plugin-reviews.json)에 기록합니다.
2. **한 서비스는 한 번만 연결합니다.** 공식 플러그인이 있으면 플러그인을, 없으면 커넥터(MCP)를 씁니다.
3. **많이 설치하지 않습니다.** 스킬이 많을수록 토큰을 더 쓰고 엉뚱한 스킬이 불립니다. 지금 단계에 필요 없는 플러그인은 사용을 중지합니다.
4. **검증되지 않은 기준은 가설로 표시합니다.** Playbook의 기준은 실제 리포트가 두 번 이상 뒷받침하기 전까지 `가설`입니다.
5. **기록은 덧붙이기만 합니다.** Changelog와 Issues는 한 줄씩 아래로 쌓고, 지난 줄의 내용은 고치지 않습니다.

<br>

## 플러그인 점검 스크립트

`scripts/plugin-audit.py`는 이 컴퓨터에 설치된 플러그인을 점검합니다.

| 명령 | 하는 일 |
|---|---|
| `components` | 플러그인마다 들어 있는 스킬, 명령, 에이전트, 훅, MCP 서버를 설명과 함께 나열합니다. [Plugin Components](docs/Plugin%20Components.md) 문서를 이 명령으로 만듭니다 |
| `inventory` | 플러그인마다 스킬, 명령, 에이전트, 훅, MCP 서버, 출력 스타일을 표로 보여 줍니다. 훅이 실행하는 명령과 MCP의 연결 주소도 함께 나옵니다 |
| `conflicts` | 이름이 같은 스킬, 같은 일을 맡는 스킬, 설명이 많이 겹치는 스킬, 같은 시점에 지시를 넣는 훅, 여러 플러그인이 함께 연결하는 MCP 서버를 후보로 뽑습니다 |
| `drift` | 설치된 버전과 커밋이 검토 기록(`plugin-reviews.json`)과 다른 플러그인을 찾습니다. 검토하지 않은 업데이트를 잡아냅니다 |
| `scope` | 폴더마다 어떤 플러그인이 켜지는지 비교합니다 |
| `usage` | Claude Code 대화 기록에서 스킬, 명령, 에이전트, MCP 사용 횟수를 세고, 켜져 있지만 한 번도 쓰지 않은 플러그인을 보여 줍니다 |
| `summary` | 위 "한눈에 보기"의 숫자를 뽑습니다 |

```bash
python3 scripts/plugin-audit.py inventory --project ~/SideProjects/hub
python3 scripts/plugin-audit.py conflicts --project ~/SideProjects/hub
python3 scripts/plugin-audit.py drift --reviews plugin-reviews.json
python3 scripts/plugin-audit.py scope --projects ~/SideProjects/hub ~
python3 scripts/plugin-audit.py usage --root ~/SideProjects --since 2026-11-01
```

결과는 후보일 뿐입니다. 실제로 부딪히는지는 사람이 보고 [Playbook](docs/Plugin%20Playbook.md)에 정합니다. 첫 충돌 검사 결과는 [리포트](reports/2026-10-27%20%EC%B6%A9%EB%8F%8C%20%EA%B2%80%EC%82%AC.md)에 있습니다.

<br>

## 내 환경에 가져다 쓰기

- 플러그인 목록과 검토 메모는 [Plugins](docs/Plugins.md)의 표를 참고하면 됩니다. 설치 명령은 각 저장소의 README를 따르세요.
- 리포트 양식([_Template](reports/_Template.md)), 검토 순서([Plugin Review](docs/Plugin%20Review.md)), 점검 스크립트는 다른 프로젝트에서도 그대로 쓸 수 있습니다.
- 문서 안의 "(운영 허브 문서)" 표시는 공개하지 않은 개인 운영 문서를 가리킵니다.

<br>

## 이 저장소가 갱신되는 방식

원본은 개인 운영 허브에 있고, 주 1회 `scripts/sync-from-hub.sh`로 이 저장소에 반영합니다. 이 저장소에서 문서를 직접 고치지 않습니다.

이 저장소는 Claude Code 플러그인 마켓플레이스이기도 합니다. 직접 만든 스킬은 `plugins/side-skills/`에 추가합니다.
