# EventSphere — Event Management Platform

A full-stack microservices application for discovering, booking, and managing events.
Built with **Spring Boot (Java 17)**, **Angular 16**, **MySQL**, **Stripe Checkout**, and **Eureka** service discovery.

---

## Features

### For Attendees
- Browse upcoming events with category, location, and date filters
- Book free or paid tickets — paid bookings flow through Stripe Checkout
- View registered events, past events, and ticket history
- Cancel tickets before the event starts
- Leave star-ratings and comments after attending
- Dashboard reminders for pending feedback and today's events
- Password reset via email

### For Organizers
- Create, edit, and delete their own events
- Track ticket bookings and remaining seat capacity
- Receive notifications when attendees book or cancel
- View aggregated feedback (average rating + all reviews)

### For Admins
- Approve / reject pending organizer registrations
- Suspend, reactivate, and delete users
- Full system overview (total users, organizers, attendees, pending, suspended)
- View every event and every user's feedback

### System
- JWT-based authentication routed through an API Gateway
- Eureka service registry for inter-service discovery
- Asynchronous email notifications (SendGrid for bulk, Gmail SMTP for transactional)
- Database-driven email templates (welcome, ticket confirmed, event updated, feedback request, etc.)
- Stripe Checkout integration with success / cancel webhooks
- Automatic feedback-cycle initiation after events end
- Role-based authorization on every endpoint (`ROLE_ADMIN`, `ROLE_ORGANIZER`, `ROLE_ATTENDEE`)

---

## Tech Stack

| Layer        | Technology |
|--------------|------------|
| Frontend     | Angular 16, TypeScript, Lucide Icons, RxJS, Reactive Forms |
| Backend      | Spring Boot 3.x, Spring Security, Spring Cloud (OpenFeign, Gateway, Eureka) |
| Database     | MySQL 8 |
| Auth         | JWT (HMAC-SHA256) |
| Payments     | Stripe Checkout (test mode) |
| Mail         | SendGrid + Gmail SMTP |
| Build        | Maven, npm |
| Java         | 21 |

---

## Architecture

```
                         ┌──────────────────┐
                         │  Angular (4200)  │
                         └────────┬─────────┘
                                  │
                                  ▼
                       ┌─────────────────────┐
                       │  API Gateway (8081) │  ← JWT validation
                       └──┬───┬───┬───┬───┬──┘
                          │   │   │   │   │
        ┌─────────────────┘   │   │   │   └─────────────────┐
        ▼                     ▼   ▼   ▼                     ▼
┌────────────────┐   ┌────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  User (8082)   │   │  Event (8083)  │  │ Ticket (8084)   │  │ Feedback (8086) │
└────────────────┘   └────────────────┘  └─────────────────┘  └─────────────────┘
        │                     │                  │                     │
        └──────────┬──────────┴──────────┬───────┘                     │
                   ▼                     ▼                             ▼
          ┌────────────────────┐  ┌─────────────────────┐    ┌─────────────────────┐
          │  Eureka (8761)     │  │ Notification (8085) │ ◄──┴─────────────────────┘
          └────────────────────┘  └─────────────────────┘
                                          │
                                          ▼
                                  SMTP + SendGrid
```

Each service is independently deployable, has its own database tables, and registers itself with the Eureka registry. Inter-service calls go through Feign clients (logical service names, not hard-coded hosts).

---

## Project Structure

```
Internship Project/
├── Event Management System/
│   ├── api-gateway/           (port 8081 — JWT auth + routing)
│   ├── eureka_server/         (port 8761 — service discovery)
│   ├── user-service/          (port 8082 — users, auth, password reset)
│   ├── event-service/         (port 8083 — events, categories, seats)
│   ├── ticket-service/        (port 8084 — bookings, Stripe checkout)
│   ├── feedback-service/      (port 8086 — ratings & reviews)
│   └── notification-service/  (port 8085 — email templates + sending)
│
├── Frontend/                  (Angular 17 SPA — port 4200)
│   ├── src/app/components/
│   │   ├── auth/              (login, register, password reset)
│   │   ├── dashboard/
│   │   ├── events/            (list, detail, create/edit form)
│   │   ├── tickets/           (my-tickets, booking flow)
│   │   ├── feedback/
│   │   └── admin/             (manage-users, pending-organizers)
│   └── src/app/services/      (HTTP services per backend resource)
│
├── .env.example               (template for required env vars)
├── .gitignore
└── README.md
```

