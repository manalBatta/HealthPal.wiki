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
