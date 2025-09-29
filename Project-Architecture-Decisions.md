### Backend Framework Selection

Our team chose **Node.js with Express.js** for the HealthPal backend due to its ability to handle **highly concurrent I/O operations**, support for **rapid development**, and flexibility for writing **raw SQL queries** with MySQL. The team’s familiarity with Node.js also ensures maintainability and efficient implementation of the platform’s features.

| Quality Attribute | Node.js Advantage |
|-----------------|-----------------|
| Scalability      | Efficient asynchronous I/O for many concurrent users |
| Development Speed| Fast prototyping and flexibility for feature implementation |
| Team Expertise   | All team members are experienced with Node.js |
| SQL Control      | Full control over raw SQL queries for database operations |

### Database Selection

HealthPal uses **MySQL** as the relational database to ensure **data consistency and integrity** for sensitive records like patients, consultations, and donations. Its relational structure supports clear relationships between entities and allows writing **raw SQL queries by hand**. The schema is **normalized**, with primary and foreign keys, indexes, and transactions where needed. Node.js will interact with MySQL using the `mysql2` library for full control over database operations.

| Feature            | Advantage |
|-------------------|-----------|
| Data Integrity     | Accurate patient and donation records |
| Relational Design  | Clear entity relationships |
| Raw SQL Control    | Full control over queries |
| Transactions       | Safe multi-table operations |
