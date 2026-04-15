# Use Cases

## 2.1 Diagram

> *Тут згодом можна буде вставити картинку вашої UML Use Case діаграми. Для цього просто перетягніть файл зображення у вікно редагування цієї сторінки.*
> `![Use Case Diagram](посилання_на_картинку)`

**Actors:**
* **Administrator** — керує каталогом фільмів, розкладом сеансів, залами та цінами.
* **Customer** — авторизований користувач; бронює квитки, купує товари, накопичує/витрачає бонуси.
* **Guest** — неавторизований відвідувач; переглядає афішу та розклад.
* **Payment System** — зовнішній актор (API); обробляє транзакції.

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