---

## Prerequisites

- **Java 21+**
- **Node.js 18+** and npm
- **Maven 3.9+**
- **MySQL 8** running on `localhost:3306`
- A **Stripe test account** (free) — get a key from <https://dashboard.stripe.com/test/apikeys>
- A **SendGrid account** (free tier) — for sending bulk emails
- A **Gmail account with an App Password** — for transactional emails

---

## Setup

### 1. Clone the repository

```powershell
git clone https://github.com/aparna-cts781/EventSphere.git
cd EventSphere
```

### 2. Create the MySQL database

```sql
CREATE DATABASE eventmanagementdb;
```

All services use this single database. Tables auto-create on first run (`spring.jpa.hibernate.ddl-auto=update`).

### 3. Create local secrets files (gitignored — never pushed)

For services that need API keys, create `application-local.properties` inside their `src/main/resources/` folder. Spring Boot auto-loads them via `spring.config.import=optional:classpath:application-local.properties`.

**`Event Management System/ticket-service/src/main/resources/application-local.properties`**
```properties
stripe.secret.key=sk_test_your_stripe_test_key_here
```

**`Event Management System/notification-service/src/main/resources/application-local.properties`**
```properties
spring.mail.password=SG.your_sendgrid_api_key_here
api.mail.from=your.email@gmail.com
```

**`Event Management System/user-service/src/main/resources/application-local.properties`**
```properties
spring.mail.username=your.gmail@gmail.com
spring.mail.password=your-16-char-gmail-app-password
```

> These files are gitignored — they live only on your machine and never leak to GitHub.

### 4. Optional: override defaults via environment variables

| Variable | Default |
|----------|---------|
| `DB_URL` | `jdbc:mysql://localhost:3306/eventmanagementdb` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | `root` |
| `JWT_SECRET` | built-in placeholder (change in production!) |
| `ADMIN_EMAIL` | `admin@event.com` |
| `ADMIN_PASSWORD` | `admin123` |

### 5. Load email templates into the database

Run these 9 inserts in MySQL Workbench (only need to do this once):

```sql
USE eventmanagementdb;

INSERT INTO notification_templates (name, subject_template, body_template) VALUES
('WELCOME_USER',     'Welcome, {{userName}}!', '<p>Welcome to EventSphere, {{userName}}!</p>'),
('TICKET_CONFIRMED', 'Ticket Confirmed: {{eventName}}', '<p>Your booking for {{eventName}} is confirmed. Ticket ID: {{ticketId}}.</p>'),
('TICKET_PENDING',   'Payment Pending: {{eventName}}', '<p>Your seat for {{eventName}} is reserved. Please complete payment.</p>'),
('TICKET_FAILED',    'Booking Failed: {{eventName}}', '<p>Your booking for {{eventName}} could not be completed.</p>'),
('TICKET_CANCELLED', 'Ticket Cancelled: {{eventName}}', '<p>Your ticket for {{eventName}} has been cancelled.</p>'),
('EVENT_CREATED',    'New Event: {{eventName}}', '<p>A new event has been posted: {{eventName}}.</p>'),
('EVENT_UPDATED',    'Update for {{eventName}}', '<p>Important update regarding {{eventName}}.</p>'),
('EVENT_DELETED',    'Cancellation Notice: {{eventName}}', '<p>The event {{eventName}} has been cancelled.</p>'),
('FEEDBACK_REQUEST', 'How was {{eventName}}?', '<p>Please leave feedback for {{eventName}}.</p>')
ON DUPLICATE KEY UPDATE
  subject_template = VALUES(subject_template),
  body_template    = VALUES(body_template);
```

### 6. Widen the `users.status` column (one-time)

```sql
ALTER TABLE users MODIFY COLUMN status VARCHAR(20);
```

This makes room for the longer `SUSPENDED` and `INACTIVE` statuses.

### 7. Start the backend services (each in its own terminal)

Start them **in this order**:

```powershell
# 1. Service registry first
cd "Event Management System\eureka_server"
mvn spring-boot:run

# 2. API gateway
cd "Event Management System\api-gateway"
mvn spring-boot:run

# 3. Microservices (any order)
cd "Event Management System\user-service"          ; mvn spring-boot:run
cd "Event Management System\event-service"         ; mvn spring-boot:run
cd "Event Management System\ticket-service"        ; mvn spring-boot:run
cd "Event Management System\feedback-service"      ; mvn spring-boot:run
cd "Event Management System\notification-service"  ; mvn spring-boot:run
```

