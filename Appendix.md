# APPENDIX A: Mandatory Project Report Supplement Form

**Project:** AI-Generated Adaptive Background Music for Businesses and Individuals (Zonedio)
**Course:** CENG 407, 2026-2027
**Team:** Azra Teköz, Beren Kıvraksal, Burak Tanrıverdi, Ceren Candemir, Karya Altundal

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

| Course / area | Topic | Purpose in the project |
| --- | --- | --- |
| Computer programming | Functions, data types, error handling | Writing the Python server and the TypeScript web application |
| Object-oriented programming | Classes, interfaces | Separating the language model and music services so that they can be replaced |
| Data structures and algorithms | Lists, queues, state handling | Queue of waiting songs, playlist order, ranking of similar songs, changing the mood only after three equal results |
| Database management systems | Relational design, transactions | PostgreSQL tables for accounts, moods, songs, playlists, limits and background jobs; locks so that two requests cannot pass a limit together |
| Software engineering | Requirements, architecture, testing, version control | Project reports, work plan, automated tests, Git branches and pull requests |
| Computer networks | HTTP, request and response, status codes | Communication between the web app, the server and the AI services |
| Information security | Encryption, hashing, access control | Encrypting service keys, hashing passwords and visitor addresses, checking access on the server for each request, limiting requests |
| Mathematics | Coordinates, value ranges, distance | Describing a mood with three scores between -1 and 1 (valence, texture, energy); finding the closest songs by the distance between the scores |
| Physics / signals | Digital audio and images | Audio formats, fading between songs, resizing and re-encoding photos |

## 2. Independent & Lifelong Learning: Newly Learned Tools and Techniques (PÇ4, PÇ11)

| Tool or technique | Use in the project |
| --- | --- |
| Next.js, React, TypeScript | Web application |
| FastAPI, Pydantic | Server and validation of requests and AI answers |
| Vision-language model API (DeepSeek) | Finding the mood of a place from one photo |
| Prompt writing | Instructions for mood analysis and song planning |
| ElevenLabs Music API | Generating music from a text description |
| SQLAlchemy, Alembic, Procrastinate | Database access, schema changes and background jobs |
| SeaweedFS (S3 interface) | Storing songs and profile pictures |
| Docker Compose | Running all services with one command |
| Vitest, Playwright, axe, pytest, Ruff, mypy | Tests, accessibility checks and code checks |
| Browser camera access (getUserMedia) | Taking a snapshot of the room |
| Web Audio API | Fading between two songs in the player |
| TanStack Query, Zustand | Loading data from the server and keeping the state of the player |
| Argon2, Fernet | Hashing passwords and encrypting service keys |

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

| Proposed | Current state | Reason |
| --- | --- | --- |
| ElevenLabs Music **or** ACE-Step | ElevenLabs is used. A local model or Google Lyria can replace it later | ElevenLabs needs no local GPU, so PyTorch and CUDA are not needed now |
| DeepSeek for image analysis and prompts | Kept. The client uses the OpenAI format, so another model can be used | Providers can be changed without rewriting the code |
| OpenCV and FFmpeg | Not used in the current code. Photos are processed with Pillow and in the browser. The MP3 file is saved as it comes from the music service | The current features only need resizing and cleaning of photos and the length of the song |
| Python backend, FastAPI, Next.js, React | Kept | - |
| Not specified | Added PostgreSQL, Procrastinate, SeaweedFS, Caddy and Docker Compose | Needed to store data, run long jobs and set up the system in the same way everywhere |

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

| Limitation | How it was considered |
| --- | --- |
| DeepSeek and ElevenLabs need a network connection | Network errors are handled; an unreachable or busy music service is a separate error case |
| The language model can answer slowly or in a wrong format | A time limit is set for each request; the answer is checked and asked for one more time |
| Music generation has a cost and takes time | Songs are made in the background and last 30 seconds to 5 minutes. Each person has a daily song limit (10 at the start), and the app makes no songs without a monthly budget |
| Large or unsuitable photos | Only JPEG, PNG and WEBP up to 10 MB are accepted; very large images are refused |
| Terms of the music provider | Only invited people can sign up. Public sign-up will stay closed until the music service is changed or written permission is received |
| A local model depends on GPU memory | The current version does not require a local model |
| Tests with real AI services cost money | Automated tests use sample services. The demo has generated songs with the real services; the new application has not been tried with them yet |

