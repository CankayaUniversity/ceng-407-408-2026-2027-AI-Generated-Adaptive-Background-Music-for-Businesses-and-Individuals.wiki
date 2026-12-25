## Work Packages

### Documents

| ID | Work package | Member | Start | End | Status | Where |
| --- | --- | --- | --- | --- | --- | --- |
| WP1 | Project proposal (first version) | Burak (proposer), team | TBD | TBD | Done | Proposal form |
| WP2 | Literature and technology review | Azra, Ceren, Burak | 2026-11-13 | 2026-11-15 | Done | docs/ on main |
| WP3 | Product vision and scope | Karya | 2026-11-29 | 2026-11-29 | Done | docs/ on main |
| WP4 | Proposal form update (v3) | Ceren, Burak | 2026-12-12 | 2026-12-13 | Done | Word file |
| WP5 | Project Plan wiki page | Ceren | 2026-12-12 | 2026-12-13 | Done | GitHub Wiki |
| WP6 | System architecture and design decisions | Azra, Burak | TBD | 2026-12-13 | Done | docs/ on main |
| WP7 | Project report appendix | Ceren | 2026-12-24 | 2026-12-25 | Done | GitHub Wiki |
| WP8 | CENG 407 final report submission | Ceren | 2026-12-24 | 2026-12-25 | Done | Google Docs |
| WP9 | CENG 407 presentation (proof of concept demo) | All members | TBD | 2026-12-28 | Planned |  |

### Setup and early prototypes

| ID | Work package | Member | Start | End | Status | Where |
| --- | --- | --- | --- | --- | --- | --- |
| WP10 | Repository, project rules and infrastructure files | Burak | 2026-11-12 | 2026-11-14 | Done | main |
| WP11 | Backend API prototype (mood, prompts, music) | Burak | 2026-11-14 | 2026-11-14 | Done, not merged | feat/api-backend-scaffold |
| WP12 | Web UI screens with mock data | Karya | 2026-11-15 | 2026-11-15 | Done, not merged | feat/web-dashboard |

### CENG 407 demo pipeline

| ID | Work package | Member | Start | End | Status | Where |
| --- | --- | --- | --- | --- | --- | --- |
| WP13 | Demo skeleton and webcam capture | Burak | 2026-11-24 | 2026-11-24 | Done | demo |
| WP14 | Mood analysis | Karya | 2026-11-27 | 2026-11-27 | Done | demo |
| WP15 | Prompt planning | Ceren | 2026-11-27 | 2026-11-27 | Done | demo |
| WP16 | Music generation and storage | Azra | 2026-12-04 | 2026-12-04 | Done | demo |
| WP17 | Bottom music player | Beren | 2026-12-08 | 2026-12-08 | Done | demo |
| WP18 | Generate button for each planned song | Burak | 2026-12-08 | 2026-12-08 | Done | demo |
| WP19 | Photo upload | TBD | TBD | TBD | Replaced by WP27 | demo |
| WP20 | Demo testing, fixes and merge to main | TBD | TBD | TBD | Replaced by the new application on main | demo |

### New application on main

| ID | Work package | Member | Start | End | Status | Where |
| --- | --- | --- | --- | --- | --- | --- |
| WP25 | New project structure, design integration and API base | Burak | 2026-12-23 | 2026-12-24 | Done | main |
| WP26 | Web screens and music player | Karya | 2026-12-23 | 2026-12-24 | Done | main |
| WP27 | Venue photo and mood | Ceren | 2026-12-24 | 2026-12-24 | Done | main |
| WP28 | Automatic mode | Ceren | 2026-12-24 | 2026-12-24 | Done | main |
| WP29 | Music client, song planning, background song making and AI settings | Azra | 2026-12-24 | 2026-12-25 | Done | main |
| WP30 | Connect sign-in and AI settings to the features | Burak | 2026-12-24 | 2026-12-25 | Done | main |
| WP31 | Accounts, playlists, search, notifications, reports and admin area | Burak | 2026-12-24 | 2026-12-25 | Done | main |
| WP32 | Onboarding layout, page titles and cookie choices | Burak | 2026-12-25 | 2026-12-25 | Done | main |
| WP33 | Test of the application with the real AI services | All members | 2026-12-25 | 2026-12-25 | Done | main |

### CENG 408 full application

| ID | Work package | Member | Start | End | Status | Where |
| --- | --- | --- | --- | --- | --- | --- |
| WP21 | Full web application (backend, storage, UI, accounts, plans, admin) | All members | 2026-12-23 | TBD | In progress | main |
| WP22 | Adaptive features (mood tuning, larger playlists, auto adaptation) | All members | 2026-12-23 | TBD | In progress | main |
| WP23 | Testing, deployment and customer survey | TBD | TBD | TBD | Planned |  |
| WP24 | CENG 408 final report and presentation | All members | TBD | TBD | Planned |  |

## Gantt Chart

```mermaid
gantt
    title Project Plan
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Documents
    WP2 Literature and technology review (Azra, Ceren, Burak) :done, 2026-11-13, 3d
    WP3 Product vision and scope (Karya) :done, 2026-11-29, 1d
    WP4 Proposal form update (v3) (Ceren, Burak) :done, 2026-12-12, 2d
    WP5 Project Plan wiki page (Ceren) :done, 2026-12-12, 2d
    WP6 System architecture and design decisions (Azra, Burak) :done, milestone, 2026-12-13, 0d
    WP7 Project report appendix (Ceren) :done, 2026-12-24, 2d
    WP8 CENG 407 final report submission (Ceren) :done, milestone, 2026-12-25, 0d
    WP9 CENG 407 presentation and demo (All members) :milestone, 2026-12-28, 0d
    section Setup
    WP10 Repository project rules and infrastructure files (Burak) :done, 2026-11-12, 3d
    WP11 Backend API prototype (mood prompts music) (Burak) :done, 2026-11-14, 1d
    WP12 Web UI screens with mock data (Karya) :done, 2026-11-15, 1d
    section CENG 407
    WP13 Demo skeleton and webcam capture (Burak) :done, 2026-11-24, 1d
    WP14 Mood analysis (Karya) :done, 2026-11-27, 1d
    WP15 Prompt planning (Ceren) :done, 2026-11-27, 1d
    WP16 Music generation and storage (Azra) :done, 2026-12-04, 1d
    WP17 Bottom music player (Beren) :done, 2026-12-08, 1d
    WP18 Generate button for each planned song (Burak) :done, 2026-12-08, 1d
    section New application
    WP25 Project structure design and API base (Burak) :done, 2026-12-23, 2d
    WP26 Web screens and music player (Karya) :done, 2026-12-23, 2d
    WP27 Venue photo and mood (Ceren) :done, 2026-12-24, 1d
    WP28 Automatic mode (Ceren) :done, 2026-12-24, 1d
    WP29 Music client, song making and AI settings (Azra) :done, 2026-12-24, 2d
    WP30 Connect sign-in and AI settings (Burak) :done, 2026-12-24, 2d
    WP31 Accounts, playlists, search, reports and admin area (Burak) :done, 2026-12-24, 2d
    WP32 Onboarding layout and cookie choices (Burak) :done, 2026-12-25, 1d
    WP33 Test with the real AI services (All members) :done, 2026-12-25, 1d
```