Once all are up, check Eureka at <http://localhost:8761> — all 6 services should appear as `UP`.

### 8. Start the frontend

```powershell
cd Frontend
npm install
ng serve
```

Open <http://localhost:4200> in your browser.

### 9. Login as admin

| Field    | Value              |
|----------|--------------------|
| Email    | `admin@event.com`  |
| Password | `admin123`         |

The admin user is auto-created on first run of `user-service`. **Change `ADMIN_PASSWORD` env var before deployment** to anything other than this default.

---

## Key Endpoints

| Service       | Endpoint                                            | Purpose |
|---------------|-----------------------------------------------------|---------|
| API Gateway   | `POST /users/api/auth/login`                        | Authenticate, returns JWT |
| User          | `POST /users/api/users/register`                    | New attendee or organizer signup |
| User          | `PUT /users/api/users/admin/suspend/{id}`           | Admin suspends a user |
| User          | `DELETE /users/api/users/admin/{id}`                | Admin deletes a user |
| Event         | `POST /events`                                      | Organizer creates a new event |
| Event         | `POST /events/{id}/feedback`                        | Initiate the feedback cycle |
| Ticket        | `POST /tickets/book`                                | Book a ticket (Stripe redirect if paid) |
| Ticket        | `GET /tickets/payment/success?session_id=...`       | Stripe success webhook |
| Feedback      | `PUT /feedbacks/feedback/submit/{id}`               | Attendee submits rating |
| Feedback      | `GET /feedbacks/feedback/event/{eId}/user/{uId}`    | Fetch a user's feedback |
| Notification  | `POST /notifications/send`                          | Trigger any template by name |

---

## Security

- All passwords are **BCrypt-hashed** before storage.
- JWTs are signed with HMAC-SHA256 and validated on every gateway request.
- **Suspended / inactive / rejected** users are blocked from logging in.
- Admin accounts cannot be suspended or deleted (UI- and backend-enforced).
- Method-level `@PreAuthorize` enforces role boundaries on every controller.
- No secrets are committed to git — all read from `application-local.properties` (gitignored) or environment variables.
- `.gitignore` excludes `target/`, `node_modules/`, `.env`, `.idea/`, `application-local.properties`, etc.

---

## Common Issues

| Problem                                        | Fix |
|------------------------------------------------|-----|
| `Connection refused` on port 8761              | Start `eureka_server` first |
| `Data truncated for column 'status'`           | Run `ALTER TABLE users MODIFY COLUMN status VARCHAR(20);` |
| `Template not found: TICKET_FAILED`            | Load all 9 notification templates into the database |
| `Stripe: Amount must be at least 50 INR`       | Stripe India's minimum is ₹50 — raise the event price |
| `Your API key is invalid, as it is an empty string` | Create `ticket-service/src/main/resources/application-local.properties` with your Stripe key, then restart the service |
| `403 on /admin/...` endpoint                   | Make sure you're logged in as admin; check the JWT in DevTools |
| `Port 8082 already in use`                     | An old `user-service` process is still running — kill it |
| Suspend / delete button does nothing           | Restart `user-service` after backend code changes |
| Feedback form not ready                        | Auto-triggers on first attendee visit after event ends |

---

## Development Tips

- Backend hot reload: include `spring-boot-devtools` (already a dependency)
- Frontend hot reload: `ng serve` watches automatically
- View live API logs: each service's console shows formatted SQL + filter chain
- Database admin: use MySQL Workbench or DBeaver
- **Test Stripe payments**: use card `4242 4242 4242 4242`, any future expiry, any CVC

---

## Roadmap / Ideas

- Real-time notifications via WebSockets
- Event image uploads (Cloudinary / S3)
- Multi-language support
- Mobile app (React Native)
- Analytics dashboard for organizers (revenue, attendance trends)
- QR-code ticket scanning at the door
- Refund flow for cancelled paid tickets

---

## License

MIT — feel free to fork, study, and adapt.

---

## Author

Built as an internship project. Contributions and feedback welcome.

Repository: <https://github.com/aparna-cts781/EventSphere>
