# QA Portfolio — Postman (Restful Booker API)

Postman API testing workspace and environment configuration for practicing REST API workflows, variable chaining, and response checks against the **Restful Booker** sandbox API (`https://restful-booker.herokuapp.com`).

## Repository Structure

* `.postman/` — Postman workspace/metadata files
* `postman/` — Exported Postman collection and environment files[cite: 1]

## Environment Variables (`Restful Booker`)

* `baseUrl` — Base URL for the API (`https://restful-booker.herokuapp.com`)
* `token` — Auth token obtained from `/auth` for protected endpoints
* `bookingId` — Dynamically updated from `POST /booking` post-response scripts for chaining requests

> **Note:** Restful Booker is a shared public sandbox—booking IDs and test records can change or be reset across sessions and users.

## Current Coverage

* **`POST /booking`** — Creates a booking record from a JSON payload and updates `bookingId` in the active environment via post-response script (`pm.environment.set`).
* **`GET /booking/{{bookingId}}`** — Fetches a single booking record by ID.
* **`GET /booking` (filtered)** — Queries booking IDs using query parameters (such as `firstname` or `checkin`).

## Next Steps

* Add `PUT`, `PATCH`, and `DELETE` requests using `{{bookingId}}` and token authentication, along with additional status/body assertions.
* Re-export updated collection and environment JSON files to `master` as new requests and tests are added[cite: 1].

--- 17.12.2026

## Session Continuation — Restful Booker CRUD Validation & Collection Runner

Today's session focused on verifying end-to-end CRUD behavior against **Restful Booker** (`{{baseUrl}}`), debugging status codes and headers, and preparing the suite for sequential collection execution:

- **Full Update (`PUT /booking/{{bookingId}}`) & Sandbox Behavior:**
  - Verified that a `405 Method Not Allowed` on `PUT` in Restful Booker typically indicates a missing, deleted, or reset `bookingId` rather than a syntax issue with the `Cookie: token={{token}}` header (Postman's variable pill styling just adds visual spacing). Recreating a booking via `POST /booking` refreshes `{{bookingId}}` and restores `200 OK` responses.
  - Confirmed that removing/clearing the auth token causes protected requests (`PUT`) to return `403 Forbidden`.
- **Partial Update (`PATCH /booking/{{bookingId}}`) & Baseline Verification:**
  - Saved pre-update baseline fields (such as `lastname` and `bookingdates`) into environment variables and validated in **After response** (`pm.test` / `pm.expect`) that `PATCH` updates only targeted fields while leaving omitted fields unchanged.
  - Caught and fixed a `403 Forbidden` on `GET` caused by placing header-like keys (`Content-Type`, `Accept`, `Cookie`) in the URL query string instead of the **Headers** tab.
- **Delete (`DELETE /booking/{{bookingId}}`) & Token Lifecycle:**
  - Validated `DELETE` returning `201 Created` on a live booking, followed by `GET /booking/{{bookingId}}` returning `404 Not Found` to confirm backend removal.
  - Clarified that deleting a booking removes the booking record—not the auth `token` in the Postman environment or session on the server—and that `{{token}}` persists until overwritten via `POST /auth`, updated manually, or reset by the sandbox.
- **Collection Runner & Next Steps:**
  - Mapped out ordered collection execution (`POST /auth` → `POST /booking` → `GET` → `PUT` → `PATCH` → `DELETE` → follow-up `GET` asserting `404`) and noted handling the `"Couldn't load this collection"` tab retry/runner launch if Postman experiences a view/sync hiccup.
  - **Next up:** Add negative test assertions (`403` without auth / `404` for missing IDs), export updated collection and environment JSONs to `qa-portfolio-postman`, and transition into CLI/code-based automation (Newman, `pytest`, or Playwright).
