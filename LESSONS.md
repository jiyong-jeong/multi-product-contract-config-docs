# 배운 점

> 중앙 컨트랙트 설정 저장소 운영의 일반 함정.

## 버전 관리 함정

### 모든 클라이언트가 동시 업데이트하지 않음
새 ABI 가 merge 되어도, 프론트엔드 / 백엔드 / 인덱서 가 각자 다른 시점에 sync. 어느 한 쪽이 옛 ABI 로 호출하면 decoding 실패.

→ 권장:
- semver + breaking change 시 메이저 버전 점프
- CHANGELOG.md 에 어떤 method signature 가 변경됐는지 명시
- 호환성 가능한 변경은 minor / patch

### Submodule pin 불일치
A 클라이언트는 config @ commit X, B 클라이언트는 commit Y → 두 클라이언트가 다른 ABI 사용. 운영 사고로 자주 표면화.

→ 권장: 클라이언트의 CI 가 submodule commit hash 출력 + 운영 환경에서 일치 검증.

### 옛 ABI 삭제의 위험
컨트랙트가 deprecated 되어도 ABI 삭제는 위험. 옛 사용자가 여전히 옛 컨트랙트 호출 중일 수 있다. 삭제 대신 `deprecated/` 하위 디렉토리로 이동 권장.

## 멀티-프로덕트 함정

### `common/` 와 product-specific 의 경계 모호
한 운영 계정이 모든 프로덕트에 공통? 아니면 프로덕트별 별도 deployer? — 경계 결정이 늦으면 common/account.yaml 이 비대해지거나 중복.

→ 권장: common 은 진짜 cross-product 인 것만. 프로덕트 specific 은 자기 디렉토리에.

### 환경별 (mainnet/testnet) 설정의 분리
한 yaml 안에 mainnet/testnet 을 두는가, 별도 파일?

```yaml
# 한 파일 패턴
mainnet:
  contract: 0xabc...
testnet:
  contract: 0xdef...
```
vs
```
networks/mainnet/contracts.yaml
networks/testnet/contracts.yaml
```

전자가 단순, 후자가 명확. 사람 실수(잘못된 환경 ABI 참조)를 줄이려면 후자.

## prettier / 포맷 함정

### CI 에서 `prettier --check` 강제 안 하면 의미 없음
로컬에서 `prettier --write` 만 권장하면 PR 마다 다른 포맷 → diff 가 의미 변경 + 포맷 변경 섞임 → 리뷰 어려움.

→ 권장: pre-commit hook 또는 CI 의 `prettier --check`.

### `.prettierrc` 의 버전 핀
prettier 메이저 업데이트 시 포맷 결과 달라짐 → 전체 파일이 한 PR 에서 reformat. 의도된 거라면 OK 이지만 노이즈.

→ 권장: `package.json` 에 prettier 버전 정확히 핀 (`prettier: 2.5.1` like).

## 보안 함정

### account.yaml 에 private key 가 들어가면 안 됨
주소 (address) 만 OK. private key 는 절대. 명백해 보이지만 사고 사례 다수.

→ git pre-receive hook 또는 secret scanner (gitleaks, trufflehog).

### CI 에 read-only 토큰만
config repo 의 GitHub token 이 write 권한이면 누구나 ABI 변조 가능. 클라이언트 CI 의 토큰은 read-only.

## 일반화 가능한 교훈

1. **중앙화의 장점은 일관성, 비용은 변경 sync** — semver + CHANGELOG 가 비용을 낮춤
2. **deprecated 는 삭제 아닌 격리** — 호환성을 시간 차원으로 분리
3. **포맷은 CI 강제 안 하면 깨진다** — pre-commit / CI check 필수
4. **address 와 key 의 경계** — 한 파일에 섞으면 사고

---

> TODO: 본 config 저장소의 실제 운영 사건/교훈 추가.
