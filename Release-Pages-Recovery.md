> [!IMPORTANT]
> Historical draft preserved during an emergency stop. It is superseded by the verified recovery record in the main repository HANDOFF.md at 2f4fdda538501e9f9d0adb1f1fe576103d33739c. Do not publish this draft as current status.

# Release and Pages recovery

The delivery repair is integrated into `main` at [`31177f35d96a7c8f029ce9243365ed8f75198716`](https://github.com/Ding-Ding-Projects/material-designer/commit/31177f35d96a7c8f029ce9243365ed8f75198716).

The selector, image staging, release publication and Pages deployment now use one validated photo contract. The original catalog filename remains in the source URL; the renamed release attachment is bound to the same dish, byte count and SHA-256 digest. Release notes carry the twelve machine-readable markers consumed by Pages. Pages updates both intended installer links and version chips and validates the exact source-bound version and calendar-valid timestamp.

Native jq uses binary output for exact shell comparisons on Windows. Receipt reconciliation accepts both the base catalog tag and bounded suffixes, preserving owned draft and interrupted-publication recovery.

## Verified local evidence

- Independent Pages and offline selector fixtures passed at `e92591913`.
- Independent release-reconciliation fixture passed all 53 cases at `47b3176be`.
- Independent final Pages provenance fixture passed HTML population and seven negative identity/timestamp cases at `31177f35d`.
- Independent source review accepted the final candidate.
- These results do not claim installer execution or full interface validation.

## Hosted evidence

Hosted publication and deployment are pending. Attempt 1 completed packaging but stopped because its triggering administrator was absent from the supported exact publisher setting. Administrator permission was verified, `RELEASE_PUBLISHER_ALLOWLIST` was configured and read back, and attempt 2 resumed at the same source commit. Exact publisher and ownership checks remain active. The exact observed outcomes are recorded in [issue #17](https://github.com/Ding-Ding-Projects/material-designer/issues/17) and [release Discussion #5](https://github.com/Ding-Ding-Projects/material-designer/discussions/5).

- [Release run 34082212243](https://github.com/Ding-Ding-Projects/material-designer/actions/runs/34082212243)
- [Pages run 34082212208](https://github.com/Ding-Ding-Projects/material-designer/actions/runs/34082212208)
- [Verify run 34082212225](https://github.com/Ding-Ding-Projects/material-designer/actions/runs/34082212225)

The [canonical deployment documentation](https://github.com/Ding-Ding-Projects/material-designer/blob/31177f35d96a7c8f029ce9243365ed8f75198716/docs/site/pages-deployment.md) and [source handoff](https://github.com/Ding-Ding-Projects/material-designer/blob/31177f35d96a7c8f029ce9243365ed8f75198716/HANDOFF.md) remain the implementation record. Older wiki status statements are historical and do not establish current release or interface completeness.

## 粵語

發佈資料交接已統一：圖鑑來源 URL 同 release 附件各自驗證，再綁返同一個 dish、大小同 SHA-256。Pages 會更新兩個下載連結同版本標籤，並驗證來源版本同真實日曆時間。獨立本地測試同 source review 已通過，hosted 發佈同部署結果仍待記錄；唔代表完整介面或者安裝驗證已完成。