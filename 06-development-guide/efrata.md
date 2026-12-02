# EFOY – Detailed Development and Setup Guide
## Efrata: Speech-to-Text (STT), Text-to-Speech (TTS), and Voice Integration

**Developer:** Efrata  
**Project:** Efoy – AI-Powered Mental Wellness Platform  
**Component:** Zemede Voice Processing Service  
**Development Period:** 4 Weeks (28 Days)  
**Primary Working Directory:** `services/voice`

---

# 1. Your Responsibility in Efoy

Efoy is a mental wellness platform that connects patients with therapists and provides an AI Wellness Companion called **Zemede**.

Zemede communicates with patients through voice conversations. Patients should be able to speak naturally, answer questions, and listen to Zemede's responses.

Your responsibility is to develop the voice processing layer that makes this interaction possible.

You are responsible for:

1. Speech-to-Text (STT): converting a patient's spoken words into text.
2. Text-to-Speech (TTS): converting Zemede's written responses into spoken audio.
3. Audio processing and validation.
4. English and Amharic language support.
5. Integrating voice processing with Gelila's AI agent.
6. Integrating the voice services with Eyerus's Flutter application.
7. Testing and documenting the complete voice interaction.

## 1.1 What You Are NOT Responsible For

You are not responsible for:

- Developing Zemede's intelligence or conversation logic.
- Implementing LangGraph workflows.
- Managing patient accounts.
- Developing the Flutter interface.
- Managing the PostgreSQL database.
- Developing the React application.
- Implementing therapist reports.

These responsibilities belong to other developers.

---

# 2. Understand the Efoy Architecture

Before writing code, understand how your component fits into the complete system.

```text
                    PATIENT
                       |
                       v
              FLUTTER APPLICATION
                    EYERUS
                       |
                Patient speaks
                       |
                       v
                AUDIO INPUT
                       |
                       v
             EFRATA: STT SERVICE
                       |
                Transcribed text
                       |
                       v
              GELILA: ZEMEDE AI
             FastAPI + LangGraph
                       |
                AI-generated text
                       |
                       v
             EFRATA: TTS SERVICE
                       |
                Generated audio
                       |
                       v
              FLUTTER APPLICATION
                    EYERUS
                       |
                       v
               Patient hears Zemede
```

## 2.1 How the Components Communicate

| Component | Developer | Responsibility |
|---|---|---|
| Flutter mobile application | Eyerus | Microphone, voice interface and audio playback |
| Voice processing service | Efrata | STT, TTS and audio processing |
| Zemede AI agent | Gelila | Conversation logic and AI responses |
| Main backend | Robel | Authentication, authorization and shared data |
| Real-time communication | Tsion | Real-time communication and related integration |
| React web application | Nardos | Patient and therapist platform |

## 2.2 Important Architecture Rule

There must be only one Zemede AI agent.

Your voice service is not another AI agent. It is a service that converts audio into text and text into audio.

The expected flow is:

1. Eyerus captures the patient's voice.
2. Efrata's STT service converts it into text.
3. Gelila's agent receives the text.
4. Gelila's agent generates a response.
5. Efrata's TTS service converts the response into audio.
6. Eyerus plays the audio.

Your service must not independently access the database or create a separate patient memory system.

---

# 3. Tools and Software You Need to Install

Complete the following setup before implementation.

## 3.1 Install Git

Git is required to manage your code and collaborate with the team.

**Step 1:** Download Git:

https://git-scm.com/downloads

**Step 2:** Install Git for Windows.

You can keep the default installation options.

**Step 3:** Open PowerShell and verify:

```powershell
git --version
```

**Step 4:** Configure your Git identity if you have not configured it before:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use the email associated with your GitHub account.

## 3.2 Install Python

The voice service will use Python and FastAPI.

**Recommended version:** Python 3.12.

Python 3.12 is a suitable starting point for compatibility with audio-processing libraries and AI service SDKs.

**Step 1:** Download Python:

https://www.python.org/downloads/

**Step 2:** Install Python 3.12.

During installation:

- Enable `Add Python to PATH`.
- Select the standard installation.
- Complete the installation.

**Step 3:** Open a new PowerShell terminal.

Verify:

```powershell
python --version
```

