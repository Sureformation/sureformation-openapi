# Changelog

All notable changes to this package are documented here. The format follows Keep a Changelog; versions follow SemVer.

## 0.5.0 - 2026-12-14

- `POST /companies/{id}/refresh`: re-reads the register (Companies House or the CRO); 429 `too_many_refreshes` within 10 minutes, 503 `register_unavailable`, 422 `company_not_found`.
- `GET /companies/{id}/filings/B1/prefill` (Irish companies): every B1 `data` field with the value a new B1 starts from, read fresh from the CRO; 503 `register_unavailable`.
- New webhook event `company.updated`: the company resource plus `changed`, the fields that changed.
- Sandbox: stand-in Companies House (ST000001 to ST999999) and CRO (800000 to 899999, agents 700000 to 700099) registers answer imports, refreshes, agent look-ups and the B1 prefill.

## 0.4.0 - 2026-12-13

- `POST /sandbox/companies/{id}/simulate` (sandbox): `outcome` `claim_verified` (returns the company) or `claim_rejected` (204, the company is removed).
- `POST /sandbox/formations/{id}/simulate`: `incorporated_on` (YYYY-MM-DD, up to 3 years ago, with `incorporated` only) backdates the company and its first filing dates. Simulated Irish incorporations give officers test CRO relationship ids.
- Companies: each officer has `relationship_id` (Ireland) or `birth_month` and `birth_year` (UK).
- `POST /companies/{id}/service-requests`: a DS01 example and the strike-off refusal rules.

## 0.3.0 - 2026-12-11

- `GET /office-addresses`: the UK registered office and service addresses supplied with our address products (query `product`, `jurisdiction`).
- `GET /products`: each item has `addresses` (office address ids, or `null`).
- `PUT /formations/{id}/registered-office`: `use_office_service` and `office_address_id` in place of `registered_office`; formations return `company.office_address_id`.
- People create and update: `use_service_address_service` and `service_address_id`; people return `service_address_id`.

## 0.2.0 - 2026-12-11

- `GET /products`: packages carry `company_type`; services `null`.
- `GET /balance`: `balance` is always an integer (`0` when there is no balance yet).
- `POST /webhook-endpoints`: `enabled: true` is accepted on create (`false` is refused).
- `GET /name-check`: optional UK `company_type`; UK names can now be `invalid` (a prohibited word, characters the register rejects, a foreign ending such as "Inc" or "GmbH", or an ending that does not suit `company_type`), with the reason in `message`; UK `restricted_words[].consent_from` is filled when known; `PUT /formations/{id}/company` (Ireland) now checks a changed name on the CRO register.

## 0.1.0 - 2026-12-09

- First release: the OpenAPI 3.1 description of the Sure Formation Partner API (`/v1`), exported from the application.
- Irish signatures (`GET /formations/{id}/signatures`, `GET /filings/{id}/signature-pages`, `signature_collection`), `POST /companies/{id}/documents`, and the new webhook events.
