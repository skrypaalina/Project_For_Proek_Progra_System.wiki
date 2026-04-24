# Use Cases

## 2.1 Diagram

> *Тут згодом можна буде вставити картинку вашої UML Use Case діаграми. 

**Actors:**
* **Administrator** — manages the movie catalog, showtimes, theaters, and prices.
* **Customer** — authorized user; books tickets, purchases items, earns/redeems rewards.
* **Guest** — Unauthorized visitor; viewing the poster and schedule.
* **Payment System** — external component (API); processes transactions.

## 2.2 Use Case List

| UC # | Name | Actor(s) |
| :--- | :--- | :--- |
| UC-01 | View movie catalog and schedule | Guest, Customer, Administrator |
| UC-02 | Log in / Register to the system | Guest, Customer, Administrator |
| UC-03 | Select seats via interactive map | Customer |
| UC-04 | Pay for tickets online (card or bonuses) | Customer, Payment System |
| UC-05 | Manage movie catalog and sessions | Administrator |
| UC-06 | Book entire hall for private event | Customer |
| UC-07 | Prevent double booking (conflict resolution) | System |