# Advance AI Video Assistant

## Overview

AI Video Assistant is an intelligent meeting analysis tool that converts audio, video, and YouTube content into actionable insights. It automatically transcribes meetings, generates summaries, extracts important information, and enables users to chat with their meeting recordings using Retrieval-Augmented Generation (RAG).

## Features

✅ Upload any audio/video file or provide a YouTube URL

✅ English transcription using local Whisper AI

✅ Hindi & Hinglish transcription using Sarvam AI

✅ Automatic meeting summaries in concise bullet points

✅ Action item extraction with owners and deadlines

✅ Key decision extraction

✅ Open questions and follow-up tracking

✅ Chat with your meeting recordings using RAG + ChromaDB

✅ Export reports in PDF or TXT format

---

## Tech Stack

* Python
* OpenAI Whisper (Local Transcription)
* Sarvam AI (Hindi/Hinglish Transcription)
* LangChain LCEL
* Mistral AI
* ChromaDB
* HuggingFace Embeddings
* Streamlit

---

## How It Works

1. Upload a meeting recording or provide a YouTube URL.
2. The system transcribes the content using Whisper or Sarvam AI.
3. AI generates:

   * Meeting Summary
   * Action Items
   * Key Decisions
   * Open Questions
4. The transcript is stored in ChromaDB for semantic retrieval.
5. Users can ask questions about the meeting through a conversational interface.
6. Results can be exported as PDF or TXT reports.

---

## Installation

```bash
git clone <your-repository-url>
cd ai-video-assistant
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```
## License

This project is open-source and available under the MIT License.
