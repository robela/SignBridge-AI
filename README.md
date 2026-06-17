# SignBridge AI

## Breaking Communication Barriers with AI

SignBridge AI is a mobile-first accessibility platform designed to help Deaf and Hard-of-Hearing individuals communicate more effectively with hearing users. The platform converts spoken language into real-time text captions and sign-language representations, enabling inclusive communication in healthcare, education, workplaces, public services, and everyday interactions.

Built for the IBM AI Builders Challenge, SignBridge AI combines speech recognition, natural language processing, and sign-language visualization technologies to create an accessible and scalable communication solution.

---

## Problem Statement

Millions of Deaf and Hard-of-Hearing individuals face communication challenges in daily life due to the lack of accessible communication tools.

Traditional solutions often require:

* Human interpreters
* Specialized equipment
* Internet connectivity
* Limited language support

SignBridge AI addresses these challenges by providing a mobile-first AI-powered communication assistant that delivers real-time speech-to-text and sign-language output.

---

## Solution Overview

SignBridge AI enables seamless communication through:

1. Real-time Speech-to-Text transcription
2. Live caption generation
3. Text-to-Sign-Language conversion
4. Mobile-friendly accessibility interface
5. Multilingual support
6. Offline-friendly deployment options

---

## Key Features

### Real-Time Speech Recognition

* Converts spoken language into text instantly
* Supports live conversations
* Optimized for multilingual environments

### Live Captioning

* Displays captions in real time
* Improves communication in meetings, clinics, classrooms, and public spaces

### Text-to-Sign-Language

* Converts text into sign-language animations or video sequences
* Improves accessibility for Deaf users who primarily communicate using sign language

### Mobile-First Design

* Responsive user interface
* Android and iOS compatible
* Lightweight and accessible

### Multilingual Support

* English
* Amharic
* Additional languages can be added

### Accessibility-Focused UX

* Large text options
* High-contrast interface
* Simple navigation
* Touch-friendly controls

---

# System Architecture

```text
+----------------------+
|     User Speech      |
+----------+-----------+
           |
           v
+----------------------+
|   Speech Recognition |
|      (Whisper)       |
+----------+-----------+
           |
           v
+----------------------+
| Text Processing Layer|
+----------+-----------+
           |
           +-------------------+
           |                   |
           v                   v
+----------------+   +----------------------+
| Live Captions  |   | Sign Language Engine |
+----------------+   +----------------------+
           |                   |
           +---------+---------+
                     |
                     v
            +------------------+
            |  Mobile Client   |
            +------------------+
```

---

# Technology Stack

## Frontend

* React
* TypeScript
* Tailwind CSS
* Progressive Web App (PWA)

## Backend

* Python
* FastAPI
* REST APIs
* WebSocket Streaming

## AI Components

### Speech Recognition

* OpenAI Whisper
* Fine-tuned ASR models

### Natural Language Processing

* Language detection
* Text normalization

### Sign Language Module

* Avatar-based rendering
* Video-based sign generation

## Infrastructure

* Docker
* Azure
* GitHub Actions
* CI/CD Pipelines

---

# IBM Bob Usage

IBM Bob was utilized throughout the Software Development Lifecycle (SDLC) to accelerate development and improve software quality.

## Architecture Planning

IBM Bob assisted in:

* Designing system architecture
* Defining API workflows
* Designing service interactions
* Accessibility-focused solution planning

## Code Generation

IBM Bob generated:

* React UI components
* API endpoints
* Backend services
* Utility functions

## Refactoring and Modernization

IBM Bob helped:

* Improve code structure
* Optimize application architecture
* Enhance maintainability
* Reduce technical debt

## Test Generation

IBM Bob generated:

* Unit tests
* API tests
* Integration tests
* Accessibility test cases

## Documentation

IBM Bob assisted in creating:

* README documentation
* API specifications
* Deployment instructions
* User guides

## AI Workflow Design

IBM Bob helped design:

* Speech processing workflows
* Caption generation pipelines
* Sign-language rendering workflows
* Error handling strategies

---

# Installation

## Prerequisites

* Python 3.11+
* Node.js 20+
* Git
* Docker (optional)

---

## Clone Repository

```bash
git clone https://github.com/your-org/signbridge-ai.git

cd signbridge-ai
```

---

## Backend Setup

```bash
cd backend

python -m venv venv

source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run backend:

```bash
uvicorn app.main:app --reload
```

Backend available at:

```text
http://localhost:8000
```

---

## Frontend Setup

```bash
cd frontend

npm install
```

Run development server:

```bash
npm run dev
```

Frontend available at:

```text
http://localhost:3000
```

---

# API Endpoints

## Speech Recognition

```http
POST /api/v1/speech/transcribe
```

Input:

```json
{
  "audio": "file.wav"
}
```

Output:

```json
{
  "text": "Hello world"
}
```

---

## Sign Language Generation

```http
POST /api/v1/sign/generate
```

Input:

```json
{
  "text": "Hello world"
}
```

Output:

```json
{
  "video_url": "/signs/hello-world.mp4"
}
```

---

# Demo Instructions

## Scenario

A hearing person speaks into the mobile application.

### Step 1

Open SignBridge AI.

### Step 2

Tap the microphone button.

### Step 3

Speak a sentence.

Example:

```text
Hello, how are you today?
```

### Step 4

Observe live captions generated instantly.

### Step 5

Watch the sign-language avatar or video output.

### Step 6

Demonstrate accessibility benefits for communication.

---

# Future Enhancements

* Ethiopian Sign Language support
* Real-time avatar generation
* Offline speech recognition
* Multi-user conversations
* Healthcare communication assistant
* Educational accessibility tools
* Government service accessibility integration

---

# Social Impact

SignBridge AI promotes:

* Digital inclusion
* Accessibility
* Equal access to information
* Communication independence
* Inclusive public services

The project aims to empower Deaf and Hard-of-Hearing individuals by enabling effective communication across healthcare, education, workplaces, and everyday interactions.

---

# Contributors

Team SignBridge AI



---

# License

MIT License

Copyright (c) 2026 SignBridge AI
