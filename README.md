JusticeBot - Voice*-to-FIR Drafter (BNSS 2023 compliant)
> **Project status:** Early-stage prototype for hackathon development. Generated complaint drafts require review by qualified legal professionals or authorised officials.

JusticeBot is an conversational AI tool that addresses the "14-hour gap" problem in crime reporting in India. We use the latest Indic ASR and LLMs to automatically transform a victim's statement into a structured complaint draft intended for review by the user, legal-aid personnel, or authorised officials

---

The Problem
* Under-reporting: ~65% of crimes in India go unreported because victims are afraid, don't know the legal procedure or can't access station staff easily.
* The Complexity Gap: The changeover from IPC to BNSS 2023 has left a vacuum of legal knowledge among citizens.
* Timeliness: FIR delays mean the loss of critical evidence.

Our Solution: The Justice Loop
1. Voice Interview: The victim uses their phone or a web interface to dictate their experience in their native language (i.e., Regional languages).
2. ASR Transcription: We use IndicWhisper (AI4Bharat) for high accuracy regional language processing.
3. Legal Intelligence: GPT-4o extracts the key details of the incident and our specialized BNS Classifier assigns the correct section(s) under the 2023 law.
4. Instant Drafting: The engine then generates a professionally formatted PDF of the FIR, ready to be sent.

---

Current Status: Checkpoint 1 (MVP)
* Functional CLI Pipeline: We've built a working tool that processes .wav files and generates .pdf reports.
* BNS 2023 Logic: We've included the logic for the top 10 most frequently reported crimes (Theft, Assault, Fraud, etc.)
* Entity Extraction: The system accurately identifies the Complainant, Accused, Date, and Location.
* Multilingual Base: We've tested our basic engine for Hindi-English (Hinglish) speech.

---

Next Moves (Phase 2 & Beyond)

1. The Interface (Hackathon Phase 2)
* React Web UI: We're going to build a mobile-first dashboard so it's easy to use anywhere.
* FastAPI Integration: We'll wrap our Python code into a high-performance API to ensure real-time responses.
* Live Recording: Users will be able to record photos, audio and video directly through the web browser or through app.
* To cloud server for another safety copy with us(in case of any deletion).

2. Institutional Integration
* Direct-to-SP Delivery: We'll set up automatic email delivery to the SP office, as required by BNSS.
* Blockchain Hash: We'll use Polygon to store a hash of each FIR, preventing tampering and proving the time of filing.
* NGO/Legal Dashboard: We want to create a portal for legal aid societies to help victims generate and review their drafted FIRs.


3. Multi-Channel Reach (Future Roadmap)
* WhatsApp API: We'll deploy our bot on WhatsApp, a platform many victims already use.
* IndicTTS: We plan to use AI4Bharat's Text-to-Speech feature so the drafted FIR can be read back to the victim for verification.
* Also to publish this on internet so that every crime is visible and makes easy to show the proof, Is for government is looking after these cases or not.

---

Tech Stack
* Transcription: IndicWhisper (AI4Bharat) / OpenAI Whisper
* LLM Engine: GPT-4o / Claude 3.5
* Backend: FastAPI, Python
* Frontend: React, Tailwind CSS
* Database: Supabase (PostgreSQL)
* PDF Engine: ReportLab (Devanagari Font Support)
