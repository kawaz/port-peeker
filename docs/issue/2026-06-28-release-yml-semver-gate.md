---
title: release.yml semver gate を canonical pattern に合わせる (semver compare gate を新規追加)
status: open
category: request
created: 2026-06-28T20:00:35+09:00
last_read:
open_entered: 2026-06-28T20:00:35+09:00
wip_entered:
blocked_entered:
pending_entered:
discarded_entered:
resolved_entered:
discard_reason:
pending_reason:
close_reason:
blocked_by:
origin: bump-semver dogfood
---

# release.yml semver gate を canonical pattern に合わせる (semver compare gate を新規追加)

## 概要

本リポの release.yml に semver compare gate (version 大小比較) を新規追加する。

## 背景

bump-semver canonical (DR-0039) で release.yml の semver gate pattern が定義された。本リポの release.yml は semver compare gate が **一切無い** (= E 型、12 リポ audit 中で最弱)。kawaz/die dogfood で発覚した downgrade 事故型と同型のリスク。

## 現状 (release.yml L21-50 該当)

`gh release view` の重複確認 + semver regex 形式 check のみ、SemVer 大小比較が無い。version を後退させて push すると release が作成される。

## 修正方針

canonical pattern を新規追加:

```yaml
FAIL=0
if LATEST_REL=$(bump-semver vcs get latest-release --repository "$REPO" 2>/dev/null); then
  if ! bump-semver compare gt "$CURRENT" "$LATEST_REL" -qq; then
    echo "::error::..."; FAIL=1
  fi
fi
if LATEST_TAG=$(bump-semver vcs get latest-tag --include-prerelease --vcs git 2>/dev/null); then
  if ! bump-semver compare gt "$CURRENT" "$LATEST_TAG" -qq; then
    echo "::error::..."; FAIL=1
  fi
fi
[ "$FAIL" = "1" ] && exit 1
gh release view "v${CURRENT}" --repo "$REPO" >/dev/null 2>&1 || echo "changed=true" >> "$GITHUB_OUTPUT"
```

bump-semver install step も同時に追加要 (= 現状 install してない可能性)。

## 参考

- bump-semver の `.github/workflows/release.yml` (canonical 実装)
- bump-semver の docs/decisions/DR-0039-release-yml-semver-gate-pattern.md
- kawaz/die dogfood 報告: session 911732b3、2026-06-28

## 優先度

最優先 (= E 型、12 リポ中で最弱)。bump-semver v0.43.0 release 後に着手推奨。

## 受け入れ条件

- [ ] semver compare gate (latest-release / latest-tag 両方) が release.yml に追加されている
- [ ] bump-semver install step が存在する
- [ ] downgrade した VERSION で push すると CI が fail することを確認
