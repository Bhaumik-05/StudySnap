<div align="center">

<img src="https://img.shields.io/badge/✦%20YOUR%20CAMPUS%20STUDY%20LIBRARY-4F6B5A?style=for-the-badge&labelColor=263B32" alt="StudySnap campus study library"/>

# 📖 StudySnap

### Flip through knowledge. Find the notes you need. Share what you know.

**A college notes-sharing platform for students, faculty, and academic communities.**

<br/>

[![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=20232A)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-303030?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)](https://cloudinary.com/)

<br/>

*✎ A little more organized. A lot easier to study.*

</div>

---

<div align="center">

`THE STUDENT'S SHELF`　·　`THE FACULTY'S DESK`　·　`THE CAMPUS LIBRARY`

</div>

## 🗒️ The idea behind StudySnap

Think of the last time you needed notes for a subject. Maybe they were buried in a class WhatsApp group, scattered across drives, or saved with filenames that told you nothing.

**StudySnap brings those notes together.**

It is a web-based academic PDF sharing and management platform where students and faculty can contribute study material, discover resources by department, subject, and semester, and keep useful notes organized.

Every contribution goes through an administrator review before it joins the public catalogue. Once approved, it can be browsed and previewed by the campus community.

> **Our little rule:** Good notes deserve a place where everyone who needs them can find them.

## 📚 Inside the study library

<table>
<tr>
<td width="50%" valign="top">

### 🔎 Find your next resource
Search the approved notes catalogue by keyword. Narrow results using academic filters such as department, subject, and semester.

### 📄 Read before you download
Preview an approved PDF in the browser. Simply viewing a note does not add a tracked download.

### ⬆️ Add to the shelf
Students and faculty can upload PDF notes with titles, descriptions, and academic details.

### 🛡️ Keep the library reliable
Administrators review submissions and approve or reject them. A rejection must include a reason.

</td>
<td width="50%" valign="top">

### 🎨 Make it your own
Organize approved notes with personal **Red**, **Blue**, and **Yellow** tags.

### 🕘 Pick up where you left off
See your uploaded notes and their review status. Revisit your recorded download history.

### 📊 Your study dashboard
Students and faculty see their own activity. Administrators get global dashboard statistics.

### 🏛️ Keep subjects organized
Administrators maintain departments and subjects. A subject can be linked to multiple departments.

</td>
</tr>
</table>

## 🧭 How a note finds its way to you

```mermaid
flowchart TD
    A["✍️ Student / Faculty uploads a PDF"] --> B["Check file and academic details"]
    B --> C["☁️ Store PDF in Cloudinary"]
    C --> D["🗂️ Note is saved as Pending"]
    D --> E["🛡️ Admin reviews the submission"]
    E -->|Approved| F["📚 Added to the public notes shelf"]
    E -->|Rejected with reason| G["📝 Reason shown in contributor records"]
    F --> H["🔎 Browse and preview"]
    H --> I["⬇️ Request a tracked download"]
    F --> J["🎨 Add a personal colour tag"]
```

## 🧑‍🎓 Who uses StudySnap?

| Reader / role | What they can do |
|---|---|
| **Visitor** | Browse approved notes and preview available PDFs. |
| **Student** | Register, update supported profile details, upload notes, browse and download, tag notes, and view personal histories. A semester is required at registration. |
| **Faculty** | Contribute notes and use the available personal note features. A semester is not required at registration. |
| **Admin** | Review submissions, manage departments and subjects, and view global dashboard statistics. |

<sub>Public registration supports Student and Faculty accounts. Admin accounts are provisioned separately.</sub>

## 🖋️ The technology on our desk

StudySnap is built with the **MERN stack**, with Redis and Cloudinary supporting session revocation and PDF storage.

| Part of the library | Technology | What it handles |
|---|---|---|
| The reading desk | React, React Router | Interface, pages, navigation, protected routes |
| The stationery | Vite, Tailwind CSS | Development/build tooling and styling |
| The messenger | Axios | API requests, token attachment, cookie credentials, refresh retry |
| The librarian's desk | Node.js, Express.js | API routes, middleware, controllers, services |
| The catalogue | MongoDB, Mongoose | Users, notes, subjects, departments, tags, histories, sessions |
| The ID card | JWT, bcryptjs | Token signing/verification and password hashing |
| The upload tray | Multer | In-memory PDF upload handling |
| The cloud bookshelf | Cloudinary | PDF storage, preview and attachment URLs |
| The security register | Redis | Revoked access-token identifiers |
| The test notebook | Vitest, Supertest | Backend validation, route and API tests |
| The UI test desk | Testing Library, jsdom | Frontend component and route-guard tests |

## 🏛️ Under the cover: application architecture

The application separates the browser interface, API processing, business logic, and persistence.

```mermaid
flowchart LR
    UI["📖 React client"] <-->|"HTTP / JSON / multipart"| API["Express API"]
    API --> AUTH["Authentication + role + validation"]
    AUTH --> CTRL["Controllers"]
    CTRL --> SVC["Services"]
    SVC --> DB[("MongoDB")]
    SVC --> REDIS[("Redis")]
    SVC --> CLOUD["Cloudinary"]
    UI <-->|"PDF preview / delivery"| CLOUD
```

- **React client** — renders public pages, contributor tools, personal records, and admin pages.
- **Express API** — receives requests and applies authentication, role checks, and validation.
- **MongoDB** — stores application records through Mongoose models.
- **Cloudinary** — stores PDF files; the PDF binary is not embedded in the Note document.
- **Redis** — keeps revoked access-token identifiers until their token expiry.
- **Session flow** — access tokens are held in client memory; refresh tokens use an HttpOnly cookie and MongoDB session records.

## 🗃️ How the catalogue is organized

The data model keeps shared academic resources separate from each learner's personal activity.

| Collection / model | What it keeps |
|---|---|
| `User` | Student, Faculty, and Admin account/profile records |
| `Note` | PDF metadata, academic classification, uploader, review status, and download count |
| `Department` | Department catalogue |
| `Subject` | Subject catalogue and its associated department IDs |
| `NoteTag` | A user's personal Red, Blue, or Yellow tag for a note |
| `DownloadHistory` | Individual tracked download-request events |
| `Session` | Refresh-session records |

**A few details worth knowing**

- A note is shared by the community; its colour tag is personal to each user.
- A unique `(noteId, userId)` pair allows one current tag per user per note.
- Two users can give the same note different colours.
- A subject can belong to multiple departments through its `deptId` array.
- Redis handles the access-token blacklist; MongoDB stores the main application records.

## 🔐 A small note on account security

- Passwords are stored as bcrypt hashes.
- Protected requests use `Authorization: Bearer <accessToken>`.
- Access tokens are held in client memory.
- Refresh tokens are sent using an HttpOnly cookie and checked against a MongoDB session.
- Redis stores revoked access-token `jti` values until their remaining lifetime expires.
- Server middleware enforces roles. Frontend route guards help navigation but are not a replacement for API authorization.
- Production cookies use `Secure` and `SameSite=None`; local development uses `SameSite=Lax`.

## 📄 Preview is not the same as download

| When you… | What StudySnap does |
|---|---|
| **Preview a PDF** | Opens the approved PDF in the browser. It does not increment the tracked download count. |
| **Request a download** | Calls the authenticated download endpoint, increments the count, creates a `DownloadHistory` event, and returns an attachment URL. |

<sub>The history represents a download request; it does not prove that the browser completed the file transfer.</sub>

---

## 🧰 Set up your study space

### Before you begin

Make sure you have:

- Node.js and npm
- A MongoDB instance
- A Redis instance
- A Cloudinary account and credentials
- The StudySnap repository

### ① Get the project

```bash
git clone https://github.com/Bhaumik-05/StudySnap
cd StudySnap
```

### ② Install the dependencies

```bash
# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

### ③ Prepare environment variables

Create the environment file(s) expected by the backend configuration. Provide your own development values for:

- MongoDB connection
- Redis connection
- Cloudinary cloud name and API credentials
- JWT signing configuration and token settings
- `FRONTEND_URL` (the allowed frontend origin)

Use the exact variable names expected by the configuration files or the example environment file in your checkout.

> 🔒 Keep secrets, credentials, and tokens out of Git. Never use production secrets for local testing.

### ④ Open the library

Run the scripts defined in each application's `package.json`. In a typical two-terminal setup:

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

If your checkout uses different script names, check the available scripts with `npm run` in the relevant directory.

Open the local frontend URL printed by Vite.

---

## 🔌 API reference — the librarian's index

Routes are mounted directly at the root; the implementation does **not** use an `/api/v1` prefix.

Protected requests use a Bearer access token. Standard request bodies use JSON. PDF uploads use `multipart/form-data` with the file field named `pdf`.

<details>
<summary><strong>🔑 Accounts and profile</strong></summary>

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register Student or Faculty |
| `POST` | `/auth/login` | Public | Sign in and issue tokens |
| `POST` | `/auth/refresh` | Refresh cookie | Restore access token |
| `POST` | `/auth/logout` | Authenticated | Revoke token and remove session |
| `GET` | `/users/me` | Authenticated | Read current profile |
| `PATCH` | `/users/me` | Authenticated | Update supported profile fields |

</details>

<details>
<summary><strong>📚 Notes and personal study shelf</strong></summary>

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/notes` | Student / Faculty | Upload a PDF note |
| `GET` | `/notes` | Public | Search and paginate approved notes |
| `GET` | `/notes/:noteId` | Public | Read an approved note for preview |
| `GET` | `/notes/:noteId/download` | Authenticated | Record download request and return attachment URL |
| `PATCH` | `/notes/:noteId/tag` | Student / Faculty | Set personal colour tag |
| `GET` | `/notes/tagged` | Authenticated | Read personal tagged notes |
| `GET` | `/users/uploads` | Authenticated | Read own upload history |
| `GET` | `/downloads` | Authenticated | Read own download history |
| `GET` | `/dashboard` | Authenticated | Read role-based dashboard statistics |

</details>

<details>
<summary><strong>🛡️ Admin desk and academic catalogue</strong></summary>

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `GET` | `/admin/notes/pending` | Admin | List pending submissions |
| `GET` | `/admin/notes/rejected` | Admin | List rejected submissions |
| `PATCH` | `/admin/notes/:id/status` | Admin | Approve or reject a pending note |
| `GET` | `/departments` | Public | List departments and derived counts |
| `POST` | `/departments` | Admin | Create department |
| `PATCH` | `/departments/:id` | Admin | Rename department |
| `DELETE` | `/departments/:id` | Admin | Delete department record |
| `GET` | `/subjects` | Public | List subjects |
| `POST` | `/subjects` | Admin | Create subject with department associations |
| `PATCH` | `/subjects/:id` | Admin | Update subject |
| `DELETE` | `/subjects/:id` | Admin | Delete subject record |

Rejection requires `rejectionReason`. Subject writes use `subjectName` and a non-empty `deptId` array. Check the backend implementation for exact request payloads and response fields.

</details>

---

## 🧪 The test notebook

StudySnap uses:

- **Vitest** — backend and frontend test suites.
- **Supertest** — Express HTTP route tests.
- **Testing Library + jsdom** — frontend component and route-guard tests.

The project report records **23 passing backend test files and 297 passing cases** in `server/tests/README.md`, with a recorded duration of 5.96 seconds. These are repository-reported results, not a fresh execution.

The report also identifies integration tests that require a dedicated MongoDB database named `TestDB`. Frontend test files are present, but no fresh frontend pass rate is claimed.

> Run tests with isolated test services and non-production credentials. The report does not claim a fresh end-to-end run, load-test result, or measured concurrent-user capacity.

Use the test scripts listed in `server/package.json` and `client/package.json`.

## 🖼️ A peek at the pages

The project report documents these implemented interface areas:

| The page | What you'll find |
|---|---|
| 🏠 Landing page | Public entry points |
| 🔑 Login & signup | Student and Faculty registration |
| 📊 User dashboard | Personal upload and download summaries |
| 🔎 Browse notes | Approved catalogue and academic filters |
| 🎨 Tagged notes | Personal colour-coded notes |
| ⬆️ Upload notes | PDF submission form |
| 🕘 Upload history | Submission status and review records |
| 📥 Download history | Recorded download requests |
| 📄 View notes | Embedded PDF preview and download control |
| 👤 Profile | Account details and supported updates |
| 🛡️ Admin review | Pending and rejected submissions |
| 🏛️ Departments & subjects | Academic catalogue management |

---

## 🧷 Current boundaries & future bookmarks

The current version delivers the main academic PDF-sharing workflow. These known limitations should be kept in mind:

- Upload middleware accepts titles of 2–150 characters, while the Note model permits 3–100. These validation rules should be aligned.
- Cloudinary upload cleanup uses a different resource type from the upload operation; rollback after a metadata-save failure is not guaranteed.
- Download counter updates and history insertion are separate writes, not one transaction.
- Numeric business-ID generation can encounter concurrency races.
- Department and subject deletion do not currently enforce dependency checks or cascading updates.
- Approved note metadata exposes direct PDF URLs; a deliberate institutional file-access policy is still needed.
- Refresh tokens are stored directly in session records and are not rotated on refresh. Session has no TTL index.
- Search accepts a tag query key, but the search service does not apply tag filtering. Personal tags are retrieved through the dedicated tagged-notes endpoint.
- Tag grouping does not preserve chronological order within each colour.

### Not in the current implementation

Password reset, profile-image upload, general admin user CRUD, note editing/deletion, resubmission, comments, ratings, notification delivery, note version history, full-document text search, AI recommendations, and a native mobile application.

### Ideas for the next edition

- [ ] Align upload validation and improve Cloudinary cleanup.
- [ ] Make ID allocation concurrency-safe.
- [ ] Make download count/history updates transactional or recoverable.
- [ ] Add catalogue dependency checks and define a PDF access policy.
- [ ] Improve refresh-token rotation and session expiry handling.
- [ ] Add password recovery and review notifications.
- [ ] Explore note revisions, comments, and mobile access after integration reliability is measured.

---

## 🎓 Project details

| | |
|---|---|
| **Project** | StudySnap |
| **Description** | Academic Notes Sharing and Management Application |
| **Course** | Advanced Technologies — B.Tech Computer Engineering, Semester V |
| **Institution** | Department of Computer Engineering, Faculty of Technology, Dharmsinh Desai University |
| **Contributors** | Mevawala Raj Tarpankumar · Modi Bhaumik Kamleshkumar |
| **Project guide** | Prof. Vrund Dobariya |

## 📘 More than this README

The accompanying **StudySnap AT Project Report** contains the detailed requirements, UML diagrams, database design, implementation and API reference, testing methodology, and interface screenshots.

## 🤝 Contributing to the shelf

Have an idea that makes sharing and finding academic resources better? Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes and add or update tests.
4. Run the relevant frontend/backend test suites.
5. Open a pull request explaining the change.

## 📜 License

No license is specified in the project report. Add a `LICENSE` file before presenting the repository as open source or permitting reuse.

---

<div align="center">

### 📖 StudySnap

**Share a note. Save someone a search.**

*Made for a more organized campus learning experience.* ✦

</div>