Expected:

```text
Python 3.12.x
```

If Python is not recognized, try:

```powershell
py -3.12 --version
```

If Python 3.12 is not installed, install it before continuing.

## 3.3 Install Visual Studio Code

VS Code is recommended for developing and debugging the voice service.

Download:

https://code.visualstudio.com/

Install the following extensions:

- Python (Microsoft)
- Pylance (Microsoft)
- Python Debugger (Microsoft)
- Docker (Microsoft)
- GitLens (optional)
- REST Client (optional)

These extensions are useful for Python development, API testing and debugging.

## 3.4 Install FFmpeg

FFmpeg is useful for inspecting and converting audio formats.

It may be required depending on the recording format Flutter produces and the STT provider's requirements.

**Step 1:** Download FFmpeg for Windows:

https://ffmpeg.org/download.html

Choose a trusted Windows build linked from the official FFmpeg download page.

**Step 2:** Extract the downloaded archive.

For example:

```text
C:\ffmpeg
```

The executable should be located at:

```text
C:\ffmpeg\bin\ffmpeg.exe
```

**Step 3:** Add the following directory to your Windows PATH:

```text
C:\ffmpeg\bin
```

To do this:

1. Search Windows for `Environment Variables`.
2. Open `Edit the system environment variables`.
3. Select `Environment Variables`.
4. Find `Path` under your user variables.
5. Select `Edit`.
6. Add `C:\ffmpeg\bin`.
7. Save the changes.
8. Restart PowerShell.

**Step 4:** Verify:

```powershell
ffmpeg -version
```

You should see FFmpeg version information.

## 3.5 Install Docker Desktop

Docker will be used to package and run the voice service consistently.

Download:

https://www.docker.com/products/docker-desktop/

Install Docker Desktop and follow its setup instructions.

Verify:

```powershell
docker --version
docker compose version
```

You can postpone Docker installation until the service works locally, but Docker support must be completed before final delivery.

## 3.6 Install Postman (Optional)

Postman can be used to test the STT and TTS endpoints.

Download:

https://www.postman.com/downloads/

Alternatively, use FastAPI's built-in Swagger documentation at:

```text
http://localhost:8001/docs
```

You do not need both Postman and Swagger to test the endpoints.

---

# 4. Get the Efoy Project and Prepare Your Working Environment

All development must happen inside the existing Efoy Git repository.

**Do not create a separate repository for the voice service.**

Open PowerShell.

### Step 1: Navigate to the project

Use the actual location of your Efoy repository.

For the team's current project location:

```powershell
cd C:\Users\hp\Downloads\Efoy
```

### Step 2: Verify the project

```powershell
Get-ChildItem
```

You should see folders such as:

```text
apps
docs
services
```

### Step 3: Check the Git branch

```powershell
git status
git branch
```

### Step 4: Update your local develop branch

```powershell
git checkout develop
git pull origin develop
```

If your local changes are not committed, commit or safely preserve them before pulling.

### Step 5: Create your feature branch

```powershell
git checkout -b feature/voice-services
```

Your work should remain on this branch until it is ready for a Pull Request.

---

# 5. Create the Voice Service

Your implementation belongs in:

```text
Efoy/services/voice
```

From the Efoy root, execute:

```powershell
New-Item -ItemType Directory -Force services\voice
cd services\voice
```

## 5.1 Create a Python Virtual Environment

A virtual environment keeps the voice service's dependencies separate from other Python projects.

Run:

