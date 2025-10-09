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


### Consultation Handling Workflow

how consultations are scheduled, managed, and completed between patients and doctors?

#### 1. Consultation Slots

- Doctors create available slots in the system (`consultation_slots` table) with:
  - `start_datetime` and `end_datetime`
  - `is_booked` flag (default `false`)  
- Each slot represents a potential time for a patient to book a consultation.

#### 2. Booking a Consultation


1. Patient views available slots for a doctor.
2. Patient selects a slot and requests a consultation.
3. The system:
   - Links the consultation to the selected slot (`consultation_slot_id` in `consultations` table)
   - Marks the slot as `is_booked = true`
   - Creates a consultation record with status `pending`.

#### 3. Doctor Confirmation...+63

- Doctor reviews pending consultations.

- Doctor can:
  - **Confirm** the consultation → status changes to `confirmed`
  - **Cancel** the consultation → status changes to `cancelled` and slot becomes available again

#### 4. During Consultation

- Mode of consultation is specified (`video`, `audio`, or `chat`) when booking.
- Messages can be exchanged in real-time via the `messages` table, linking:
  - `sender_id` (patient or doctor)  
  - `receiver_id`  
  - `consultation_id`  

#### 5. Completion

- After the consultation:
  - Doctor or system marks the consultation as `completed`.
  - Notes can be added for reference.
  - The slot remains linked to the consultation for historical tracking.

#### 6. Data Integrity

- **Slot Availability**:
  - A consultation cannot be booked on a slot that is already booked.
- **Audit Fields**:
  - `created_at` and `updated_at` track the lifecycle of consultations and slots.

### Low-Bandwidth Mode Implementation

All required fields to support low-bandwidth messaging :

- `messages.message_type` supports text, voice, image, and file messages.
- `messages.delivery_status` tracks message lifecycle (`sent`, `delivered`, `read`).
- `consultations.mode` specifies whether the consultation is audio, video, or chat.

#### Implementation Plan

The store-and-forward asynchronous messaging will be handled in the backend and client:

1. **Client-Side**
   - Detect network connectivity.
   - Queue messages locally if offline.
   - Retry sending queued messages when connection is restored.

2. **Backend**
   - Accept messages at any time and save in `messages` table.
   - Update `delivery_status` appropriately.

#### Benefits
- Supports asynchronous communication in low-bandwidth environments.
- Maintains full message history and delivery tracking.

### Treatment Requests Workflow

This document describes how doctor-generated treatment requests (notes, prescriptions, attachments) are handled for patients and donors.

#### 1. Doctor Generates Treatment Request

- The doctor creates a `treatment_requests` record for a patient.
- The request can be:
  - **Note:** Text instructions or recommendations.
  - **Prescription:** Medicine name, dosage, frequency, duration.
  - **Attachment Request:** Lab result, scan, or medical image required for the patient.
- `consultation_id` is optional; the request can be linked to a consultation or independent.

#### 2. Donation Process

- If the patient cannot afford medicine, lab tests, or scans:
  - Donors can view `treatment_requests` records requiring assistance.
  - Donors provide financial or material support to help the patient fulfill the requirements.
- Once a donor contributes, the `treatment_requests` record is marked as **donated** in the system.

#### 3. Patient Actions

- The patient receives financial or material support from donors.
- The patient then:
  - Obtains the medicine or completes the lab/scan.
  - Uploads any required files (e.g., lab results, scans) to the system treatment_request.
- Uploaded files are linked to the corresponding `treatment_requests` record so the doctor can continue the consultation.

#### 4. Doctor Review and Continuation

- The doctor reviews the uploaded files, prescriptions, or notes provided by the patient.
- The consultation or treatment plan continues as needed, based on the outputs provided.

#### 5. Archiving and Completion

- After the patient fulfills the requirements (medicine taken, files uploaded, tests completed), the `treatment_requests` record is:
  - Marked as **donated** (if supported by donors).  
  - Marked as **taken care of**.  
  - Archived to preserve a historical record.

#### 6. Data Integrity

- Each `treatment_requests` record must be linked to a valid **doctor** and **patient**.
- Optional linkage to a consultation ensures context without restricting general-purpose use.
- The system tracks all stages: creation, donation, patient fulfillment, doctor review, and archiving.
