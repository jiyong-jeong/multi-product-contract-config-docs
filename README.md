# 멀티-프로덕트 컨트랙트 설정 / ABI 중앙 저장소 — 노트

> 한 회사가 여러 web3 프로덕트(레이싱 게임, 마켓플레이스, DEX 등)를 운영할 때, 각 프로덕트의 **컨트랙트 ABI + 네트워크 / 계정 / 토큰 설정**을 한 곳에 모아 두는 패턴 정리. 프론트엔드, 백엔드, 인덱서가 공통 import 하는 형태. 관찰자 시점 문서.

**카테고리:** 멀티-프로덕트 web3 컨트랙트 설정 중앙 저장소
**스택:** 단순 JSON/YAML + prettier (배포 가능한 npm package 또는 git submodule)
**눈여겨볼 지점:**
- 각 프로덕트별 디렉토리 분리 (`<product-A>/`, `<product-B>/`, `<product-C>/`)
- `abi/` 가 공통, `common/` 에 networks/accounts 같은 cross-product 설정
- prettier 로 YAML/JSON 포맷 일관성 유지

## 목차

- [아키텍처](./ARCHITECTURE.md) — 멀티-프로덕트 설정의 디렉토리 분해
- [배운 점](./LESSONS.md) — 중앙 저장소 운영 함정
- [스택](./STACK.md) — 배포 방식 (npm, submodule, monorepo)