```powershell
py -3.12 -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this for the current terminal session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```powershell
.\.venv\Scripts\Activate.ps1
```

Your terminal should now show something similar to:

```text
(.venv) PS C:\Users\...\Efoy\services\voice>
```

## 5.2 Upgrade pip

```powershell
python -m pip install --upgrade pip
```

## 5.3 Install the Initial Dependencies

Run:

```powershell
pip install fastapi "uvicorn[standard]" python-multipart
pip install pydantic-settings python-dotenv
pip install httpx
pip install pytest pytest-asyncio
pip install soundfile
```

These packages provide:

| Package | Purpose |
|---|---|
| FastAPI | Build the voice service API |
| Uvicorn | Run the FastAPI application |
| python-multipart | Receive uploaded audio files |
| Pydantic Settings | Manage application configuration |
| python-dotenv | Read environment variables |
| HTTPX | Communicate with external APIs |
| Pytest | Automated testing |
| pytest-asyncio | Test asynchronous operations |
| SoundFile | Inspect and process supported audio files |

Do not install every possible audio or AI library. Install provider-specific SDKs only after selecting the providers.

For example, if your selected provider requires a particular SDK, install that SDK and record it in `requirements.txt`.

## 5.4 Save Installed Dependencies

Run:

```powershell
pip freeze > requirements.txt
```

This records your current environment's installed packages.

For a production-ready dependency file, review it and remove unrelated packages before committing.

---

# 6. Create the Project Folder Structure

From:

```text
Efoy/services/voice
```

Create the following structure:

```text
voice/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── health.py
│   │       ├── stt.py
│   │       └── tts.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── logging.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── stt.py
│   │   └── tts.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── stt_service.py
│   │   ├── tts_service.py
│   │   ├── audio_service.py
│   │   └── language_service.py
│   │
│   ├── providers/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── stt_provider.py
│   │   └── tts_provider.py
│   │
│   └── utils/
│       ├── __init__.py
│       ├── audio_validation.py
│       └── file_handling.py
│
├── tests/
│   ├── test_health.py
│   ├── test_stt.py
│   ├── test_tts.py
│   └── test_audio.py
│
├── samples/
│   └── README.md
│
├── docs/
│   ├── provider-evaluation.md
│   ├── api-documentation.md
│   ├── integration-guide.md
│   └── testing-report.md
│
├── requirements.txt
├── Dockerfile
├── .env
├── .env.example
├── .gitignore
└── README.md
```

You can create the initial folders with:

```powershell
$folders = @(
    "app",
    "app\api",
    "app\api\routes",
    "app\core",
    "app\schemas",
    "app\services",
    "app\providers",
    "app\utils",
    "tests",
    "samples",
    "docs"
)

foreach ($folder in $folders) {
    New-Item -ItemType Directory -Force $folder
}
```

Create the Python files:

```powershell
$files = @(
    "app\__init__.py",
    "app\main.py",
    "app\api\__init__.py",
    "app\api\routes\__init__.py",
    "app\api\routes\health.py",
    "app\api\routes\stt.py",
    "app\api\routes\tts.py",
    "app\core\__init__.py",
    "app\core\config.py",
    "app\core\logging.py",
    "app\schemas\__init__.py",
    "app\schemas\stt.py",
    "app\schemas\tts.py",
    "app\services\__init__.py",
    "app\services\stt_service.py",
    "app\services\tts_service.py",
    "app\services\audio_service.py",
    "app\services\language_service.py",
    "app\providers\__init__.py",
    "app\providers\base.py",
    "app\providers\stt_provider.py",
    "app\providers\tts_provider.py",
    "app\utils\__init__.py",
    "app\utils\audio_validation.py",
    "app\utils\file_handling.py",
    "tests\test_health.py",
    "tests\test_stt.py",
    "tests\test_tts.py",
    "tests\test_audio.py",
    "samples\README.md",
    "docs\provider-evaluation.md",
    "docs\api-documentation.md",
    "docs\integration-guide.md",
    "docs\testing-report.md",
    "README.md",
    "Dockerfile",
    ".env.example",
    ".gitignore"
)

foreach ($file in $files) {
    New-Item -ItemType File -Force $file
}
```

Do not overwrite existing files without checking their contents first.

---

# 7. Configure Environment Variables

Your provider credentials must never be written directly into Python source files.

Create `.env.example`:

```env
APP_NAME=Efoy Voice Service
APP_ENV=development
APP_HOST=0.0.0.0
APP_PORT=8001

STT_PROVIDER=
TTS_PROVIDER=

STT_API_KEY=
TTS_API_KEY=

AGENT_SERVICE_URL=http://localhost:8000
```

Create your local `.env` using the same structure and enter the credentials for your selected providers.

Do not commit `.env`.

Your `.gitignore` should contain:

```gitignore
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.env
*.log
temp/
uploads/
```

If provider credentials are shared with the team, use an approved secure method. Do not send API keys through GitHub commits or public messages.

---

# 8. First Implementation: FastAPI Health Endpoint

Before integrating STT or TTS, make sure your FastAPI application runs.

Open:

```text
app/main.py
```

Implement:

```python
from fastapi import FastAPI
from app.api.routes.health import router as health_router

