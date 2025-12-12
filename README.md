<p align="center">
  <h2 align="center">Available</h2>
    <div align="center">
      <img width="320" height="320" alt="clock" src="https://github.com/user-attachments/assets/b4ca8f81-5c8b-4fca-9d40-1212d614dad6" />
    </div>
  <p align="center">No one reschedules on my watch</p>
</p>

### 1. Project overview
Our fellow students must contact the librarian via email, phone call, or message every time they wish to book a self-study room for their group of friends. As someone who uses this service frequently, I find it beneficial to create an automatic system that helps reduce repetitive tasks for the librarian when receiving booking requests and avoids overlapping with others.

### 2. Market research
Right now, there ain't any automatic system that runs on its own, but instead, the way it tracks the booking record was recording all of the requests in a simple spreadsheet. The student has to contact the librarian in charge and request a reservation via email, phone call, and message. We obtained this information by conducting a brief survey on our HCMUT campus, and here is what we found when asking how they were using the service.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/5c5a445d-f495-44b6-b9b8-03f626c6808e" />

The majority of people using the service regularly confirm that the only option to book a room is to contact that single librarian.
We also have a little fun discovery that a lot of others haven't used this service before (27.4%)

And here is how to librarian keeps track of the records:

<img width="528" height="399" alt="image" src="https://github.com/user-attachments/assets/30e2f47b-53cd-48b0-8e29-bd0c73aeb737" />

Clearly, the system doesn't have any statistical functionality. After contacting the current librarian in charge, we decided to collaborate on finding a more effective way to manage all this data. This is the current system that we want to improve on.

When asked if they have any problems with the current system, here is the result:

<img width="619" height="250" alt="image" src="https://github.com/user-attachments/assets/f28121f1-5e1c-4cf9-9ddb-a6af03c232c8" />

The majority have the same problem of getting an overlapping timeline when booking because of couldn't see available timeslots.

### 3. System comparison

| Criteria                 | Traditional Booking (via Librarian)                         | Our app                                     |
|--------------------------|-------------------------------------------------------------|-------------------------------------------------------|
| **Booking Method**        | Contact librarian by email, phone, or message               | Use an app                          |
| **Availability Visibility** | User cannot see available time slots directly              | User can view all available slots in real time        |
| **Response Time**         | Depends on librarian’s availability (potential waiting overhead) | Instant confirmation and updates                      |
| **Error Handling**        | Possible human errors (missed messages)     | Automated conflict detection prevents double bookings |
| **User Convenience**      | Inconvenient—requires manual communication and waiting     | Very convenient—book anytime with a few clicks        |
| **Data Storage**          | Reservation records stored manually in spreadsheets         | All data stored and managed in a database automatically|
| **Statistics & Reporting**| Hard to generate accurate statistics; manual data analysis | Easy to generate reports and analyze usage patterns   |
| **System Dependency**     | Relies on librarian’s manual actions                         | Relies on reliable software and internet access       |
| **Overall Efficiency**    | Slow, prone to delays                                        | Fast, efficient, and user-friendly                     |

Clearly, a booking system would easily solve all of the existing problems, thus we created this project named it `available`

### 4. Business Canvas model
<img width="900" alt="image" src="https://github.com/user-attachments/assets/c0421fdb-4b9b-4d59-91d1-bb1e6f815a60" />

### 5. MVP Features
These are core features of the app that we want to have in our first release:
* Authentication system
* User profile
* Booking service
  * Real-time update on rooms' status
  * Reserve a room
  * Booking history
* Statistics
<img width="640" alt="Impact Effort Matrix (Copy)" src="https://github.com/user-attachments/assets/5370e2ae-9e7b-48a9-b167-664e71cbe6b9" />

### 6. User flow
```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TB
    Start(["Start registration flow"]) --> D{"Already a member?"}
    D -- No --> E["Want to register?"]
    E -- Yes --> F1["Fill registration form"]
    F1 --> R{"Valid registration?"}
    R -- No --> F1
    R -- Yes --> End2
    E -- No --> F2["Login via Google?"]
    F2 -- No --> End1(["Exit"])
    F2 -- Yes --> G["Google authentication"]
    G --> End2(["User logged in successfully"])
    D -- Yes --> H["Enter email and password"]
    H --> I{"Valid user credentials?"}
    I -- No --> J["Login failed"]
    J --> K{"Forgot password?"}
    K -- No --> H
    K -- Yes --> K1["Reset password"]
    K1 --> H
    I -- Yes --> End2

    A9(["Start booking flow"]) --> B9["Show list of available rooms"]
    B9 --> B10["Select a room"]
    B10 --> B11["Show room detail"]
    B11 --> B12["Book room"]
    B12 --> C9{"Is user logged in?"}
    C9 -- No --> D9["Go to Login Page"]
    C9 -- Yes --> E9["Fill Booking Form"]
    E9 --> F9{"Valid booking request?"}
    F9 -- Yes --> G9(["User book successfully"])
    F9 -- No --> B9
```