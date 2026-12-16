<div align="center">

<img src="https://i.ibb.co/5hNpHbYY/Chat-GPT-Image-Sep-20-2026-03-25-50-PM.png" alt="NEXUS Attend logo" height="110">

# NEXUS Attend

**AI-powered classroom attendance using face and voice recognition**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Database-3FCF8E?logo=supabase&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-SVM-F7931E?logo=scikitlearn&logoColor=white)

[Live Demo](https://nexus-attend.streamlit.app) · [Quick Start](#quick-start) · [How It Works](#how-it-works) · [Report a Bug](https://github.com/Ayush-0915/Nexus-Attend/issues)

</div>

---

## Overview

Manual roll calls take class time and are easy to get wrong. NEXUS Attend lets a teacher mark attendance from classroom photos or a short audio recording, **review the results**, and then save them. Students sign in with their face, join subjects through a code or QR link, and track their own attendance.

## Features

| Student portal | Teacher portal |
| --- | --- |
| Face-based registration and login | Password login with bcrypt hashing |
| Optional voice enrollment | Subject creation and management |
| Join a subject by code or link | QR code and link sharing |
| Per-subject attendance totals | Attendance from multiple classroom photos |
| Unenroll from a subject | Attendance from classroom audio |
| | Review before saving, plus session history |

## How It Works

```mermaid
flowchart LR
    T([Teacher]) --> P[Classroom photos]
    T --> A[Classroom audio]
    P --> F[dlib face embeddings<br>128-d] --> S[Linear SVM +<br>distance check]
    A --> V[Split on silence] --> R[Resemblyzer embeddings] --> C[Cosine similarity]
    S --> Q{Teacher review}
    C --> Q
    Q -->|Confirm| DB[(Supabase)]
    Q -->|Discard| X([Nothing saved])
```

| Pipeline | Method | Match rule |
| --- | --- | --- |
| Face | dlib detection and encoding, linear SVM classification | Euclidean distance ≤ `0.6` |
| Voice | Silence-based segmentation, Resemblyzer encoding | Cosine similarity ≥ `0.55`, segments of 0.3 s or longer |

Thresholds live in `src/pipelines/`. Tune them on your own classroom data.

## Tech Stack

| Layer | Tools |
| --- | --- |
| App and UI | Streamlit |
| Face recognition | dlib, face_recognition_models, scikit-learn |
| Voice recognition | Resemblyzer, librosa |
| Database | Supabase (PostgreSQL) |
| Security | bcrypt |
| Utilities | NumPy, pandas, Pillow, segno |

## Quick Start

**Prerequisites:** Python 3.10+ (3.11 recommended), Git, a Supabase project, a camera, and a microphone for voice features.

### 1. Clone and install

```bash
git clone https://github.com/Ayush-0915/Nexus-Attend.git
cd Nexus-Attend

python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Create the database

Run this in the Supabase SQL editor:

```sql
create table teachers (
  teacher_id bigint generated always as identity primary key,
  username   text not null unique,
  password   text not null,
  name       text not null
);

create table students (
  student_id      bigint generated always as identity primary key,
  name            text not null,
  face_embedding  jsonb,
  voice_embedding jsonb
);

create table subjects (
  subject_id   bigint generated always as identity primary key,
  subject_code text not null unique,
  name         text not null,
  section      text not null,
  teacher_id   bigint not null references teachers on delete cascade
);

create table subject_students (
  student_id bigint references students on delete cascade,
  subject_id bigint references subjects on delete cascade,
  primary key (student_id, subject_id)
);

create table attendance_logs (
  id          bigint generated always as identity primary key,
  student_id  bigint not null references students on delete cascade,
  subject_id  bigint not null references subjects on delete cascade,
  "timestamp" timestamp not null,
  is_present  boolean not null default false
);

alter table teachers         enable row level security;
alter table students         enable row level security;
alter table subjects         enable row level security;
alter table subject_students enable row level security;
alter table attendance_logs  enable row level security;
```

### 3. Add secrets

Create `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "https://your-project-ref.supabase.co"
SUPABASE_KEY = "your-service-role-key"
```

> [!WARNING]
> With Row Level Security enabled and no policies, the app needs the **service role** key. It bypasses all access rules, so keep it server-side only and never commit it.

### 4. Run

```bash
streamlit run app.py
```

Open `http://localhost:8501`.

## Usage

**Teacher:** register → create a subject → share the code or QR → add classroom photos or record audio → review → confirm and save.

**Student:** capture your face → register (voice optional) → enroll with the subject code → view attendance.

## Project Structure

```text
Nexus-Attend/
├── app.py                  # Entry point and routing
├── requirements.txt
└── src/
    ├── components/         # Dialogs, cards, header, footer
    ├── database/           # Supabase client and queries
    ├── pipelines/          # Face and voice recognition
    ├── screens/            # Home, student and teacher screens
    └── ui/                 # Shared styling
```

## Deployment

On Streamlit Community Cloud, set `app.py` as the main file and add both secrets in the app settings. If you deploy under your own domain, update `app_domain` in `src/components/dialog_share_subject.py` so join links point to your app.

## Privacy and Limitations

This app stores **biometric data** (face and voice embeddings). Before real-world use:

- Get informed consent and offer a non-biometric alternative.
- Define how long data is kept and how it can be deleted.
- **There is no liveness detection.** A photo or recording of a student may be accepted, so treat FaceID as a convenience, not proof of identity.
- Teacher registration is open to anyone who can reach the app.
- Accuracy depends on lighting, camera quality and background noise, and has not been benchmarked.

## Roadmap

- [ ] Liveness detection
- [ ] Automated tests and database migrations
- [ ] CSV export and date filters
- [ ] Duplicate-session protection
- [ ] Confidence scores and manual overrides

## Contributing

Issues and pull requests are welcome. Create a focused branch, test both portals, and never commit secrets or biometric data.

## Author

**Ayush** · [@Ayush-0915](https://github.com/Ayush-0915)

---

<div align="center">

If this project helped you, consider giving it a ⭐

</div>