app = FastAPI(
    title="Efoy Voice Service",
    description="Speech processing service for Zemede",
    version="1.0.0",
)

app.include_router(health_router)


@app.get("/")
async def root():
    return {
        "service": "Efoy Voice Service",
        "status": "running",
    }
```

Open:

```text
app/api/routes/health.py
```

Implement:

```python
from fastapi import APIRouter

router = APIRouter()


@router.get("/health")
async def health():
    return {
        "status": "healthy",
        "service": "voice",
    }
```

Run the service from `services/voice`:

```powershell
uvicorn app.main:app --reload --host 0.0.0.0 --port 8001
```

Open:

```text
http://localhost:8001
```

Then open:

```text
http://localhost:8001/health
```

Finally, open:

```text
http://localhost:8001/docs
```

You should see the FastAPI Swagger documentation.

**Expected result:** Your voice service runs independently and exposes a working health endpoint.

Do not proceed to provider integration until this works.

---

# 9. Research and Select STT/TTS Providers

Before implementing provider-specific code, evaluate available services.

Possible providers to investigate include:

- Google Cloud Speech-to-Text and Text-to-Speech.
- Gemini audio capabilities, where appropriate.
- Other speech providers with verified Amharic support.

Official starting points:

- Google Cloud Speech-to-Text: https://cloud.google.com/speech-to-text
- Google Cloud Text-to-Speech: https://cloud.google.com/text-to-speech
- Gemini API: https://ai.google.dev/gemini-api/docs

These are candidates for evaluation, not a requirement to use a particular provider.

## 9.1 Provider Evaluation Criteria

Test:

1. English STT accuracy.
2. Amharic STT accuracy.
3. English TTS quality.
4. Amharic TTS quality.
5. API latency.
6. Pricing.
7. Audio format support.
8. API reliability.
9. Privacy and data-retention policies.

Create:

```text
docs/provider-evaluation.md
```

Document your findings.

| Criterion | Provider A | Provider B |
|---|---|---|
| English STT | Test result | Test result |
| Amharic STT | Test result | Test result |
| English TTS | Test result | Test result |
| Amharic TTS | Test result | Test result |
| Latency | Measured result | Measured result |
| Pricing | Actual pricing | Actual pricing |
| Privacy | Policy reviewed | Policy reviewed |

Do not invent accuracy percentages or latency measurements.

**Deliverable:** Provider comparison and recommendation submitted to Gelila before committing to the final implementation.

---

# 10. Implement Speech-to-Text (STT)

STT is the first major functionality.

## 10.1 Expected Workflow

1. Patient speaks through Flutter.
2. Flutter captures audio.
3. Flutter sends audio to your endpoint.
4. Your service validates the recording.
5. Your STT provider processes the audio.
6. Your service returns the transcription.
7. The transcription is passed to Gelila's agent.

## 10.2 Endpoint

```http
POST /api/v1/stt/transcribe
```

Use multipart form data.

Expected inputs:

| Field | Type | Description |
|---|---|---|
| audio | File | Audio recording |
| language | String | `en`, `am`, or `auto` |
| session_id | String | Current session identifier |

## 10.3 Expected Response

```json
{
  "success": true,
  "transcription": {
    "text": "I have been feeling stressed recently.",
    "language": "en",
    "confidence": null
  }
}
```

Confidence should be returned only if the selected provider supplies a meaningful confidence value.

## 10.4 Requirements

- Accept supported audio formats.
- Validate file size and duration.
- Support English.
- Support Amharic if the selected provider supports it.
- Handle empty audio.
- Handle unclear speech.
- Handle corrupted recordings.
- Handle provider failures.
- Return consistent error responses.
- Avoid logging sensitive transcripts.

## 10.5 Amharic Testing

Test natural Amharic recordings.

Examples:

```text
ዛሬ ትንሽ ደስ አላለኝም።
```

```text
በቅርቡ ብዙ ጭንቀት እየተሰማኝ ነው።
```

Check whether the returned text preserves what the speaker actually said.

Do not assume automatic language detection is accurate. Test it against explicitly selected language settings.

---

# 11. Implement Text-to-Speech (TTS)

Once STT works, implement TTS.

## 11.1 Expected Workflow

1. Gelila's agent generates a response.
2. The agent sends the response text to your TTS service.
3. Your service selects the appropriate language and voice.
4. The TTS provider generates audio.
5. Your service returns playable audio.
6. Eyerus's Flutter application plays the audio.

## 11.2 Endpoint

```http
POST /api/v1/tts/synthesize
```

Expected request:

```json
{
  "text": "I am here to listen. Can you tell me more about how you feel?",
  "language": "en",
  "voice": "default"
}
```

Expected response:

```json
{
  "success": true,
  "audio": {
    "format": "mp3",
    "language": "en",
    "audio_base64": "BASE64_AUDIO_DATA"
  }
}
```

This is an example contract. Agree on the final delivery format with Eyerus and Gelila.

Possible delivery methods include:

- Returning audio bytes directly.
- Returning a temporary audio URL.
- Returning base64-encoded audio.

Choose one method for the MVP. Do not return multiple copies of the same audio unnecessarily.

## 11.3 Voice Quality Requirements

Zemede should sound:

- Calm.
- Friendly.
- Respectful.
- Natural.
- Non-judgmental.
- Easy to understand.

Test the pronunciation of common English and Amharic phrases.

Avoid robotic, excessively energetic or commanding speech.

---

# 12. Language Support

The initial target languages are:

1. English.
2. Amharic.

Implement language handling so that:

- The patient's selected language can be passed to STT.
- Automatic detection can be used if reliable.
- The transcription response identifies the recognized language.
- The agent can receive the language information.
- TTS generates speech in the intended response language.

STT is not the same as translation.

If a patient speaks Amharic, the system should preserve the original Amharic transcription unless translation is explicitly requested.

If a provider cannot support a language, document that limitation and coordinate with Gelila rather than silently substituting another language.

---

# 13. Audio Processing

Implement reusable audio-processing functionality.

Your service should handle:

- File validation.
- Supported audio formats.
- Audio duration limits.
- File size limits.
- Audio conversion when required.
- Corrupted audio.
- Empty recordings.
- Temporary file cleanup.

Coordinate the expected audio format with Eyerus.

Do not assume Flutter's recorded audio automatically matches the provider's requirements.

Use FFmpeg only where necessary for conversion or inspection.

Temporary audio files must be deleted after processing unless a separately approved retention feature is implemented.

---

# 14. Integration with Gelila's Zemede Agent

This integration is essential.

You must coordinate with Gelila before implementing the complete conversation flow.

Agree on:

- Agent endpoint.
- Request format.
- Response format.
- Session identifier.
- Language field.
- Error handling.
- Authentication between services.

Your service should not duplicate Gelila's LangGraph conversation logic.

The intended sequence is:

```text
Flutter
  |
  | Audio
  v
