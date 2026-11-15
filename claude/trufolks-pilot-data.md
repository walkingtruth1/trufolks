# TruFolks pilot data: what we still need

Status as of 14 Nov 2026 (staging `4c4beed`, fix PR #6). Nothing below has been entered on
staging or production. Every entry must come from a real, consenting reviewer with their
own receipt. Do not fill these with sample text, guessed URLs or stock photos.

## 1. Owala FreeSip 24 oz, Low-Key: MISSING

| Field | Value | Status |
|---|---|---|
| Brand / model / size | Owala FreeSip, 24 oz | Known |
| Colourway (variant) | Low-Key | Known |
| Category | Water bottles (drinkware) | Confirm with the reviewer |
| Exact seller URL | The product page where the reviewer actually bought this colourway | **Missing.** Get it from the reviewer's receipt or order email. |
| Reviewer | A real member who bought it | **Missing** |
| Receipt / proof | The reviewer's own receipt photo, uploaded in Add a review | **Missing** |
| Review text and rating | Written by the reviewer | **Missing** |
| Photo | Taken by the reviewer, or one we have written permission to use | **Missing** |
| Consent | The reviewer agrees to the review being public and featured in the pilot | **Missing** |

Expected product URL once approved: `/products/owala-freesip-24-oz…` (the slug is set when the
catalog record is approved in `/admin/catalog`). Until then, that URL correctly shows "This
product page isn't available".

## 2. Heat pump installation (service): MISSING

| Field | Value | Status |
|---|---|---|
| Service | One completed heat pump installation | Known |
| Provider | The actual installer | **Missing** |
| Seller link | The provider's own estimate or quote page, not a directory listing | **Missing** |
| Reviewer | The homeowner who had it installed | **Missing** |
| Proof | Their invoice or receipt for the completed job | **Missing** |
| Review text and rating | Written by the homeowner | **Missing** |
| Photo | Taken by the homeowner, or used with written permission | **Missing** |
| Consent | As above | **Missing** |

## 3. Hario V60 QA fixture: test data, not pilot data

- The Hario V60 02 Ceramic Dripper entries on staging and in local QA were made by QA accounts
  (`qa-*@example.test`) to test the gallery and product pages. They are **test data**.
- On staging (checked 15 Nov 2026 in `/admin/catalog`), the record is "Hario V60 02 White" with
  seller **QA Preview Seller** and URL `https://shop.example.com/qa-preview-hario-v60-02-white`.
  Both the seller name and the reserved `example.com` domain mark it as test data. It is the
  only record in the staging catalog; there is no Owala or heat pump record.
- They must never be counted as pilot reviews, shown to customers as real, or carried to
  production.
- The Home page example still (Hario V60 pour-over) is labelled "Example · Product" by design.

## 4. Sponsorship and partnership checks: PENDING

The paid, reward and offer disclosures, Shop offers and merchant-funded rewards stay
**pending** until a real participating merchant has signed up. Don't mark them passed using
QA merchants or test offers.

## How to enter a pilot record (once we have it)

1. The reviewer signs up on the target environment and adds the review through **Add a review**,
   with their own receipt (the TruFolks code is optional).
2. The approver approves the purchase, then the product details, in `/admin/catalog`, using the
   exact seller URL above.
3. The reviewer pins it in **Edit and share** if it should appear in their Top 5.
4. Log the entry in the Change Log.
