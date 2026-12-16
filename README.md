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