Efrata STT
  |
  | Transcribed text
  v
Gelila's Zemede Agent
  |
  | AI response
  v
Efrata TTS
  |
  | Generated audio
  v
Flutter
```

The initial MVP can use sequential HTTP requests.

Real-time streaming can be considered later if the team has enough time and the experience requires it.

---

# 15. Integration with Eyerus's Flutter Application

Eyerus owns the mobile interface.

Your responsibility is to provide stable voice-processing APIs.

### Eyerus Is Responsible For

- Microphone permission.
- Recording controls.
- Uploading audio.
- Audio playback.
- Loading states.
- Voice session UI.
- Handling session status.

### Efrata Is Responsible For

- STT endpoint.
- TTS endpoint.
- Audio validation.
- Provider integrations.
- Language handling.
- API documentation.
- Error responses.

### Required Integration Test

1. Patient opens Zemede in Flutter.
2. Patient grants microphone permission.
3. Patient records a voice message.
4. Flutter uploads the recording.
5. STT returns the transcription.
6. The transcription reaches Gelila's agent.
7. The agent generates a response.
8. TTS generates the response audio.
9. Flutter plays the audio.
10. Patient can continue the conversation.

Microphone access must always be initiated with the patient's consent.

---

# 16. Testing Requirements

Use Pytest for automated tests.

Run:

```powershell
pytest
```

## 16.1 STT Tests

| Test | Expected Result |
|---|---|
| Valid English audio | English transcription |
| Valid Amharic audio | Amharic transcription, if supported |
| Empty audio | Validation error |
| Unsupported format | Clear error |
| Corrupted audio | Processing error |
| Provider unavailable | Graceful failure |
| Unclear speech | Appropriate no-speech or uncertain result |

## 16.2 TTS Tests

| Test | Expected Result |
|---|---|
| English text | Playable English audio |
| Amharic text | Playable Amharic audio, if supported |
| Empty text | Validation error |
| Long text | Controlled processing |
| Unsupported language | Clear error |
| Provider unavailable | Graceful failure |

## 16.3 Integration Tests

Test the complete STT → Agent → TTS flow.

A successful test means the patient can speak, receive a response and hear Zemede's voice.

Create a testing report:

```text
docs/testing-report.md
```

Use consented test recordings. Do not use real patient recordings without authorization and appropriate safeguards.

---

# 17. Privacy and Security

Voice data and mental wellness conversations are sensitive.

You must:

- Keep API keys in environment variables.
- Never expose provider credentials to Flutter.
- Use HTTPS in deployed environments.
- Validate uploaded audio.
- Restrict file size and processing duration.
- Avoid logging raw audio or sensitive transcripts.
- Delete temporary audio after processing.
- Avoid storing recordings by default.
- Review third-party provider data-retention policies.
- Ensure applicable consent before sending audio to external providers.
- Use authorized service-to-service communication.
- Avoid returning internal provider errors to clients.

Zemede must never activate the microphone silently.

---

# 18. Docker Setup

After your service works locally, create a Dockerfile.

Example starting point:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8001

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001"]
```

