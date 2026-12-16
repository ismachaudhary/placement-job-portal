# Placement Job Portal: Technical Design Document

**Task:** PK-FS-W1-02 · **Author:** Isma Gull · **Status:** Draft for review

## 1. Overview

A portal where candidates find and apply for opportunities, employers post them and review applicants, and admins keep the platform safe.

**Stack:** Laravel 13, Vue 3, Inertia, Tailwind, MySQL 8, Sanctum.

**Assumption:** the brief mentions 12 business modules without naming them. The 12 below are my proposed breakdown.

## 2. Requirement analysis

**M** = Mandatory, **S** = Stretch.

| # | Module | Persona | User story | Tag |
|---|---|---|---|---|
| 1 | Authentication and roles | All | As a user, I can register, log in and reset my password. | M |
| 2 | Candidate profile | Candidate | As a candidate, I can maintain my education, location and résumé. | M |
| 3 | Company profile | Employer | As an employer, I can create and edit my company. | M |
| 4 | Opportunity management | Employer | As an employer, I can create, publish and close opportunities. | M |
| 5 | Search and filtering | Candidate | As a candidate, I can filter opportunities by keyword, city, type and skill. | M |
| 6 | Skills | Candidate, Employer | As a user, I can tag a profile or opportunity with skills. | M |
| 7 | Applications | Candidate | As a candidate, I can apply once to an opportunity and withdraw. | M |
| 8 | Application tracking | Employer, Candidate | As an employer, I can change a status; as a candidate, I can see its history. | M |
| 9 | Admin moderation | Admin | As an admin, I can verify companies, remove posts and suspend users. | M |
| 10 | Notifications | All | As a user, I am told when something relevant changes. | S |
| 11 | Activity logs | Admin | As an admin, I can audit important actions. | S |
| 12 | Dashboard and reports | All | As a user, I can see counts and trends for my role. | S |

## 3. Database design (3NF)

```mermaid
erDiagram
    users ||--o| candidate_profiles : has
    users ||--o{ companies : owns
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
        enum role "candidate, employer, admin"
        timestamp suspended_at "nullable"
    }
    candidate_profiles {
        bigint id PK
        bigint user_id FK,UK
        string headline
        string city
        string university
        smallint graduation_year
        string resume_path "nullable"
    }
    companies {
        bigint id PK
        bigint owner_id FK
        string name
        string slug UK
        string city
        timestamp verified_at "nullable"
    }
    opportunities {
        bigint id PK
        bigint company_id FK
        string title
        text description
        enum type "job, internship"
        string city
        boolean is_remote
        enum status "draft, published, closed"
        date deadline
        timestamp published_at "nullable"
        timestamp deleted_at "nullable"
    }
    skills {
        bigint id PK
        string name UK
    }
    opportunity_skill {
        bigint opportunity_id PK,FK
        bigint skill_id PK,FK
    }
    candidate_skill {
        bigint candidate_profile_id PK,FK
        bigint skill_id PK,FK
    }
    applications {
        bigint id PK
        bigint candidate_profile_id FK
        bigint opportunity_id FK
        enum status "submitted, reviewing, shortlisted, rejected, hired, withdrawn"
        text cover_letter "nullable"
        timestamp applied_at
    }
    application_status_histories {
        bigint id PK
        bigint application_id FK
        bigint changed_by FK
        string from_status "nullable"
        string to_status
        text note "nullable"
        timestamp created_at
    }
    notifications {
        uuid id PK
        string type
        string notifiable_type
        bigint notifiable_id
        json data
        timestamp read_at "nullable"
    }
    activity_logs {
        bigint id PK
        bigint user_id FK "nullable"
        string action
        string subject_type
        bigint subject_id
        json properties "nullable"
        timestamp created_at
    }
```

### 3.1 Constraints

| Table | Constraint |
|---|---|
| applications | `UNIQUE (candidate_profile_id, opportunity_id)` prevents duplicate applications |
| opportunity_skill | `PRIMARY KEY (opportunity_id, skill_id)` |
| candidate_skill | `PRIMARY KEY (candidate_profile_id, skill_id)` |
| candidate_profiles | `UNIQUE (user_id)` |
| users, companies, skills | Unique `email`, `slug` and `name` respectively |

