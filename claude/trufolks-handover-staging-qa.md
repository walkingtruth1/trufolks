# TruFolks staging QA handoff (after Grok acceptance on `4c4beed`)

## Where things stand

| | |
|---|---|
| Staging commit Grok tested | `4c4beed92238cda37e5028186c8331da3558ff8a` (PR #4 + PR #5 merged) |
| Staging URL | `https://trufolks-git-staging-juice-7e54.vercel.app` (Vercel protected; use the share link from the handoff message) |
| Staging redeploy | Same commit, redeployed so the approver allowlist below applies |
| Fix PR | PR #6, `fix/product-loading-state` → `staging`, head `ec6cab29b545cf1ef411c612bc02323ee7ccc52d` |
| Fix preview | `https://trufolks-p2kseifsn-juice-7e54.vercel.app` (deployment `dpl_41WQY1R5pkB5Lf1Tuo3n6UfBG4Vq`) |
| Migration | None |

## 1. The "Loading…" report: reproduced and fixed

**Reproduced on staging `4c4beed`** (fresh signed-out Edge session, `/products/owala-freesip-24-oz`):

| Case | Before (staging) |
|---|---|
| Normal browser | Unavailable state after the page's script runs. No console errors, no failed requests. |
| Server-rendered HTML | Only "Loading…". |
| JavaScript off | "Loading…" for good |
| Product request never answers | "Loading…" for good |
| Request aborted, or HTTP 500 | "This product page isn't available" (the same as an unknown product, which is misleading) |

Vercel's runtime logs from Grok's test window had already expired (Hobby keeps one hour), so
the exact cause on Grok's side can't be confirmed. Its result matches the "never answers" and
"no JavaScript" cases.

**Fix (PR #6):** the product request times out after 15 s. A failed, rejected or unanswered
request shows "We couldn't load this product page" with **Try again** and **Go to Home**. Only
a definite `not_found` answer shows "This product page isn't available". A `<noscript>` note
says the page needs JavaScript.

**Retest:** the same script was run against the local dev server and the PR #6 preview
(production build).

| Case | After (preview) |
|---|---|
| Unknown product, 1440 and 390 | "This product page isn't available" |
| Request aborted, HTTP 500, or no answer | "We couldn't load this product page" |
| No answer, then Try again | Recovers to the real state |
| JavaScript off | "Loading…" plus the JavaScript note |
| Known product from a Top 5 link (local) | The linked review leads, and "Back to their profile" returns to the reviewer |
| Console | No errors |

Screenshots:
- `screenshots/v1.9/staging-repro-*.png` (before, on staging)
- `screenshots/v1.9/staging-fix/` (local)
- `screenshots/v1.9/staging-fix/preview/` (PR #6 preview)

**Checks:** 244/244 tests (3 new, for `withTimeout`), typecheck and build pass, and lint is
clean on the changed files.

The known-product check ran locally because the shared preview database has no pilot product
yet (see `claude/trufolks-pilot-data.md`). Codex can repeat it on staging once the reviewer
below has a public review with approved product details.

## 2. Dedicated staging accounts and receipt fixtures

All of them are in the shared preview database, so they work on staging and on PR previews.
The credentials are in `.qa-local/staging-accounts.json`, which is git-ignored and never
committed. That folder also has a saved signed-in browser state for each account.

| Role | Display name | Handle | Notes |
|---|---|---|---|
| Reviewer | QA Reviewer (staging test) | `qa-reviewer-staging-test-075f5f` | No reviews yet |
| Friend | QA Friend (staging test) | `qa-friend-staging-test-62d8c3` | Friends with the reviewer, through the real invite and accept flow |
| Approver | QA Approver (staging test) | `qa-approver-staging-test-6d7d89` | Listed in `TRUFOLKS_ADMIN_USER_IDS` for Preview, branch `staging` only |

**Receipt fixtures:** `.qa-local/receipts/staging-test-receipt-1.png` and `-2.png`. Each is
marked "TRUFOLKS STAGING QA · TEST RECEIPT · NOT A REAL PURCHASE".

**No TruFolks codes:** a code can only be made by a merchant with a funded offer, and
sponsorship stays pending until a real merchant joins. In v1.8 the code is optional, so the
receipt-to-public-review flow doesn't need one.

**Approver scope:** the allowlist applies on branch `staging` only, not on PR #6's preview. Run
the approval part on staging (now, or after PR #6 merges).

## 3. What Codex will verify

1. **Unknown product:** on the PR #6 preview (and on staging after merge), signed out, open
   `/products/owala-freesip-24-oz`. Expect "This product page isn't available", with no
   endless "Loading…". Optionally block or stall the product request to see "We couldn't load
   this product page" and Try again.
2. **Receipt to public review:** on staging:
   1. The reviewer adds a review with `staging-test-receipt-1.png`, with no code.
   2. The approver approves the purchase in `/admin/purchases`.
   3. The reviewer adds product details, and the approver approves them in `/admin/catalog`.
   4. The reviewer makes the profile public and pins the pick.
   5. Signed out, the review shows on the public profile and on the product page, and "Back to
      their profile" works.
   6. The friend sees Friends-only items; signed out, nobody does.
3. Leave all sponsorship, partnership and offer checks **pending**.

## Pilot data

Still missing, and not invented: the Owala FreeSip 24 oz in Low-Key with its exact seller URL,
and one completed heat pump installation with the provider's estimate page. Details and the
Hario test-data rule are in `claude/trufolks-pilot-data.md`.