If your chosen audio-processing dependencies require FFmpeg or additional system libraries, update the Dockerfile accordingly.

Build:

```powershell
docker build -t efoy-voice .
```

Run:

```powershell
docker run --env-file .env -p 8001:8001 efoy-voice
```

Test:

```text
http://localhost:8001/health
```

Do not include `.env` or API keys in the Docker image.

---

# 19. Four-Week Development Schedule

## Week 1 – Environment Setup and Provider Research

Tasks:

1. Install Git.
2. Install Python 3.12.
3. Install VS Code.
4. Install FFmpeg.
5. Install Docker Desktop.
6. Clone or update the Efoy repository.
7. Create your feature branch.
8. Create the Python virtual environment.
9. Install initial dependencies.
10. Create the voice folder structure.
11. Implement FastAPI health endpoint.
12. Research STT and TTS providers.
13. Evaluate Amharic support.
14. Submit provider recommendation.

Deliverables:

- Working Python environment.
- Voice service structure.
- Working FastAPI server.
- Provider evaluation document.
- Environment configuration template.

## Week 2 – Speech-to-Text

Tasks:

1. Implement the STT provider.
2. Implement audio validation.
3. Implement the STT endpoint.
4. Test English transcription.
5. Test Amharic transcription.
6. Implement error handling.
7. Write unit tests.
8. Document the API.

Deliverables:

- Working STT endpoint.
- English transcription.
- Amharic support or documented limitation.
- Audio validation.
- Passing tests.

## Week 3 – Text-to-Speech and Integration

Tasks:

1. Implement the TTS provider.
2. Implement the TTS endpoint.
3. Test English voice generation.
4. Test Amharic voice generation.
5. Agree on audio response format.
6. Integrate STT with Gelila's agent.
7. Integrate TTS with the agent's responses.
8. Test with Eyerus's Flutter app.

Deliverables:

- Working TTS endpoint.
- Playable generated audio.
- Agent integration.
- Flutter integration.

## Week 4 – Complete Integration and Testing

Tasks:

1. Test full voice conversations.
2. Evaluate language quality.
3. Improve latency.
4. Improve error handling.
5. Review privacy and security.
6. Complete automated tests.
7. Add Docker support.
8. Update documentation.
9. Fix integration issues.
10. Prepare final demonstration.

Deliverables:

