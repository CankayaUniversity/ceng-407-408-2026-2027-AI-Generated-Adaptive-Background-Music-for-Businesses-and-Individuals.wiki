# APPENDIX A: Mandatory Project Report Supplement Form

**Project:** AI-Generated Adaptive Background Music for Businesses and Individuals (Zonedio)
**Course:** CENG 407, 2026-2027
**Team:** Azra Teköz, Beren Kıvraksal, Burak Tanrıverdi, Ceren Candemir, Karya Altundal

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

From our computer programming courses we used functions, data types and error handling to write the Python server and the TypeScript web application. From object-oriented programming we used classes and interfaces to separate the language model and the music service, so that each of them can be replaced. From data structures and algorithms we used lists, queues and state handling for the queue of waiting songs, the playlist order, the ranking of similar songs and the rule that changes the mood only after three equal results.

From database management systems we used relational design and transactions. PostgreSQL tables keep the accounts, moods, songs, playlists, limits and background jobs, and locks make sure that two requests cannot pass a limit together. From software engineering we used requirements, architecture, testing and version control in the project reports, the work plan, the automated tests, and the Git branches and pull requests.

From computer networks we used HTTP requests, responses and status codes for the communication between the web application, the server and the AI services. From information security we used encryption, hashing and access control. Service keys are encrypted, passwords and visitor addresses are hashed, access is checked on the server for each request, and the number of requests is limited.

From mathematics we used coordinates, value ranges and distance. A mood is described with three scores between -1 and 1 (valence, texture and energy), and the closest songs are found by the distance between these scores. From physics and signals we used digital audio and images for the audio formats, the fade between songs, and the resizing and re-encoding of photos.

## 2. Independent & Lifelong Learning: Newly Learned Tools and Techniques (PÇ4, PÇ11)

For the web application we learned Next.js, React and TypeScript. TanStack Query loads the data from the server, and Zustand keeps the state of the player. We used the camera access of the browser (getUserMedia) to take a snapshot of the room and the Web Audio API to fade between two songs.

For the server we learned FastAPI and Pydantic, which also check the requests and the AI answers. SQLAlchemy, Alembic and Procrastinate are used for database access, schema changes and background jobs. SeaweedFS stores the songs and profile pictures through the S3 interface. Argon2 hashes the passwords, and Fernet encrypts the service keys. Docker Compose runs all services with one command.

For the AI part we learned to use the DeepSeek vision-language model API to find the mood of a place from one photo and the ElevenLabs Music API to generate music from a text description. We also learned to write prompts for mood analysis and song planning. For tests, accessibility checks and code checks we learned Vitest, Playwright, axe, pytest, Ruff and mypy.

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

The proposal named ElevenLabs Music or ACE-Step for music generation. We use ElevenLabs because it needs no local GPU, so PyTorch and CUDA are not needed now. A local model or Google Lyria can replace it later. DeepSeek is still used for image analysis and prompts, as proposed. The client uses the OpenAI format, so another model can be used without rewriting the code.

The proposal also named OpenCV and FFmpeg, but the current code uses neither of them. Photos are processed with Pillow and in the browser, and the MP3 file is saved as it comes from the music service. The current features only need the resizing and cleaning of photos and the length of the song.

The Python backend, FastAPI, Next.js and React did not change. We added PostgreSQL, Procrastinate, SeaweedFS, Caddy and Docker Compose, which the proposal did not name. We needed them to store data, run long jobs and set up the system in the same way everywhere.

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

DeepSeek and ElevenLabs need a network connection. Network errors are handled, and an unreachable or busy music service is a separate error case. The language model can answer slowly or in a wrong format, so each request has a time limit, and the answer is checked and asked for one more time if it is wrong.

Music generation takes time and costs money. For this reason, songs are made in the background and last from 30 seconds to 5 minutes. Each person has a daily song limit, which is 10 at the start, and the application makes no songs without a monthly budget. Tests with real AI services also cost money, so the automated tests use sample services. The demo has generated songs with the real services, but the new application has not been tried with them yet.

Large or unsuitable photos are another limitation. Only JPEG, PNG and WEBP photos up to 10 MB are accepted, and very large images are refused. The terms of the music provider also limit us. Only invited people can sign up, and public sign-up will stay closed until the music service is changed or written permission is received. A local model would depend on GPU memory, but the current version does not require one.

