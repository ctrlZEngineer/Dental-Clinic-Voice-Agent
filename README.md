# Dental Clinic Voice Agent

## About the Project
Many small dental clinics still book appointments over the phone. The receptionist can talk to only one person at a time, and patients often forget their appointments.

Our project is a voice agent for a dental clinic. The patient talks to it in English or Urdu on a web page, like a voice message. There is no phone call, the patient does not dial any number. It can book, change and cancel appointments. It also keeps the status of each appointment, makes reminder lists for the staff, and passes emergency calls to the receptionist.

The agent can detect English or Urdu by itself, and the patient can also change the language with a button. It understands mixed Urdu-English speech too. Before a call transcript is saved, the agent asks for the patient's permission (audio files are not stored).

The clinic has three roles: Admin, Receptionist and Doctor. The doctor has a separate read-only schedule view. The length of an appointment depends on the service (default 30 minutes), and the doctor's leave and holidays are blocked automatically. If the selected doctor is not free, the agent offers the next available doctor. Self-service rescheduling and cancellation are allowed up to 2 hours before the appointment.

For an emergency, like chest pain, difficulty in breathing, severe bleeding, unconsciousness or stroke symptoms, the agent creates a high-priority callback alert (10-minute clinic-hours SLA) and tells the patient to call emergency services.

This project is being developed at **Namal University, Mianwali** and covers two courses:
- **Software Engineering (CSC-331)**
- **Database Systems**

**Requirement Provider:** Mr. Muhammad Huzaifa, CEO, Cortex Digital Systems Pvt Ltd  
**Live Interactive Prototype:** https://smile-dental-clinic.hatchable.site/

---

## Tools We Use

### Planned Target Stack (SRS V1.0)
- **Website:** React, Vite, Tailwind CSS
- **Voice:** Vapi, Deepgram Nova-2, ElevenLabs, Uplift AI
- **AI model:** GPT-4o-mini
- **Server:** Python, FastAPI, SQLAlchemy, APScheduler
- **Database:** PostgreSQL (11 normalized tables)
- **Testing:** pytest, Postman
- **Hosting:** Render or Railway, Vercel

### Live Prototype Stack (`source/` on Hatchable)
- **Frontend:** Single-page HTML/CSS/JS (`public/index.html`)
- **Voice & AI:** Google Gemini (`api/stt.js`, `api/tts.js`)
- **Backend:** Hatchable serverless endpoints (`api/rpc.js`, `lib/core.js`)
- **Database:** Hatchable managed database
- **Hosting:** Hatchable

---

## Team
| Name | Roll No | Email |
| --- | :---: | --- |
| Adeel Ahmad Subhani | NUM-BSCS-2025-02 | bscs25f02@namal.edu.pk |
| Hania Nawab | NUM-BSCS-2025-17 | bscs25f17@namal.edu.pk |
| Muhammad Rehan | NUM-BSCS-2025-39 | bscs25f39@namal.edu.pk |
| Raheela Aziz | NUM-BSCS-2025-47 | bscs25f47@namal.edu.pk |

---

## Repository Structure
- **`Software Engineering/`** — CSC-331 deliverables:
  - **Milestone 1** — Project proposal
  - **Milestone 2** — Software Requirements Specification (SRS V1.0) and use case diagram
  - **Milestone 3** — Design Report PDF, 12 UML & DFD diagram PDFs, and paper-based prototypes (Patient & Staff Portals)
  - **Meeting Minutes** — Meeting notes containing client's requirements, meeting duration, and Milestone 3 approval notes
  - **Requirement Provider Document (`Dental_Voice_Agent_Requirements.pdf`)** — Initial system requirements, architecture, DFD, ERD, and prototype build plan provided by the Requirement Provider
- **`source/`** — Live Hatchable prototype source code (`api/`, `lib/`, `public/`, `scripts/`, `hatchable.toml`) and deployment guide
- **`Database Systems/`** — *(Upcoming)* Database design, schema, ERD, and SQL implementation files

---

## Running / Deploying the Prototype (`source/`)
> This code runs on the **Hatchable** platform and will not run as a plain Node.js server.

1. Create a new **Hatchable** project and upload the files from `source/` keeping the same folder paths.
2. Add `GEMINI_API_KEY` in the project environment settings (never commit API keys to GitHub).
3. Deploy the project, then open the live site once so the database tables are created automatically.
4. Run locally to generate SQL for the first admin account, then run the printed SQL in your Hatchable database:
   ```bash
   node scripts/make-admin.mjs "your-password"
   ```
5. Sign in as `admin` on the Staff Portal to create receptionist or doctor accounts.
