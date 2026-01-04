# MeetMind

Main Aim of This project is to Build a multi-language AI agent to transcribe, summarize, and answer questions from meetings using Whisper and LLM-based RAG;
To Implement consent-based recording, cross-lingual semantic search, and action-item extraction, processing long-form audio with scalable backend architecture.

Tech stack

Frontend

React / Next.js

Chrome Extension (JS)

Backend

Python + Flask (or FastAPI)

Celery (background jobs)

AI

Whisper (STT)

GPT / LLaMA (Summary & Q&A)

FAISS / Chroma (Vector DB)

Database

PostgreSQL (metadata)

Object storage (audio files)

Phases of This project
Phase 0:
 User-authorized meeting recording
 Multi-language transcription
 Meeting summary
 Question-answering
 Secure storage

Phase 1:
FrontEnd

Phase 2:




 PHASE 0: PLANNING (DO NOT SKIP)
0.1 Define Core Features (MVP)

✔ User-authorized meeting recording
✔ Multi-language transcription
✔ Meeting summary
✔ Question-answering
✔ Secure storage



 PHASE 1: SYSTEM ARCHITECTURE
[Frontend]
   ↓
[Audio Capture]
   ↓
[Backend API]
   ↓
[Speech-to-Text (Whisper)]
   ↓
[Translation (Optional)]
   ↓
[Vector DB]
   ↓
[LLM (Summary + Q&A)]

 PHASE 2: TECH STACK 
Frontend

React / Next.js

Chrome Extension (JS)

Backend

Python + Flask (or FastAPI)

Celery (background jobs)

AI

Whisper (STT)

GPT / LLaMA (Summary & Q&A)

FAISS / Chroma (Vector DB)

Database

PostgreSQL (metadata)

Object storage (audio files)

 PHASE 3: AUDIO CAPTURE (CRITICAL)
STEP 3.1 – Build Chrome Extension
What it does:

Captures:

Tab audio

Microphone audio

User clicks Start Recording

Permissions:
"tabCapture",
"activeTab",
"storage"

Output:
STEP 3.2 – Upload Audio to Backend

Send audio file via REST API

Store temporarily

 PHASE 4: SPEECH-TO-TEXT (MULTI-LANGUAGE)
STEP 4.1 – Install Whisper
pip install openai-whisper

STEP 4.2 – Transcribe Audio
import whisper

model = whisper.load_model("base")
result = model.transcribe("meeting.wav")

print(result["language"])
print(result["text"])


✔ Auto language detection
✔ Mixed languages supported

STEP 4.3 – Store Transcript

Save:

Full text

Detected language

Timestamps

 PHASE 5: TRANSLATION (OPTIONAL BUT RECOMMENDED)
Strategy:

Keep original transcript

Create English version

translated_text = llm_translate(original_text)

 PHASE 6: DATA STORAGE
STEP 6.1 – Database Schema (Simplified)
Meetings Table
id
user_id
language
created_at

Transcripts Table
meeting_id
original_text
translated_text

STEP 6.2 – Vector Storage

Split transcript into chunks:

300–500 tokens


Create embeddings → store in FAISS / Chroma

 PHASE 7: MEETING SUMMARY ENGINE
STEP 7.1 – Summary Prompt
Summarize the meeting.
Extract:
- Key points
- Decisions
- Action items
- Deadlines

STEP 7.2 – Store Summary

Save summary in DB

 PHASE 8: QUESTION ANSWERING (RAG)
STEP 8.1 – Question Flow
User Question
   ↓
Embed Question
   ↓
Retrieve Relevant Chunks
   ↓
LLM Answer

STEP 8.2 – Example

 Who is responsible for deployment?

Answer from transcript context.

 PHASE 9: FRONTEND DASHBOARD
Pages:

Upload / Record

Meeting list

Transcript viewer

Summary panel

Ask questions

 PHASE 10: SECURITY & CONSENT (MANDATORY)

✔ Recording indicator
✔ Consent checkbox
✔ Delete meeting data
✔ Secure storage

Display message:

“This meeting is being recorded and transcribed.”

 PHASE 11: DEPLOYMENT
Backend:

Docker

AWS / Azure / GCP

Storage:

S3-like object storage

 PHASE 12: TESTING

✔ Multi-language audio
✔ Mixed speakers
✔ Long meetings
✔ Low audio quality

 PHASE 13: ADVANCED FEATURES (OPTIONAL)

Speaker diarization

Real-time summaries

Calendar integration

Slack / Email summaries

 FINAL OUTPUT

You will have:

 Multi-language meeting recorder

 AI summary generator

  Smart Q&A assistant

 Cross-language support