## 5. Addressing Future Requirements (PÇ3)

**Maintenance**

- Each part of the application has its own folder, and automated tests check that imports go in one direction.
- Strict type checks, code style checks and tests run with one script.
- TypeScript types are generated from the server description, so both sides use the same data shapes.
- Database changes are managed with migrations.
- There is no automatic backup yet. A daily copy of the database and the files is planned.
- Work is tracked in a project plan with a Gantt chart. The main functions of the full application are built. Testing in a real venue and a customer survey are planned for CENG 408.
- Texts are kept in Turkish and English language files.

**Growth in use**

- The design separates the web app, the server, the background worker, the database and file storage.
- A background worker makes the songs. The admin chooses how many it makes at the same time (1 to 3), and the other songs wait in a queue.
- Public routes have request limits, and each person has a daily song limit.
- The language model and music services are behind separate interfaces and can be replaced.
- Service keys are stored encrypted, and the encryption key can be changed.

**Hardware:** The project does not design hardware. The user needs a computer or phone with a browser, a camera and speakers.

## 6. Realistic Constraints and Conditions (PÇ3)

The Project Proposal Form identified **(a) economic** and **(e) ethical and legal** constraints.

| Constraint | Identified | Steps taken or planned |
| --- | --- | --- |
| a. Economic | Proposal: API fees and GPU cost per minute of music. Added later: paid credits are covered by the student team | Open-source tools; limited song length; request limits; a monthly budget and a daily song limit that the admin sets |
| b. Environment and sustainability | Software-only project. Proposal relates it to UN Goals 8 and 9 | No new hardware is produced; photos are made smaller before processing |
| c. Manufacturability | Not applicable | No hardware is manufactured or procured |
| d. Health and safety | Added later: the interface must be easy and accessible | Short three-step screens; the target is WCAG 2.2 AA, and automated accessibility checks run on all pages; tests on real phones are still to be done |
| e. Ethical and legal | Proposal: KVKK and GDPR, camera permission, no identifiable people, deleting images, playback rights | The camera reason is shown to the user; the user agrees before a photo goes to the AI service; the photo is kept only in memory and its metadata is removed; the model is told not to describe people. Added later: artist names are never sent to a model; the application has terms, a privacy notice and cookie choices, and a person with legal knowledge must still review them |
| f. Social and political | Added later: the users are venues and homes in Türkiye; a venue needs a music broadcast permit | Turkish and English interface; the permit stays the responsibility of the venue |

## 7. Individual Team Member Contributions (PÇ8)

| Member | Role | Completed tasks and deliverables |
| --- | --- | --- |
| Azra Teköz | Music generation | Music generation and storage in the demo; ElevenLabs client, song planning, song records, background song making, song routes with a limit for songs at the same time, AI settings and monthly budget in the current code; Literature & Technology Review; Software Architecture and Design report |
| Beren Kıvraksal | Music player | Bottom music player in the demo |
| Burak Tanrıverdi | Infrastructure and backend | Project proposal (proposer); repository setup; backend prototype; demo page with webcam capture; API base and project structure; design integration; accounts, playlists, search, notifications, reports and admin area; connection of the web app to the server; onboarding layout and cookie choices; Literature & Technology Review; Software Architecture and Design report; proposal version 3 |
| Ceren Candemir | Venue photo, mood and automatic mode | Prompt planning in the demo; mood analysis, photo cleaning, camera features, mood result and automatic mode in the current code; Literature & Technology Review; proposal version 3; Project Plan and Appendix wiki pages; CENG 407 final report |
| Karya Altundal | Web interface and design | Mood analysis and song prompt planning in the demo; early web screens with sample data; user pages and their server part before the restructure; music player, profile, start page and other screens in the current design; Product Vision and Scope report |

The first version of the project proposal was prepared by the team, with Burak Tanrıverdi as the proposer.