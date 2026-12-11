<div align="center">

# 📚 StudySnap

### Your campus. Your subjects. One place for every note.

**An academic PDF notes-sharing and management platform**

[![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/API-Express-222222?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Sessions-Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Cloudinary](https://img.shields.io/badge/Files-Cloudinary-3448C5?logo=cloudinary&logoColor=white)](https://cloudinary.com/)

*A shared digital library built around the way college students actually study.*

</div>

---

## 🎓 About StudySnap

StudySnap is a web-based platform that makes academic notes easier to **share, discover, preview, download, and organize**.

College study material often gets scattered across messaging groups, personal drives, and unstructured folders. Finding the right PDF for a particular subject and semester can become unnecessarily difficult. StudySnap brings these resources into one searchable academic catalogue.

Students and faculty members can contribute PDF notes. Before a submission becomes publicly discoverable, an administrator reviews it. Once approved, the note appears in the catalogue and can be explored using academic filters. Users can also maintain their own colour-coded note collections and revisit their upload and download activity.

> **The idea:** one organized academic space where useful notes are easier to find and share.

## ✨ What you can do

| Feature | Description |
|---|---|
| 🔎 **Discover notes** | Browse approved notes using keywords and department, subject, and semester filters. |
| 📄 **Preview PDFs** | Open an approved PDF in the browser before deciding to download it. |
| ⬆️ **Contribute notes** | Students and faculty can submit PDF notes with academic details. |
| 🛡️ **Admin moderation** | Administrators review pending submissions and approve or reject them. Rejection requires a reason. |
| 🎨 **Personal colour tags** | Mark approved notes as **Red**, **Blue**, or **Yellow** for your own organization. |
| 📥 **Download history** | Review your recorded download requests and related note details. |
| 🗂️ **Upload history** | Track submitted notes and their pending, approved, or rejected status. |
| 📊 **Role-based dashboard** | View global statistics as an admin, or personal upload and download summaries as a regular user. |
| 👤 **Profile management** | View and update supported personal details. |
| 🏛️ **Academic catalogue** | Administrators can create, rename, and delete departments and manage subjects associated with multiple departments. |

### A note's journey

```mermaid
flowchart TD
    A["Student / Faculty submits a PDF"] --> B["Validate file and academic details"]
    B --> C["Upload PDF to Cloudinary"]
    C --> D["Create note with Pending status"]
    D --> E["Administrator reviews submission"]
    E -->|Approve| F["Approved note enters public catalogue"]
    E -->|Reject with reason| G["Rejected note appears in contributor history"]
    F --> H["Browse and preview"]
    H --> I["Request a tracked download"]
    F --> J["Add a personal colour tag"]
```

## 👥 User roles

| Role | Capabilities |
|---|---|
| **Visitor** | Browse the approved catalogue and preview available PDFs. |
| **Student** | Register, manage supported profile details, upload notes, view upload/download history, download notes, and assign personal tags. A semester is required during student registration. |
| **Faculty** | Use the contributor features available to students. Faculty registration does not require a semester. |
| **Admin** | Review pending notes, view rejected submissions, approve or reject notes, manage departments and subjects, and view global dashboard statistics. |

Public registration supports **Student** and **Faculty** accounts. Admin accounts are provisioned separately; public admin self-registration is not supported.

## 🧰 Technology stack

StudySnap follows the **MERN stack**, with Redis and Cloudinary supporting session revocation and file storage.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React, React Router | User interface, pages, navigation, and protected routes |
| Build tooling | Vite | Frontend development and production build |
| Styling | Tailwind CSS | Responsive interface styling |
| API communication | Axios | HTTP requests, access-token attachment, cookie credentials, and retry after token refresh |
| Backend | Node.js, Express.js | REST API, middleware, controllers, and services |
| Database | MongoDB, Mongoose | Users, notes, catalogues, tags, histories, and refresh sessions |
| Authentication | JSON Web Token, bcryptjs | Token signing/verification and password hashing |
| File upload | Multer | In-memory handling of one PDF per request |
| File storage | Cloudinary | PDF storage, preview URLs, and attachment delivery URLs |
| Token revocation | Redis | Temporary blacklist of revoked access-token identifiers |
| Backend testing | Vitest, Supertest | Validation, route, authentication, authorization, and API tests |
| Frontend testing | Testing Library, jsdom | Component and route-guard tests |

## 🏗️ Architecture

The application separates the browser interface, HTTP/API handling, business logic, and persistence.

```mermaid
flowchart LR
    U["Browser / React client"] <-->|"JSON + PDF upload requests"| API["Express API"]
    API --> MW["Authentication, role and validation middleware"]
    MW --> CTRL["Controllers"]
    CTRL --> SVC["Application services"]
    SVC --> DB[("MongoDB")]
    SVC --> REDIS[("Redis blacklist")]
    SVC --> CLOUD["Cloudinary"]
    U <-->|"PDF preview / attachment delivery"| CLOUD
```

### How the main parts work together

- **React client:** displays public pages, contributor workflows, personal records, and administrator tools.
- **Express API:** receives requests and applies authentication, authorization, and validation before executing application logic.
- **MongoDB:** stores application records. Mongoose models define the data structures.
- **Cloudinary:** stores PDF files; PDF content is not stored as binary data inside note documents.
- **Redis:** stores revoked access-token identifiers until the corresponding access token expires.
- **Session handling:** access tokens are held in client memory; refresh tokens are delivered using an HttpOnly cookie and represented by MongoDB session records.

## 🗃️ Data model overview

The implementation keeps shared note information separate from each user's personal activity.

| Model / Collection | Purpose |
|---|---|
| `User` | Student, faculty, and admin accounts and profile information |
| `Note` | PDF metadata, academic classification, uploader, moderation status, and download count |
| `Department` | Department catalogue |
| `Subject` | Subject catalogue; a subject can be associated with multiple departments |
| `NoteTag` | A user's personal Red, Blue, or Yellow tag for a note |
| `DownloadHistory` | Individual tracked download-request events |
| `Session` | Refresh-session records associated with a user |

**Important data-model details**

- A note is shared content; a `NoteTag` belongs to a specific user-note pair.
- A unique `(noteId, userId)` constraint ensures one current personal tag per user for a note.
- Different users can assign different tags to the same note.
- `Subject.deptId` is an array, allowing one subject to be associated with multiple departments.
- Redis is used for the access-token blacklist; MongoDB remains the primary application database.

## 🔐 Authentication and security

- Passwords are stored as bcrypt hashes.
- Protected API requests use `Authorization: Bearer <accessToken>`.
- Access tokens are held in client memory.
- Refresh tokens are sent in an HttpOnly cookie and checked against a MongoDB session.
- Redis stores revoked access-token `jti` values until their remaining token lifetime expires.
- Server-side middleware enforces roles. Frontend route guards support navigation but do not replace API authorization.
- Production cookies require secure transport and use `Secure` and `SameSite=None`; local development uses `SameSite=Lax`.

## 🔄 Preview vs. tracked download

StudySnap deliberately treats PDF preview and a tracked download as different actions.

- **Preview:** opens the approved PDF in the browser and does not increment the tracked download count.
- **Download:** calls the authenticated download endpoint, increments the note's count, creates a `DownloadHistory` event, and returns a Cloudinary attachment URL.

The recorded event represents a **download request**, not proof that the browser completed the file transfer.

## 🚀 Getting started

### Prerequisites

Prepare the following before running the application:

- Node.js and npm
- MongoDB instance
- Redis instance
- Cloudinary account and credentials
- The project repository

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd StudySnap
```

### 2. Install dependencies

The project has separate frontend and backend applications.

```bash
# Backend
cd server
npm install

# Frontend (from the repository root)
cd ../client
npm install
```

### 3. Configure environment variables

Create the environment file(s) expected by the backend configuration and provide your own development credentials for:

- MongoDB connection
- Redis connection
- Cloudinary cloud name and API credentials
- JWT signing configuration and token settings
- `FRONTEND_URL` (the allowed frontend origin)

Use the variable names read by the project's configuration files or an included example environment file. **Do not commit real credentials, tokens, or production secrets.**

The backend requires MongoDB, Redis, Cloudinary, and JWT configuration to be available. The browser also needs network access to the frontend, backend, and Cloudinary.

### 4. Start the applications

Run the development scripts defined in each application's `package.json`. In a typical two-terminal setup:

```bash
# Terminal 1 — backend
cd server
npm run dev
```

```bash
# Terminal 2 — frontend
cd client
npm run dev
```

If the scripts in your checkout use different names, use the scripts listed by `npm run` in the relevant directory.

Open the local frontend URL printed by Vite in your terminal.

## 🔌 API overview

The API routes are mounted directly at their root paths; the implementation does **not** use an `/api/v1` prefix. Protected requests use a Bearer access token. Ordinary request bodies use JSON, while PDF upload uses `multipart/form-data` with the file field named `pdf`.

### Authentication and profile

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register a Student or Faculty account |
| `POST` | `/auth/login` | Public | Sign in and issue tokens |
| `POST` | `/auth/refresh` | Refresh cookie | Restore an access token |
| `POST` | `/auth/logout` | Authenticated | Revoke the access token and remove the refresh session |
| `GET` | `/users/me` | Authenticated | Get the current profile |
| `PATCH` | `/users/me` | Authenticated | Update supported profile fields |

### Notes and personal records

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/notes` | Student / Faculty | Upload a PDF note |
| `GET` | `/notes` | Public | Search and paginate approved notes |
| `GET` | `/notes/:noteId` | Public | Get an approved note for preview |
| `GET` | `/notes/:noteId/download` | Authenticated | Record a download request and return an attachment URL |
| `PATCH` | `/notes/:noteId/tag` | Student / Faculty | Set the current user's personal tag |
| `GET` | `/notes/tagged` | Authenticated | Get the user's tagged approved notes |
| `GET` | `/users/uploads` | Authenticated | Get the user's upload history |
| `GET` | `/downloads` | Authenticated | Get the user's download history |
| `GET` | `/dashboard` | Authenticated | Get role-specific dashboard statistics |

### Administration and academic catalogue

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `GET` | `/admin/notes/pending` | Admin | List pending submissions |
| `GET` | `/admin/notes/rejected` | Admin | List rejected submissions |
| `PATCH` | `/admin/notes/:id/status` | Admin | Approve or reject a pending note |
| `GET` | `/departments` | Public | List departments and derived counts |
| `POST` | `/departments` | Admin | Create a department |
| `PATCH` | `/departments/:id` | Admin | Rename a department |
| `DELETE` | `/departments/:id` | Admin | Delete a department record |
| `GET` | `/subjects` | Public | List subjects |
| `POST` | `/subjects` | Admin | Create a subject with department associations |
| `PATCH` | `/subjects/:id` | Admin | Update a subject |
| `DELETE` | `/subjects/:id` | Admin | Delete a subject record |

For rejection, `rejectionReason` is required. Subject creation and updates use `subjectName` and a non-empty `deptId` array. Refer to the backend implementation for exact payload schemas and response fields.

## 🧪 Testing

The project uses:

- **Vitest** for backend and frontend test suites.
- **Supertest** for exercising Express HTTP routes.
- **Testing Library + jsdom** for frontend components and route guards.

The project report records **23 passing backend test files and 297 passing cases** in `server/tests/README.md` (reported duration: 5.96 seconds). This is repository-reported evidence, not a fresh test run. The report also identifies backend integration tests that require a dedicated `TestDB`, and frontend test files using Testing Library and jsdom.

> Run tests against isolated development/test services and non-production credentials. The report does not claim a fresh end-to-end run, load-test result, or measured concurrent-user capacity.

Use the test scripts listed in the `server/package.json` and `client/package.json` files in your checkout.

## 🖥️ Application pages

The project report documents these implemented interface areas:

- Public landing page
- Login and Student/Faculty registration
- User dashboard
- Browse notes
- Tagged notes
- Upload notes
- Upload history and download history
- PDF preview page
- Profile page
- Admin pending and rejected note queues
- Department catalogue and department creation
- Subject management

## ⚠️ Current scope and limitations

StudySnap implements its core academic PDF-sharing workflow. The following points are important when evaluating the current version:

- Upload middleware accepts titles of 2–150 characters, while the Note model allows 3–100 characters; these validation rules should be aligned.
- Cloudinary upload cleanup uses a different resource type from the upload operation, so successful rollback after a metadata-save failure is not guaranteed.
- Download count updates and history insertion are separate writes rather than one transaction.
- Numeric business-ID generation can encounter concurrency races.
- Department and subject deletion do not currently enforce dependency checks or cascading updates.
- Approved note metadata exposes direct PDF URLs; a deliberate institutional file-access policy is still needed.
- Refresh tokens are stored directly in session records and are not rotated on refresh; Session has no TTL index.
- Search accepts a tag query key, but tag filtering is not applied by the search service. Personal tags are available through the dedicated tagged-notes endpoint.
- Tag grouping does not preserve chronological order within each colour.

### Not implemented in the inspected version

Password reset, profile-image upload, general admin user CRUD, note editing/deletion, resubmission, comments, ratings, notification delivery, note version history, full-document text search, AI recommendations, and a native mobile application are outside the current implemented scope.

### Possible next improvements

1. Align validation rules and strengthen upload cleanup.
2. Make ID allocation concurrency-safe.
3. Make download counter/history writes transactional or recoverable.
4. Add catalogue dependency checks and a clear PDF access policy.
5. Improve refresh-token lifecycle and session expiry handling.
6. Add password recovery and review notifications.
7. Consider note revisions, comments, and mobile access after core integration behavior is measured.

## 🎯 Project information

| | |
|---|---|
| **Project** | StudySnap |
| **Description** | Academic Notes Sharing and Management Application |
| **Academic context** | Advanced Technologies — B.Tech Computer Engineering, Semester V |
| **Institution** | Department of Computer Engineering, Faculty of Technology, Dharmsinh Desai University |
| **Project contributors** | Mevawala Raj Tarpankumar · Modi Bhaumik Kamleshkumar |
| **Guided by** | Prof. Vrund Dobariya |

## 📖 Documentation

The accompanying *StudySnap AT Project Report* contains the detailed requirements, UML diagrams, database design, implementation and API reference, testing methodology, and interface screenshots.

## 🤝 Contributing

Contributions and suggestions that improve the academic sharing experience, reliability, accessibility, or maintainability are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes and add or update tests.
4. Verify the relevant frontend/backend test suites.
5. Open a pull request describing the change.

## 📄 License

No license is specified in the project report. Add a `LICENSE` file before presenting the repository as open source or permitting reuse.

---

<div align="center">

**StudySnap — Share knowledge. Find your next study resource.**

*Made for a more organized campus learning experience.* 📚

</div>
