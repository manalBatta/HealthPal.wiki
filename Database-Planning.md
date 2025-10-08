### Inclusion of `specialty` in the `consultations` Table

#### Background
The `users` table contains a `specialty` field representing the doctor's area of expertise (e.g., pediatrics, mental health). This attribute is generally static and tied to the doctor's profile.

#### Reasoning for Including `specialty` in `consultations`
- **Historical Accuracy:**  
  Storing the specialty on a per-consultation basis ensures that each appointment records the exact medical specialty relevant to that session. This is important because:
  - Doctors may have multiple specialties or change their specialty over time.
  - A consultation might cover a different specialty than the doctor's main one.

- **Query Efficiency:**  
  Including `specialty` directly in the `consultations` table allows for faster and simpler queries when filtering consultations by specialty, avoiding joins with the `users` table.

- **Flexibility:**  
  Some consultations may involve multiple specialties or referrals. Capturing specialty per consultation provides greater flexibility and clarity in representing such cases.


### Messaging System Implementation Decision

#### Overview
For the HealthPal platform, we decided to implement a custom messaging system to enable communication between doctors and patients. This decision supports our goal of maintaining full control over data storage, privacy, and feature customization.

#### Storage and Backend
- Messages will be stored in our MySQL database to ensure data consistency and integrity.
- A RESTful API will handle sending and fetching messages between users.

#### Real-Time Communication
- To provide real-time messaging functionality without relying on external services, we will use **WebSockets**, specifically leveraging the **Socket.io** library within our Node.js backend.
- WebSockets allow persistent, bidirectional communication between client and server, enabling instant message delivery and reception.

#### Reasons for Building In-House
- Full control over messaging data and flow.
- Learning opportunity to implement real-time features.
- Avoid reliance on third-party services such as Firebase, which may add complexity or cost.
- Flexibility to customize features according to project needs.