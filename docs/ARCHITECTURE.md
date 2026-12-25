# Technical Design Document: Job & Application Tracker Portal

**Task:** PK-FS-W1-02  **Author:** Isma Gull  **Status:** Draft for review
**Stack:** Laravel 13, PHP 8.3, Vue 3, Inertia, Tailwind, MySQL 8.4, Node 22

## 1. Overview

The portal lets candidates find opportunities and track applications, employers post opportunities and manage applicants, and admins moderate the platform.

## 2. Requirements and Scope

**M** = Mandatory, **S** = Stretch.

| # | Module | User story | Scope |
|---|--------|------------|-------|
| 1 | Authentication & Accounts | As a candidate or employer, I can register, log in and reset my password. | M |
| | | As an admin, I can suspend an account. | M |
| 2 | Candidate Profile | As a candidate, I can maintain my headline, education, experience and resume. | M |
| 3 | Skills | As a candidate, I can add skills with a proficiency level. | M |
| | | As an admin, I can manage the master skill list. | M |
| 4 | Company Profile | As an employer, I can create and edit my company page. | M |
| | | As an admin, I can verify a company. | M |
| 5 | Opportunity Management | As an employer, I can draft, publish and close jobs and internships. | M |
| 6 | Search & Filtering | As a candidate, I can filter by keyword, type, city, work mode and skill. | M |
| | | As a candidate, I can save an opportunity for later. | S |
| 7 | Applications | As a candidate, I can apply once per opportunity and withdraw. | M |
| 8 | Application Tracking | As an employer, I can move applicants through status stages. | M |
| | | As a candidate, I can see my application's status history. | M |
| 9 | Notifications | As a candidate, I am notified when my status changes. | M |
| | | As an employer, I receive a daily email digest of new applicants. | S |
| 10 | Admin Moderation | As an admin, I can unpublish an inappropriate opportunity. | M |
| 11 | Dashboards & Reports | As any user, I see a dashboard with counts relevant to my role. | M |
| | | As an employer, I can search candidates by skill and export applicants to CSV. | S |
| 12 | Activity Logs | As an admin, I can review who changed what and when. | M |

## 3. Database Design (3NF)

### 3.1 ERD

```mermaid
erDiagram
    users ||--o| candidate_profiles : has
    users ||--o| companies : owns
    companies ||--o{ opportunities : posts
    opportunities ||--o{ opportunity_skill : requires
    skills ||--o{ opportunity_skill : tagged
    candidate_profiles ||--o{ candidate_skill : has
    skills ||--o{ candidate_skill : tagged
    candidate_profiles ||--o{ applications : submits
    opportunities ||--o{ applications : receives
    applications ||--o{ application_status_histories : tracks
    users ||--o{ application_status_histories : changes
    users ||--o{ notifications : receives
    users |o--o{ activity_logs : performs

    users {
        bigint id PK
        string name
        string email UK
        string password
        enum role
        string status
        timestamp email_verified_at
    }
    candidate_profiles {
        bigint id PK
        bigint user_id FK,UK
        string headline
        text bio
        string city
        string education_level
        int experience_years
        string resume_path
    }
    companies {
        bigint id PK
        bigint user_id FK,UK
        string name
        string slug UK
        text description
        string website
        string city
        timestamp verified_at
    }
    opportunities {
        bigint id PK
        bigint company_id FK
        string title
        string slug UK
        text description
        enum type
        enum work_mode
        string city
        enum status
        timestamp deadline_at
        timestamp published_at
        timestamp deleted_at
    }
    skills {
        bigint id PK
        string name UK
        string slug UK
    }
    opportunity_skill {
        bigint opportunity_id PK,FK
        bigint skill_id PK,FK
        boolean is_required
    }
    candidate_skill {
        bigint candidate_profile_id PK,FK
        bigint skill_id PK,FK
        string proficiency
    }
    applications {
        bigint id PK
        bigint opportunity_id FK
        bigint candidate_profile_id FK
        text cover_letter
        string resume_path
        enum status
        timestamp applied_at
    }
    application_status_histories {
        bigint id PK
        bigint application_id FK
        bigint changed_by FK
        string from_status
        string to_status
        text note
        timestamp created_at
    }
    notifications {
        uuid id PK
        string type
        string notifiable_type
        bigint notifiable_id
        json data
        timestamp read_at
    }
    activity_logs {
        bigint id PK
        bigint user_id FK
        string action
        string subject_type
        bigint subject_id
        json properties
        string ip_address
        timestamp created_at
    }
```

