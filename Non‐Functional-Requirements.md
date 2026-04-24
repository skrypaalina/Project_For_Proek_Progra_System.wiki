# 3. Non-Functional Requirements

## NFR Table

| # | Category | Requirement | Acceptance Criterion |
| :--- | :--- | :--- | :--- |
| NFR-01 | Reliability | The system must prevent attempts to double-book the same seat within a single session.  | A concurrent request from two or more users for the same resource succeeds for only one of them. This is verified by a unit test. |
| NFR-02 | Performance | The interactive map of the hall should load and render in less than 2 seconds. | Measured using Lighthouse / Chrome DevTools.  |
| NFR-03 | Usability | The booking and seat selection process should be user-friendly on mobile devices. | Manual testing on a mobile device emulator (screen width of 320px or more). |
| NFR-04 | Security | User passwords must be stored exclusively in hashed form (e.g., bcrypt). | Code review or verification of database records (Users table).|
| NFR-05 | Security | Card payment details are not stored in the cinema's database but are transmitted directly to the payment provider. | An architectural overview of the payment process. |
| NFR-06 | Data Integrity | Неоплачене бронювання повинно автоматично скасовуватися через 10 хвилин, звільняючи місця. | Unpaid reservations should be automatically canceled after 10 minutes, freeing up seats. |