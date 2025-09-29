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

### API Type Selection

HealthPal uses a **REST API** to expose backend services. REST is chosen because it is **simple, well-understood, and works seamlessly with raw SQL queries** in Node.js. Each endpoint corresponds to a specific resource, and standard HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) are used for operations. This approach ensures maintainability, clear documentation, and straightforward integration with the frontend, while still allowing the platform to scale and handle complex operations.

| Feature            | Advantage |
|-------------------|-----------|
| Simplicity         | Easy to implement with raw SQL queries |
| Standardization    | Uses well-known HTTP methods and resource conventions |
| Documentation      | Compatible with tools like Swagger or Postman |
| Maintainability    | Clear separation of resources and endpoints |


### Version Control

HealthPal uses **GitHub** for version control to manage team collaboration and track the project history. The repository is organized with a **main branch** for stable production-ready code, and **feature branches** for independent module development. All merges to the main branch are performed via **pull requests** to allow for code review and discussion. Descriptive commit messages and atomic commits are used to ensure clarity in the project history, while tags may be applied to mark major milestones.

### API Documentation

For HealthPal, we use **Swagger** to document the REST API. Swagger provides **interactive, professional-quality documentation**, allowing users and developers to explore API endpoints and try requests directly in the browser. It supports the **OpenAPI specification**, ensuring that documentation stays synchronized with the code as the project evolves. Using Swagger also helps maintain clarity for reviewers and team members while giving the team an opportunity to learn a widely-used industry tool.