### 3.2 Tables

All tables have a `BIGINT UNSIGNED` primary key `id` and timestamps unless noted. FK = foreign key.

| Table | Columns | Unique constraints | Indexes |
|-------|---------|--------------------|---------|
| `users` | name, email, password, role (candidate, employer, admin), status, email_verified_at | email | (role, status) |
| `candidate_profiles` | user_id FK, headline, bio, city, education_level, experience_years, resume_path | user_id | (city, experience_years) |
| `companies` | user_id FK, name, slug, description, website, city, verified_at | user_id, slug | (verified_at) |
| `opportunities` | company_id FK, title, slug, description, type, work_mode, city, status (draft, published, closed), deadline_at, published_at, deleted_at | slug | see 3.3 |
| `skills` | name, slug | name, slug | none extra |
| `opportunity_skill` | opportunity_id FK, skill_id FK, is_required (no `id`) | PK (opportunity_id, skill_id) | (skill_id, opportunity_id) |
| `candidate_skill` | candidate_profile_id FK, skill_id FK, proficiency (no `id`) | PK (candidate_profile_id, skill_id) | (skill_id, proficiency) |
| `applications` | opportunity_id FK, candidate_profile_id FK, cover_letter, resume_path, status, applied_at | **(opportunity_id, candidate_profile_id)** | (candidate_profile_id, status), (opportunity_id, status, applied_at) |
| `application_status_histories` | application_id FK, changed_by FK users, from_status (nullable), to_status, note, created_at | none | (application_id, created_at) |
| `notifications` | id UUID, type, notifiable_type, notifiable_id, data JSON, read_at (Laravel default) | none | (notifiable_type, notifiable_id, read_at) |
| `activity_logs` | user_id FK (nullable), action, subject_type, subject_id, properties JSON, ip_address, created_at | none | (subject_type, subject_id), (user_id, created_at) |

Stretch table: `saved_opportunities` (candidate_profile_id, opportunity_id), with a composite primary key.

### 3.3 Indexing Strategy

| Query | Index |
|-------|-------|
| List open opportunities by type and city | `opportunities (status, type, city, published_at)` |
| Filter by work mode | `opportunities (status, work_mode, published_at)` |
| Employer's own listings | `opportunities (company_id, status)` |
| Keyword search | `FULLTEXT (title, description)` |
| Opportunities by skill | `opportunity_skill (skill_id, opportunity_id)` |
| Candidates by skill and level | `candidate_skill (skill_id, proficiency)` |
| Candidates by city and experience | `candidate_profiles (city, experience_years)` |

Composite indexes place equality filters first and the range or sort column last. Queries will be checked with `EXPLAIN` in Week 6.

### 3.4 Integrity Rules

- **Duplicate applications** are blocked by the database:

```php
$table->unique(['opportunity_id', 'candidate_profile_id']);
```

- Withdrawing sets `status = withdrawn` and keeps the row, so the candidate cannot reapply.
- `applications.status` holds the current state; the history table records each change. Both are written in one transaction.
- Allowed flow: `submitted → under_review → shortlisted → interview → offered → hired`. `rejected` and `withdrawn` can end any stage before `hired`.
- Opportunities are soft-deleted so application records survive.
- Foreign keys cascade on pivot rows. Companies, opportunities and applications use restrict, so history is not lost by accident.
- The table is named `opportunities` because Laravel already uses `jobs` for its queue.