Foreign keys cascade on pivot rows. Companies, opportunities and applications use restrict, so history is not lost by accident.

### 3.2 Indexing strategy

| Query | Index |
|---|---|
| Filter published opportunities by type and city | `opportunities (status, type, city)` |
| List open opportunities by deadline | `opportunities (status, deadline)` |
| Employer's own posts | `opportunities (company_id, status)` |
| Keyword search | `FULLTEXT (title, description)` |
| Find opportunities by skill | `opportunity_skill (skill_id, opportunity_id)` |
| Search candidates by city and year | `candidate_profiles (city, graduation_year)` |
| Search candidates by skill | `candidate_skill (skill_id, candidate_profile_id)` |
| Applicants per opportunity | `applications (opportunity_id, status)` |
| Status timeline | `application_status_histories (application_id, created_at)` |
| Unread notifications | `notifications (notifiable_type, notifiable_id, read_at)` |
| Audit a record | `activity_logs (subject_type, subject_id, created_at)` |

Indexes will be checked with `EXPLAIN` on seeded data.

### 3.3 Design decisions

- `applications.status` repeats the latest history entry. This is a deliberate denormalization for fast filtering; both are written in one database transaction.
- A withdrawn application keeps its row, so the candidate cannot reapply to the same opportunity.
- The table is named `opportunities` because Laravel already uses `jobs` for its queue.

## 4. System architecture

```mermaid
flowchart LR
    V[Vue 3 pages] -->|Inertia| W[Web routes]
    A[API clients] -->|Sanctum| R["/api/v1 routes"]
    W --> C[Controllers]
    R --> C
    C --> F[Form Requests]
    C --> P[Policies]
    C --> S[Services]
    S --> M[Eloquent models]
    M --> DB[(MySQL)]
    S --> Q[Queued jobs]
    Q --> N[Notifications and logs]
```

1. A Vue page sends an Inertia request to a web route; external clients call a versioned API route.
2. A Form Request validates input and a Policy checks permission.
3. The controller calls a Service, which holds the business rules and transactions.
4. Slow work such as email runs as a queued job after the transaction commits.
5. Web requests return an Inertia page; API requests return JSON resources.

## 5. RBAC permission matrix

**Own** = only records that belong to the user or their company.

| Action | Candidate | Employer | Admin |
|---|---|---|---|
| View published opportunities | Yes | Yes | Yes |
| Edit candidate profile | Own | No | No |
| View candidate profile | Own | Applicants only | Yes |
| Create or edit company | No | Own | Yes |
| Verify company | No | No | Yes |
| Create or edit opportunity | No | Own | No |
| Remove opportunity | No | Own | Yes |
| Apply or withdraw | Own | No | No |
| View applications | Own | Own | Yes |
| Change application status | No | Own | No |
| Manage skill list | No | No | Yes |
| Suspend users | No | No | Yes |
| View activity logs | No | No | Yes |

Public registration offers only the candidate and employer roles. Admins are created by a seeder or command.

## 6. Six-week implementation plan

| Week | Deliverables | Key risk | Mitigation |
|---|---|---|---|
| 1 | Setup and this design | Schema mistakes | Review before migrating |
| 2 | Migrations, models, factories, seeders, roles, policies | Authorization gaps | Feature tests per role |
| 3 | Profiles, companies, opportunities, skills | Scope growth | Mandatory items first |
| 4 | Search, filtering, applications, status history | Slow or duplicate queries | Eager loading, `EXPLAIN`, unique constraint |
| 5 | Versioned API, queues, notifications, admin tools | Queue failures | Retries and failed-job review |
| 6 | Testing, CI, security review, documentation, demo | Late bugs | Feature freeze mid-week |

## 7. Synthetic dataset plan

Only fake data from Laravel factories, with `example.com` email addresses.

| Data | Count |
|---|---|
| Admins | 1 |
| Employers and companies | 10 |
| Candidates | 100 |
| Skills | 30 |
| Opportunities | 200 |
| Applications | 500 |
