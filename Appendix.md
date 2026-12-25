# APPENDIX A: Mandatory Project Report Supplement Form

**Project:** AI-Generated Adaptive Background Music for Businesses and Individuals (Zonedio)
**Course:** CENG 407, 2026-2027
**Team:** Azra Teköz, Beren Kıvraksal, Burak Tanrıverdi, Ceren Candemir, Karya Altundal

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

From our programming, data structures and software engineering courses we used object-oriented design, queues, testing and version control to build the web application and the server. From database management systems we used relational design and transactions for accounts, songs, playlists and limits. From computer networks and information security we used HTTP, encryption, password hashing and access control.

From mathematics we used coordinates and distance. A mood is described with three scores between -1 and 1 (valence, texture and energy), and the songs closest to a mood are found by the distance between these scores. From physics and signals we used digital audio and images for the fade between songs and the resizing of photos.

## 2. Independent & Lifelong Learning: Newly Learned Tools and Techniques (PÇ4, PÇ11)

We learned to find the mood of a place from one photo with the DeepSeek vision-language model, to generate music from text with the ElevenLabs Music API, and to write prompts for both. For the web application we learned Next.js, React, TypeScript and the camera and audio features of the browser. For the server we learned FastAPI, SQLAlchemy, background jobs with Procrastinate, file storage with SeaweedFS and Docker Compose. For automated tests we learned Vitest, Playwright and pytest.

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

The proposal named ElevenLabs Music or ACE-Step for music generation. We chose ElevenLabs because it needs no local GPU, so PyTorch and CUDA are not needed now. DeepSeek, FastAPI, Next.js and React are used as proposed. OpenCV and FFmpeg are not used, because Pillow and the browser are enough for the photos and the songs are saved as they come from the music service. We added PostgreSQL, Procrastinate, SeaweedFS, Caddy and Docker Compose to store data, make songs in the background and run the system in the same way everywhere.

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

Music generation takes time and costs money. For this reason, songs are made in the background, last from 30 seconds to 5 minutes, and are limited by a daily song limit for each person and a monthly budget. DeepSeek and ElevenLabs need a network connection and can answer slowly or fail, so requests have time limits and errors are handled. Only JPEG, PNG and WEBP photos up to 10 MB are accepted.

Tests with real AI services also cost money, so the automated tests use sample services. The demo has generated songs with the real services, but the new application has not been tried with them yet. The terms of the music provider are another limitation, so only invited people can sign up for now.

## 5. Addressing Future Requirements (PÇ3)

The needs of a venue can change. A café can become busier, change its style or open a second room. The user can take a new photo, describe the place in words or change the mood by hand, and automatic mode follows the activity in the room. If many more venues use the system, new songs wait in a queue while saved songs keep playing, and the admin can change the song limits and the budget. If the music service becomes too expensive or stops, it can be replaced by another service or a local model.

In CENG 408 we plan to test the system in a real venue, ask customers about the music and use their answers to improve the choice of songs. We also plan a daily backup and an automatic mode that asks for new songs when no saved song fits the room. The project does not design hardware. A venue can use its own computer or phone, camera and speakers, and extra capacity would be needed only for a local music model.

## 6. Realistic Constraints and Conditions (PÇ3)

The proposal identified economic constraints (a) and ethical and legal constraints (e). For the cost of the AI services, we use open-source tools, a monthly budget and a daily song limit. For KVKK and GDPR, the user agrees before a photo goes to the AI service, the photo is not stored, and the model is told not to describe people. Artist names are never sent to a model. The legal texts must still be reviewed by a person with legal knowledge.

The other constraints were considered during the project. For sustainability (b), no new hardware is produced, and the proposal relates the project to UN Goals 8 and 9. Manufacturability (c) does not apply to a software project. For health and safety (d), the interface is simple, and our accessibility target is WCAG 2.2 AA. For the social and political dimension (f), the interface is in Turkish and English, and the music broadcast permit stays the responsibility of the venue.

## 7. Individual Team Member Contributions (PÇ8)

- Azra Teköz: Music generation with ElevenLabs, song planning, background song making, song limits and monthly budget, Literature & Technology Review, Software Architecture and Design report
- Beren Kıvraksal: Music player, song queue and playback controls, song search, bottom music player of the demo
- Burak Tanrıverdi: Project proposal, project structure and server base, accounts, playlists, notifications, reports, admin area, connection of the web application to the server, Literature & Technology Review, Software Architecture and Design report
- Ceren Candemir: Photo and mood analysis, camera features, automatic mode, prompt planning of the demo, Literature & Technology Review, Project Plan and Appendix wiki pages, CENG 407 final report
- Karya Altundal: Web interface and design, profile, start page and other screens, mood analysis and prompt planning of the demo, Product Vision and Scope report