- Complete voice interaction.
- Dockerized service.
- Test report.
- API documentation.
- Final demonstration.

---

# 20. Git Workflow

From the Efoy root:

```powershell
cd C:\Users\hp\Downloads\Efoy
```

Check your branch:

```powershell
git branch
git status
```

Create your branch if you have not already:

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/voice-services
```

Commit STT:

```powershell
git add services/voice
git commit -m "feat(voice): implement speech-to-text"
```

Commit TTS:

```powershell
git add services/voice
git commit -m "feat(voice): implement text-to-speech"
```

Commit integration:

```powershell
git add services/voice
git commit -m "feat(voice): integrate voice services with Zemede"
```

Push:

```powershell
git push -u origin feature/voice-services
```

Create a Pull Request targeting `develop`.

Never push directly to `main`.

---

# 21. Required Documentation

Maintain the following documents:

| File | Required Content |
|---|---|
| `README.md` | Installation, configuration and execution |
| `docs/provider-evaluation.md` | STT/TTS provider comparison |
| `docs/api-documentation.md` | API endpoints and schemas |
| `docs/integration-guide.md` | Instructions for Eyerus and Gelila |
| `docs/testing-report.md` | Test results and language quality |

Also maintain a development log:

```markdown
# Development Log

## Date

## Tasks Completed

## Files Created or Modified

## Tools and APIs Used

## Tests Performed

## Issues Encountered

## Solutions

## Pending Tasks

## Integration Dependencies
```

---

# 22. Definition of Done

Your implementation is complete when:

- [ ] Python environment is configured.
- [ ] FastAPI service runs independently.
- [ ] Health endpoint works.
- [ ] STT endpoint accepts valid audio.
- [ ] English STT works.
- [ ] Amharic STT works or limitations are documented.
- [ ] TTS endpoint generates playable audio.
- [ ] English TTS works.
- [ ] Amharic TTS works or limitations are documented.
- [ ] Audio validation is implemented.
- [ ] Provider errors are handled.
- [ ] API credentials are secured.
- [ ] Temporary audio is cleaned up.
- [ ] Unit tests pass.
- [ ] API documentation is complete.
- [ ] Gelila's agent integration works.
- [ ] Eyerus's Flutter integration works.
- [ ] Full voice conversation is demonstrated.
- [ ] Docker support is complete.
- [ ] README and integration documentation are complete.
- [ ] Changes are committed to your feature branch.

---

# 23. Final Demonstration Scenario

At the end of the development period, demonstrate this complete interaction:

**Step 1 – Patient starts a check-in**

The patient opens the Zemede companion in Flutter and accepts microphone access.

**Step 2 – Patient speaks**

Example:

"I have been feeling stressed recently, and I haven't been sleeping well."

**Step 3 – STT processes the recording**

Your service converts the recording into text.

**Step 4 – Zemede processes the text**

Gelila's agent receives the transcription and generates a supportive response.

**Step 5 – TTS generates speech**

Your service converts the response into playable audio.

**Step 6 – Patient hears Zemede**

Flutter plays the generated audio.

**Step 7 – Patient continues**

The patient can respond again and continue the voice conversation.

Repeat the demonstration in Amharic if the selected providers support the required language capabilities.

---

# 24. Your First-Day Checklist

Start with these tasks in order:

- [ ] Install Git.
- [ ] Install Python 3.12.
- [ ] Install VS Code and Python extensions.
- [ ] Install FFmpeg.
- [ ] Install Docker Desktop.
- [ ] Open the Efoy repository.
- [ ] Create `feature/voice-services`.
- [ ] Create `services/voice`.
- [ ] Create and activate `.venv`.
- [ ] Install the initial Python packages.
- [ ] Create the project structure.
- [ ] Implement the FastAPI health endpoint.
- [ ] Verify `http://localhost:8001/docs`.
- [ ] Begin STT/TTS provider evaluation.
- [ ] Coordinate the API contract with Gelila and Eyerus.

**Do not begin by building the entire conversation system.** First prove that one audio recording can be transcribed correctly. Next prove that one text response can be converted into playable speech. Then integrate both capabilities with Zemede.

Your final responsibility is to make sure Efoy's patient can speak to Zemede and hear Zemede respond through the Flutter application.