## 4. System Architecture

### 4.1 Request Flow

```mermaid
flowchart LR
    V[Vue 3 Pages] -->|Inertia request| W[Web Routes]
    C[API Client] -->|JSON| A["API Routes /api/v1"]
    W --> M[Auth and Role Middleware]
    A --> M
    M --> K[Controller + Form Request]
    K --> P[Policy]
    P --> S[Service Class]
    S --> D[(MySQL)]
    S --> Q[Queued Jobs]
    Q --> N[Email and Notifications]
```

### 4.2 Responsibilities

| Layer | Responsibility |
|-------|----------------|
| Web routes (Inertia) | Session-authenticated pages; return Vue components with props |
| API routes (`/api/v1`) | Versioned JSON, authenticated with Sanctum, rate limited |
| Form Requests | Input validation |
| Controllers | Thin: authorize, call a service, return a response |
| Policies | Role and ownership checks |
| Services | Business logic, such as `ApplicationService` and `OpportunityService` |
| Queued Jobs | Emails, notifications, digests (database queue driver) |
| Vue pages | `Pages/Candidate`, `Pages/Employer`, `Pages/Admin`, plus shared components |

**Example, applying to a job:** `POST /opportunities/{id}/applications` → validate → `ApplicationPolicy@create` → `ApplicationService` saves the application and first history row in a transaction → a job is queued after commit to notify the employer → Inertia redirects with a success message.

## 5. RBAC Permission Matrix

"Own" means the user's own records, or records belonging to their company.

| Action | Candidate | Employer | Admin |
|--------|:---------:|:--------:|:-----:|
| View published opportunities | Yes | Yes | Yes |
| Edit candidate profile and skills | Own | No | No |
| View candidate profile | Own | Applicants only | Yes |
| Create or edit company | No | Own | Yes |
| Verify company | No | No | Yes |
| Create, publish, close opportunity | No | Own | Close only |
| Apply or withdraw | Own | No | No |
| View applications | Own | Own | Yes |
| Change application status | Withdraw only | Own | No |
| Manage skill list | No | No | Yes |
| Suspend users | No | No | Yes |
| View activity logs | No | No | Yes |

The stretch candidate search will add a profile visibility setting, so employers see only candidates who opted in.

Security: admin accounts are created by seeder only, resumes are stored on a private disk and downloaded through an authorized route, and API access is checked by the same policies as web access.

## 6. Six-Week Implementation Plan

| Week | Deliverables | Exit check |
|------|--------------|------------|
| 1 | Project bootstrap, this design document | PR merged into `develop` |
| 2 | Migrations, models, relationships, factories, seeders, authentication, roles | `migrate:fresh --seed` succeeds |
| 3 | Candidate profile, skills, company profile, policies | Policy tests pass |
| 4 | Opportunity management, search and filtering | Filter tests pass |
| 5 | Applications, status tracking, notifications, queues | Duplicate application test passes |
| 6 | Admin panel, dashboards, API v1, testing, index review, documentation | Demo ready |

### 6.1 Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Scope is too large for six weeks | Unfinished features | Complete Mandatory items before any Stretch item |
| Users access other users' data | Privacy breach | Policies on every route, with tests for denied access |
| Slow search as data grows | Poor experience | Composite indexes, pagination, eager loading, `EXPLAIN` |
| Unsafe resume uploads | Security exposure | Allow PDF only, 2 MB limit, private storage |
| Queue worker not running | Missing notifications | Document `php artisan queue:work`; monitor failed jobs |

### 6.2 Synthetic Dataset

All data is generated with Laravel factories and seeders. No real personal data is used.

| Data | Count |
|------|-------|
| Admins | 1 |
| Candidates | 100 |
| Companies (one employer each) | 15 |
| Skills | 40 |
| Opportunities | 80 |
| Applications | 300 |

Emails use the `example.com` domain, and a fixed Faker seed keeps results reproducible.
