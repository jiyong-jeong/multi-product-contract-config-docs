# 스택

## 저장소 자체

- **순수 JSON / YAML** — 파싱 도구가 어디서나 표준
- **prettier** — 포맷 일관성 강제 (devDependency 만 필요)
- **git** — 버전 관리 + tag

별도 빌드 단계 없음. clone 한 그대로 클라이언트가 사용.

## 배포 옵션

| 방식 | 장점 | 단점 |
|---|---|---|
| Git submodule | 단순. 어떤 언어든 OK | submodule 운영 부담 |
| npm package | JS/TS 클라이언트 자연 | 비-JS 클라이언트는 별도 |
| 단순 git clone + cron | 가장 단순 | sync 가시성 약함 |
| 직접 HTTP 서빙 (S3 + CloudFront) | 클라이언트 무관 | 캐시 무효화 부담 |

## 클라이언트 측 import 패턴

### TypeScript
```ts
import abi from "@<org>/contracts-config/abi/<contract>.json";
import networks from "@<org>/contracts-config/common/networks.yaml";
```

### Python
```python
import json, yaml
from pathlib import Path

abi = json.loads(Path("config/abi/<contract>.json").read_text())
networks = yaml.safe_load(Path("config/common/networks.yaml").read_text())
```

### Go
```go
import _ "embed"

//go:embed config/abi/<contract>.json
var contractABI []byte
```

## 포맷 도구

- **prettier** — JSON, YAML, Markdown 모두 지원
- **`.prettierrc`** 의 권장 옵션:
  ```json
  {
    "tabWidth": 2,
    "useTabs": false,
    "singleQuote": false,
    "printWidth": 100
  }
  ```

## CI 권장 흐름

```yaml
# .github/workflows/check.yml
name: check
on: [pull_request]
jobs:
  format:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run prettier -- --check
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          # ABI JSON 유효성
          for f in abi/*.json; do
            jq empty "$f" || exit 1
          done
          # YAML 유효성
          for f in common/*.yaml */*.yaml; do
            yq empty "$f" || exit 1
          done
```

## 관련 / 대안 패턴

| 도구 | 비고 |
|---|---|
| **wagmi cli** | TypeScript ABI 코드 자동 생성 (typechain 의 wagmi 버전) |
| **ethers-cli** | TypeScript types 생성 |
| **abigen** (Go) | Solidity ABI → Go binding |
| **typechain** | Solidity ABI → TS types |

이 도구들은 ABI 를 받아 강한 타입 binding 을 생성. config 저장소 + binding 생성 도구의 조합이 통상.

## 보안 / 운영 도구

- **gitleaks** / **trufflehog** — secret 자동 스캔
- **GitHub branch protection** — main 직접 push 금지, PR + 리뷰 필수
- **CODEOWNERS** — 어떤 디렉토리는 어떤 팀만 변경 가능
- **GitHub Actions OIDC** — npm publish 시 토큰 대신 OIDC