## 5. Addressing Future Requirements (PÇ3)

To make maintenance easier, each part of the application has its own folder, and automated tests check that imports go in one direction. Strict type checks, code style checks and tests run with one script. TypeScript types are generated from the server description, so both sides use the same data shapes. Database changes are managed with migrations, and texts are kept in Turkish and English language files. There is no automatic backup yet, but a daily copy of the database and the files is planned.

Work is tracked in a project plan with a Gantt chart. The main functions of the full application are built. Testing in a real venue and a customer survey are planned for CENG 408.

To handle more users, the design separates the web application, the server, the background worker, the database and the file storage. The background worker makes the songs. The admin chooses how many songs it makes at the same time, from 1 to 3, and the other songs wait in a queue. Public routes have request limits, and each person has a daily song limit. The language model and music services are behind separate interfaces and can be replaced. Service keys are stored encrypted, and the encryption key can be changed.

The project does not design hardware, so we did not plan extra hardware capacity. The user needs a computer or phone with a browser, a camera and speakers.

## 6. Realistic Constraints and Conditions (PÇ3)

The Project Proposal Form identified economic constraints (a) and ethical and legal constraints (e). The other constraints below were considered during the project.

For the economic constraints, the proposal named API fees and the GPU cost per minute of music. Later we added that paid credits are covered by the student team. To keep the cost low, we use open-source tools, limit the song length and the number of requests, and let the admin set a monthly budget and a daily song limit.

For the environment and sustainability, this is a software-only project, and the proposal relates it to UN Goals 8 and 9. No new hardware is produced, and photos are made smaller before processing. Manufacturability does not apply, because no hardware is manufactured or procured.

For health and safety, we added later that the interface must be easy to use and accessible. The screens are short and have three steps. Our target is WCAG 2.2 AA, and automated accessibility checks run on all pages. Tests on real phones are still to be done.

For the ethical and legal constraints, the proposal named KVKK and GDPR, camera permission, no identifiable people, the deletion of images and playback rights. The application shows the user why it needs the camera, and the user agrees before a photo goes to the AI service. The photo is kept only in memory, its metadata is removed, and the model is told not to describe people. Later we added that artist names are never sent to a model. The application has terms, a privacy notice and cookie choices, and a person with legal knowledge must still review them.

For the social and political constraints, we added later that the users are venues and homes in Türkiye and that a venue needs a music broadcast permit. The interface is in Turkish and English, and the permit stays the responsibility of the venue.

## 7. Individual Team Member Contributions (PÇ8)

Azra Teköz worked on music generation. Azra built the music generation and storage in the demo. In the current code, Azra wrote the ElevenLabs client, song planning, song records, background song making, the song routes with a limit for songs at the same time, the AI settings and the monthly budget. Azra also worked on the Literature & Technology Review and the Software Architecture and Design report.

Beren Kıvraksal worked on the music player and built the bottom music player in the demo.

Burak Tanrıverdi worked on the infrastructure and the backend. Burak was the proposer of the project and prepared the repository, the backend prototype and the demo page with webcam capture. In the current code, Burak built the API base and the project structure, integrated the design, and added the accounts, playlists, search, notifications, reports and admin area. Burak also connected the web application to the server and added the onboarding layout and the cookie choices. Burak worked on the Literature & Technology Review, the Software Architecture and Design report and version 3 of the proposal.

Ceren Candemir worked on the venue photo, the mood and the automatic mode. Ceren built the prompt planning in the demo. In the current code, Ceren wrote the mood analysis, photo cleaning, camera features, mood result and automatic mode. Ceren also worked on the Literature & Technology Review, version 3 of the proposal, the Project Plan and Appendix wiki pages and the CENG 407 final report.

Karya Altundal worked on the web interface and the design. Karya built the mood analysis and song prompt planning in the demo, the early web screens with sample data, and the user pages with their server part before the restructure. In the current design, Karya made the music player, the profile, the start page and other screens. Karya also wrote the Product Vision and Scope report.

The first version of the project proposal was prepared by the team, with Burak Tanrıverdi as the proposer.
