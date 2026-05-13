# 아키텍처

## 디렉토리 구조

```
config-repo/
├── README.md
├── package.json            (prettier devDep + 포맷 script 만)
├── abi/                    모든 컨트랙트 ABI (공통)
│   ├── <product-A>-minter.json
│   ├── <product-A>-viewer.json
│   ├── <event>.json
│   └── ...
├── common/                 cross-product 설정
│   ├── account.yaml        주요 운영 계정 주소
│   └── networks.yaml       chain RPC, chainId
├── <product-A>/            프로덕트별 설정 (예: 게임)
├── <product-B>/            (예: NFT 마켓플레이스)
├── <product-C>/            (예: DEX)
└── ...
```

## 한 저장소에 모으는 이유

여러 클라이언트가 같은 컨트랙트를 호출:
- 프론트엔드 (사용자 화면)
- 백엔드 API (read-only view 호출)
- 인덱서 (이벤트 listen)
- 외부 파트너 (분석/통계)

각 클라이언트가 자기 repo 에서 ABI 를 따로 관리하면 **버전 불일치**가 빠르게 발생 → 한 곳에서 sync.

## 클라이언트 측 import 패턴

### Submodule 방식
```bash
git submodule add https://github.com/<org>/<config-repo>.git config
```
- 장점: 단순. 어떤 언어든 사용 가능
- 단점: submodule 운영 부담 (init, update, commit pin)

### npm package 방식
`package.json` 에 `"name": "@<org>/contracts-config"` 추가 후 publish:
```bash
npm install @<org>/contracts-config
```
- 장점: JS/TS 클라이언트가 자연스러움. semver 로 호환성 관리
- 단점: npm 외 언어는 별도 방안 필요

### 단순 git clone + cron sync
```bash
git clone <config-repo>
# 매일 git pull 로 갱신
```
- 장점: 가장 단순
- 단점: 자동 sync 가드 없음 → 클라이언트 deploy 시 무엇이 최신인지 모호

## ABI 명명 규칙 (관찰)

`abi/` 안의 파일은 `<product>-<role>.json` 또는 `<feature>.json` 형태:
- `<product>-minter.json` — mint 권한 보유 컨트랙트
- `<product>-viewer.json` — read-only view 컨트랙트
- `<feature>.json` — 단일 기능 컨트랙트 (예: event log, attention 등)

이 명명이 일관되면 클라이언트 측 코드가:
```ts
import abi from `<config>/abi/${productName}-minter.json`;
```
와 같이 동적 lookup 가능.

## common/ 의 위치

`networks.yaml`:
```yaml
mainnet:
  chainId: 137
  rpc: https://...
testnet:
  chainId: 80001
  rpc: https://...
```

`account.yaml`:
```yaml
deployer: 0x...
treasury: 0x...
fee_collector: 0x...
```

→ 주요 주소를 코드에 hardcode 하지 않고 한 곳 참조.

## prettier 의 역할

```json
"scripts": {
  "prettier": "prettier --write --config ./.prettierrc ./abi/*.json ./<product-A>/*.yaml ./common/*.yaml ./<product-B>/*.yaml"
}
```

다수의 사람이 PR 을 올려 ABI / 설정을 수정 → 포맷 일관성 자동 유지. CI 에서 `prettier --check` 로 강제하는 패턴이 일반적.

## 변경 흐름

```
컨트랙트 배포 (별도 repo)
    │  새 ABI 파일 생성
    ▼
config-repo 에 ABI 추가 PR
    │  prettier --check + review
    ▼
merge → 새 git tag (예: v1.4.0)
    │
    ▼
클라이언트 측에서 submodule update / npm version bump
```
