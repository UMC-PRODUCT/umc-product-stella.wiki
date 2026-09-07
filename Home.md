# Stella · API 커버리지 도구

> UMC PRODUCT 서버 OpenAPI 스펙과 클라이언트 코드베이스의 Moya Router 연결 상태를 추적하는 SwiftPM 도구. 레포: [UMC-PRODUCT/umc-product-stella](https://github.com/UMC-PRODUCT/umc-product-stella) · iOS 네트워크 레이어 규칙은 iOS 위키 [Networking](https://github.com/UMC-PRODUCT/umc-product-iOS/wiki/Networking) 참고.

## Stella란?

서버 OpenAPI 스펙에 정의된 엔드포인트 중 **클라이언트가 실제로 Moya Router로 연결한 것**이 얼마나 되는지를 측정합니다. "어떤 API가 아직 앱에 안 붙었는지", "각 엔드포인트의 담당자가 누구인지"를 스냅샷(`coverage.json`)과 HTML 리포트로 보여주는 커버리지 대시보드입니다.

- **두 산출물**
  - `apicov` — 스캔·비교·HTML 리포트를 수행하는 CLI
  - `stella` — 담당자 매핑을 편집하는 macOS GUI
- **패키지 루트 = 레포 루트** — 클론 직후 `swift build`. 별도 하위 디렉터리로 들어가지 않습니다.
- **요구 환경**: macOS 15+, Swift 6 툴체인 (`Package.swift`)
- **스냅샷 스키마**: `Sources/StellaCore/Snapshot/CoverageSnapshot.swift`

### 왜 별도 레포인가

원래 iOS 레포(`umc-product-iOS`)의 `Stella/` 하위 디렉터리였습니다. macOS 앱(`umc-product-macOS`)을 개발하면서 같은 도구를 두 소비자가 공유해야 해서 독립 레포로 분리했습니다.

이 레포는 **도구만 소유**합니다. 커버리지 스캔 워크플로·서버 시크릿·GitHub Pages 는 소비자 레포가 각자 가집니다. 리포트도 소비자별로 나옵니다 ([CI](#ci--소비자-레포가-소유한다) 참고).

### 레포 구조

```
Package.swift                 SwiftPM 매니페스트 (레포 루트)
Sources/StellaCore/           스캐너·매처·OpenAPI 파서·스냅샷 (라이브러리)
Sources/apicov/               CLI (scan · diff · report)
Sources/StellaApp/            macOS GUI (`stella`)
Sources/StellaTestSupport/    테스트 헬퍼 (샌드박스 git 레포, URL 스텁)
Tests/                        StellaCoreTests · apicovTests · StellaAppTests
Fixtures/                     테스트 리소스 (MiniOpenAPI.json · MiniRepo · 픽스처 yml)
authors.yml · owners.yml · overrides.yml   운영 매핑 (git 커밋)
*.yml.example                 매핑 파일 템플릿
scripts/build-app.sh          `.app` 번들 패키징
```

## 소비자 레포

| 레포 | 상태 | 비고 |
|------|------|------|
| [`umc-product-iOS`](https://github.com/UMC-PRODUCT/umc-product-iOS) | 지원 | `--app-product`(레거시 `AppProduct/`) · `--umc-app`(Tuist `UMCApp/`) 두 프로젝트를 스캔. Router 파일 glob 은 각각 `**/Router/*Router.swift` · `**/Data/Sources/*Router.swift` |
| [`umc-product-macOS`](https://github.com/UMC-PRODUCT/umc-product-macOS) | **미지원** | 아래 선행 작업이 끝나야 스캔 가능 |

**macOS 스캔이 안 되는 이유와 선행 작업**

- 코어의 `ProjectInput`(`Sources/StellaCore/Pipeline/ScanConfig.swift:3`)은 `key`/`displayName`/`rootPath`/`routerGlobs` 를 받는 범용 구조라 프로젝트 종류를 가리지 않습니다.
- 그런데 CLI 는 `--app-product` / `--umc-app` 두 플래그만 받고(`Sources/apicov/Commands/ScanCommand.swift:24-27`), 각각 `ProjectInput.appProduct` / `.umcApp` 편의 생성자에 고정된 glob 을 씁니다(`ScanConfig.swift:16-32`).
- 따라서 macOS 레포를 스캔하려면 **이 플래그를 프로젝트 key·루트 경로·Router glob 을 임의 개수 받는 형태로 일반화**하는 작업이 먼저 필요합니다. GUI 의 스캔 폼(`Sources/StellaApp/ScanFormView.swift:129-137`)도 같은 두 프로젝트로 고정돼 있어 함께 손봐야 합니다.

## 빠른 시작

소비자 레포가 이 레포의 **형제 디렉터리**에 클론돼 있다고 가정합니다 (`../umc-product-iOS`).

```bash
swift build
```

```bash
# 서버 인증 정보 (OpenAPI JSON 을 받아올 때 Basic Auth 로 사용)
export UMC_API_USER=...
export UMC_API_PASS=...

swift run apicov scan \
  --openapi-url https://dev.api.umc.it.kr/docs-json \
  --auth-env UMC_API_USER:UMC_API_PASS \
  --app-product ../umc-product-iOS/AppProduct \
  --umc-app ../umc-product-iOS/UMCApp \
  --blame-root ../umc-product-iOS \
  --authors authors.yml \
  --overrides overrides.yml \
  --owners owners.yml \
  --out coverage.json
```

> 이미 받아둔 OpenAPI JSON 이 있으면 `--openapi-url` 대신 `--openapi-file /tmp/openapi.json` 을 씁니다. 이 경우 `--auth-env` 는 불필요합니다.

**경로 해석 규칙** (`Sources/apicov/Commands/ScanCommand.swift:106-120`)

- `--blame-root` 는 git blame 을 돌릴 레포 루트입니다. 생략하면 현재 디렉터리(= Stella 루트)가 되어 소비자 코드의 blame 을 얻을 수 없습니다. **항상 소비자 레포 루트를 넘깁니다.**
- `--app-product` / `--umc-app` 값이 `/` 나 `.` 으로 시작하면 현재 디렉터리 기준, 그렇지 않으면 `--blame-root` 기준으로 해석됩니다. 위 예시처럼 `../` 로 시작하는 상대 경로를 쓰거나, `--blame-root ../umc-product-iOS --app-product AppProduct` 처럼 써도 됩니다.
- `--authors` / `--overrides` / `--owners` / `--out` 은 항상 현재 디렉터리 기준입니다.

## 서브커맨드

| 명령 | 설명 |
|------|------|
| `apicov scan ...` | OpenAPI + 코드베이스를 스캔해 `coverage.json` 스냅샷 생성. `--app-product` / `--umc-app` 중 하나 이상 필수 |
| `apicov diff old.json new.json` | 두 스냅샷의 커버리지 변화를 비교해 stdout 출력 |
| `apicov report coverage.json --out coverage.html` | 자체 완결형 HTML 리포트 렌더링 (`--out` 생략 시 stdout) |
| `swift run stella` | 담당자 매핑 편집용 macOS GUI 실행 |

HTML 리포트 섹션 (`Sources/apicov/Output/HTMLReportFormatter.swift`): **프로젝트별 커버리지 · 담당자 · 담당자별 엔드포인트 · 엔드포인트 · 매치 안됨**.

## 매핑 YAML

같은 이름의 YAML 이 세 곳에 있는데 성격이 다릅니다. 헷갈리면 스캔이 매핑을 하나도 못 찾습니다.

| 위치 | 성격 | 비고 |
|------|------|------|
| 루트 `authors.yml` · `owners.yml` · `overrides.yml` | **운영본** | git 에 커밋. scan 시 `--authors` / `--owners` / `--overrides` 로 넘김. GUI 도 이 파일을 읽고 씀 |
| 루트 `*.yml.example` | 템플릿 | 파일 형식 참고용. 운영본이 없을 때 같은 이름으로 복사해 시작 |
| `Fixtures/` (`authors.yml` · `owners.yml` · `overrides.yml` · `MiniOpenAPI.json` · `MiniRepo/`) | **테스트 리소스** | `Package.swift:51,57` 이 `.copy("../../Fixtures")` 로 테스트 타겟에 번들. 여기를 고쳐도 실제 스캔 결과는 바뀌지 않음 |

> 분리 전에는 `authors.yml`/`owners.yml` 이 iOS 레포 `tools/api-coverage/` 에, `overrides.yml` 이 `Fixtures/` 에 흩어져 있어 CI 가 파일을 하나도 찾지 못했습니다. 지금은 셋 다 루트에 있습니다.

| 파일 | 역할 | 스키마 |
|------|------|--------|
| `overrides.yml` | 자동 매칭 실패 Router case 보정 | `overrides:` 배열. 각 항목은 `routerCase: Enum.case` + (`openAPI: {method, path}` 로 강제 매핑 **또는** `ignore: true` + `reason`) — `Sources/StellaCore/Matcher/OverridesLoader.swift` |
| `authors.yml` | git blame 이메일 → 표시명·GitHub username | `authors:` 배열, 항목은 `email` / `displayName` / `github` |
| `owners.yml` | 엔드포인트별/태그별 담당자 | `owners.tags: {태그: 이메일}` + `owners.endpoints: [{method, path, owner}]`. 엔드포인트 지정이 태그보다 우선(`Owners.email(for:tag:)`). 이메일은 `authors.yml` 로 표시명을 해석 |

### GUI ↔ owners.yml 동작

GUI 의 담당자 상태는 UserDefaults 에 살고 `owners.yml` / `authors.yml` 과 다음 규칙으로 오갑니다 (`Sources/StellaApp/ScanModel.swift`).

- **파일 → GUI**: 앱 시작 시, 그리고 스캔 폼에서 `authors.yml` / `owners.yml` 경로를 바꿀 때 파일을 읽어 GUI 상태를 덮어씁니다 (`loadOwnerYAMLFiles`, `ScanFormView.swift:143-150`). 스캔 실행이나 스냅샷 열기는 파일을 다시 읽지 않고 현재 GUI 매핑을 결과에 덧입힙니다 (`applyingManualOwners`).
- **GUI → 파일**: 폼에 경로가 설정돼 있다면 엔드포인트에 담당자를 지정하거나 작성자를 추가·삭제하는 **즉시** 해당 `owners.yml` / `authors.yml` 에 기록됩니다 (`assignOwner` · `upsertOwner` · `deleteOwner` → `saveOwnerYAMLFiles`). 경로가 비어 있으면 UserDefaults 에만 남습니다.
- **File → owners.yml 저장…** (⇧⌘S) 은 "다른 이름으로 저장"입니다. 저장 패널로 위치를 골라 내보내고 그 경로를 새 `owners.yml` 경로로 기억합니다 (`saveOwnersYAML`).
- 내보낼 때 기존 파일의 `tags:` 섹션은 보존하고 `endpoints:` 만 GUI 매핑으로 덮어씁니다 (`exportOwnersYAML`). `tags:` 는 손으로 편집하는 영역입니다.
- 팀·CI 가 보는 진실은 **git 에 커밋된 루트 `owners.yml`** 입니다. GUI 로 바꿨으면 커밋해야 반영됩니다.

**GUI 기본 경로 주의**: `ScanModel.init` 은 현재 디렉터리에서 위로 올라가며 `AppProduct/` 와 `UMCApp/` 이 함께 있는 폴더를 레포 루트로 추정하고 YAML 기본 경로를 `<루트>/Stella/*.yml` 로 잡습니다 (`ScanModel.swift:117-124, 292-307`). 이는 분리 전 배치라서 Stella 루트에서 `swift run stella` 를 띄우면 추정이 실패합니다. 첫 실행 시 스캔 폼에서 프로젝트·Blame 루트·YAML 경로를 직접 지정하면 UserDefaults 에 저장돼 다음 실행부터 유지됩니다.

### 외부(Third-party) API 처리

UMC OpenAPI 스펙에 없는 외부 서비스 API(SK TMap, KakaoMap, FCM 등)는 Router case 가 어떤 엔드포인트에도 매치되지 않아 `unmatchedRouterCases` 에 `no OpenAPI entry for …` 사유로 잡힙니다. 루트 `overrides.yml` 에 `ignore: true` 로 등록하면 경로 매칭을 건너뛰고 사유가 `ignored: <reason>` 으로 바뀝니다 (`Sources/StellaCore/Matcher/PathMatcher.swift:49-55`).

```yaml
overrides:
  - routerCase: TMapGeocodingRouter.geocode
    ignore: true
    reason: external API (SK TMap), not part of UMC OpenAPI
```

> `ignore` 는 항목을 리포트에서 **숨기지 않습니다.** 여전히 "매치 안됨" 섹션과 `unmatched` 집계에 남고, 사유만 "의도된 제외"로 표기됩니다. 실제 누락과 구분하는 용도입니다.

## macOS 앱 번들로 패키징

```bash
scripts/build-app.sh
open "dist/Stella.app"
```

- `swift build -c release --product stella` 후 `dist/Stella.app` 을 만듭니다. Finder 더블클릭 / Applications 드래그 가능 (`dist/` 는 `.gitignore` 대상)
- ad-hoc 서명만 들어가므로 다른 맥에서 처음 열 때는 **우클릭 → 열기** 가 필요합니다. 정식 배포에는 Apple Developer ID 서명 + notarization 이 별도로 필요합니다.
- `--no-build` 플래그로 기존 release 빌드 산출물을 재사용합니다.

## CI — 소비자 레포가 소유한다

이 레포에는 `.github/` 가 없습니다. 커버리지 스캔 워크플로는 **소비자 레포**에 있습니다. 소비자가 자기 시크릿·자기 GitHub Pages·자기 트리거로 잡을 돌리면서 Stella 를 빌드해 씁니다. 리포트는 소비자별로 따로 나옵니다.

### iOS — `umc-product-iOS/.github/workflows/api-coverage.yml`

- **트리거**: 매주 월요일 00:00 UTC · `develop` 푸시(Router 파일·워크플로 변경 시) · `workflow_dispatch`
- **러너**: `macos-26`, Xcode 26.4+ 선택
- **단계**
  1. iOS 레포를 `fetch-depth: 0` 으로 체크아웃 (엔드포인트별 작성자를 git blame 으로 뽑으므로 전체 히스토리가 필요)
  2. 이 레포를 `.stella/` 에 체크아웃 — 이후 모든 스텝의 작업 디렉터리가 `.stella` 라서 루트 매핑 YAML 3종이 그대로 픽업됩니다
  3. `swift build -c release --product apicov`
  4. `apicov scan` 으로 `coverage.json` 생성 — 서버 인증은 iOS 레포 시크릿 `UMC_API_USER` / `UMC_API_PASS`. `authors.yml` / `overrides.yml` / `owners.yml` 은 파일이 있을 때만 옵션을 붙임
  5. `apicov report` 로 `_site/index.html` 렌더링
  6. `coverage-snapshot` 아티팩트 업로드(30일 보관) + iOS 레포 GitHub Pages 배포

두 레포 모두 public 이라 크로스 레포 체크아웃에 토큰이 따로 필요하지 않습니다.

### 새 소비자 레포를 붙일 때

- 위 워크플로를 복사해 프로젝트 경로·glob 만 바꿉니다. `actions/checkout` 두 번(소비자 레포 `fetch-depth: 0` + 이 레포를 `.stella` 로)이 핵심입니다.
- 소비자 레포 Settings → Secrets and variables → Actions 에 `UMC_API_USER` / `UMC_API_PASS` 등록
- 소비자 레포 Settings → Pages 에서 source 를 **GitHub Actions** 로 설정

### macOS

macOS 레포용 워크플로는 아직 없습니다. [소비자 레포](#소비자-레포) 의 선행 작업(CLI 플래그 일반화)이 끝난 뒤 macOS 레포에 별도로 작성합니다.

---

**관련 문서**: iOS 위키 [Networking](https://github.com/UMC-PRODUCT/umc-product-iOS/wiki/Networking) · [Build & Run](https://github.com/UMC-PRODUCT/umc-product-iOS/wiki/Build-and-Run)
