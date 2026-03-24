# Voice Live Bot - Complete Setup & Deployment Guide

## Overview
This guide provides step-by-step instructions to set up and run the Voice Live Bot application with Azure Foundry Agent integration.

**Architecture:**
```
Frontend (React + Vite) ↔ WebSocket ↔ Backend (FastAPI) ↔ Azure Voice Live SDK
                                                                    ↓
                                                      Azure AI Foundry Agent
```

---

## Prerequisites

- **Windows PowerShell** (or command prompt)
- **Python 3.10+** installed
- **Node.js 18+** and npm installed
- **Azure CLI** installed (`az` command)
- **Azure Subscription** with Voice Live and AI Foundry Agent configured
- **Azure Credentials:**
  - Endpoint URL
  - API Key (for model mode only)
  - Agent Name
  - Project Name
  - Agent ID (optional)

---

## Step 1: Clone or Extract Project

Extract the project to your desired location:
```powershell
cd C:\your\project\path\voicebot
```

---

## Step 2: Configure Environment Variables

### Create `.env` File

1. Copy the example environment file:
```powershell
copy example.env .env
```

2. Edit `.env` with your Azure credentials:
```env
# Azure Voice Live Endpoint and API Key
AZURE_VOICELIVE_ENDPOINT="https://your-resource.services.ai.azure.com/"
AZURE_VOICELIVE_API_KEY="your-api-key-here"

# Mode: "agent" or "model"
VOICELIVE_MODE=agent

# Agent Configuration (required for agent mode)
AZURE_VOICELIVE_AGENT_NAME="your-agent-name"
AZURE_VOICELIVE_PROJECT="your-project-name"
AZURE_VOICELIVE_AGENT_ID="agent-name:version"

# Optional: Other settings
VOICELIVE_VOICE="en-US-Ava:DragonHDLatestNeural"
VOICELIVE_TEMPERATURE=0.7
VOICELIVE_INSTRUCTIONS="You are a helpful AI assistant..."
```

**Important:** 
- For **Agent Mode**: Authentication uses Azure credentials (no API key needed for runtime)
- For **Model Mode**: Authentication uses API key

---

## Step 3: Set Up Backend (Python)

### 3.1 Create Virtual Environment

```powershell
cd C:\your\project\path\voicebot
python -m venv .venv
```

### 3.2 Activate Virtual Environment

```powershell
.venv\Scripts\Activate.ps1
```

You should see `(.venv)` prefix in your terminal.

### 3.3 Install Python Dependencies

```powershell
pip install -r requirements.txt
```

This installs:
- `azure-ai-voicelive` (Azure Voice Live SDK)
- `fastapi` (Web framework)
- `uvicorn` (ASGI server)
- `python-dotenv` (Environment variables)
- `azure-identity` (Azure authentication)
- And other dependencies

---

## Step 4: Set Up Frontend (React)

### 4.1 Navigate to Frontend Directory

```powershell
cd frontend
```

### 4.2 Install Node Dependencies

```powershell
npm install
```

This installs:
- React
- Vite (build tool)
- TypeScript
- And development dependencies

---

## Step 5: Azure Authentication (Agent Mode Only)

**If you're using Agent Mode**, you must authenticate with Azure:

```powershell
az login
```

This will:
1. Open your browser to Azure login page
2. Ask you to sign in with your Microsoft account
3. Select your Azure subscription

**Output:**
```
[Tenant and subscription selection]
No     Subscription name              Subscription ID
-----  ---------------------------    -----------
[1] *  Azure subscription 1           26d50722-2891-...
```

Confirm the subscription selection by pressing Enter.

---

## Step 6: Start Backend Server

In the root project directory (activate venv first if not already done):

```powershell
.venv\Scripts\python.exe -m uvicorn app:app --host localhost --port 8000 --reload
```

**Expected Output:**
```
INFO:     Application startup complete
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Waiting for application startup.
```

**Backend Server is running on:** `http://localhost:8000`

---

## Step 7: Start Frontend Server (New Terminal)

Open a **new PowerShell terminal** and navigate to the frontend folder:

```powershell
cd C:\your\project\path\voicebot\frontend
npm run dev
```

**Expected Output:**
```
  VITE v5.4.21  ready in 950 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: http://192.168.x.x:5173/
```

**Frontend Server is running on:** `http://localhost:5173`

---

## Step 8: Open Application in Browser

Open your browser and navigate to:
```
http://localhost:5173
```

You should see:
- **Purple Voice Orb** in the center
- **"Let's talk"** heading
- **"Start session"** button
- Settings panel (top right)

---

## Step 9: Test Voice Session

### 9.1 Check Settings (Agent Mode)

1. Click the **Settings icon** (gear icon) in top right
2. Verify:
   - **Mode:** `agent`
   - **Agent Name:** Set (e.g., `voicebotdemo`)
   - **Project:** Set (e.g., `proj-default`)
   - **Voice:** Select your preferred voice
   - **Temperature:** 0.7 (default)

### 9.2 Start a Session

1. Click **"Start session"** button
2. Wait for "Connecting..." state
3. You'll see the orb change colors as it processes

### 9.3 Speak to the Agent

1. Click the **microphone button** to start recording
2. Speak naturally (e.g., "Hello, how are you?")
3. Release the mic button when done
4. Wait for the agent's response
5. The response will play through your speakers

### 9.4 View Transcript

- User messages appear on the left
- Agent responses appear on the right
- Enable **Closed Captions (CC)** to see real-time transcripts

### 9.5 End Session

Click the **red stop button** (X) to end the conversation.

---

## Troubleshooting

### Error: "Agent Name and Project are required"

**Solution:**
- Open Settings panel
- Ensure `Agent Name` and `Project` are filled in
- Check `.env` file has correct values
- Refresh browser (Ctrl+R)

---

### Error: "Key authentication is not supported in Agent mode"

**Solution:**
- You're using API key but agent mode requires Azure login
- Run: `az login`
- Ensure `.env` has `VOICELIVE_MODE=agent`
- Restart backend server

---

### Error: "Failed to connect to backend"

**Solution:**
- Check backend server is running on `http://localhost:8000`
- Check frontend is running on `http://localhost:5173`
- Verify no port conflicts (8000, 5173)
- Check firewall allows local connections

---

### Error: "Default credentials cannot be obtained"

**Solution:**
- Run Azure login: `az login`
- Verify subscription is correct: `az account show`
- For agent mode, DefaultAzureCredential is required (not API key)

---

### Microphone Not Working

**Solution:**
- Check browser permissions: Allow microphone access
- Check system audio input is enabled
- Reload page (Ctrl+R)
- Try a different browser

---

### High Latency / Slow Response

**Solution:**
- Check network connection
- Mute other audio sources
- Reduce temperature setting (lower = faster responses)
- Check Azure service status

---

## Running on Different Account

### For a New Azure Account:

1. **Update `.env` file:**
   ```env
   AZURE_VOICELIVE_ENDPOINT="https://new-account-endpoint.services.ai.azure.com/"
   AZURE_VOICELIVE_API_KEY="new-api-key"
   AZURE_VOICELIVE_AGENT_NAME="new-agent-name"
   AZURE_VOICELIVE_PROJECT="new-project-name"
   ```

2. **Re-authenticate with Azure CLI:**
   ```powershell
   az logout  # Log out from old account
   az login   # Log in with new account
   ```

3. **Restart both servers:**
   - Kill running backend server (Ctrl+C)
   - Kill running frontend server (Ctrl+C)
   - Restart both following steps 6-7

4. **Test with new account:**
   - Refresh browser
   - Click "Start session"
   - Test voice input/output

---

## Quick Reference: Command Cheat Sheet

| Task | Command |
|------|---------|
| Activate venv | `.venv\Scripts\Activate.ps1` |
| Install Python deps | `pip install -r requirements.txt` |
| Install Node deps | `npm install` |
| Azure login | `az login` |
| Start backend | `.venv\Scripts\python.exe -m uvicorn app:app --host localhost --port 8000 --reload` |
| Start frontend | `npm run dev` (in `frontend/` folder) |
| Build frontend (prod) | `npm run build` |
| Check backend health | `curl http://localhost:8000/health` |
| View backend logs | Check `logs/server.log` |

---

## File Structure

```
voicebot/
├── .env                    # Environment variables (create this)
├── app.py                  # FastAPI backend server
├── voice_handler.py        # Azure Voice Live integration
├── requirements.txt        # Python dependencies
├── SETUP_AND_RUN.md       # This file
├── logs/                   # Backend logs directory
│   └── server.log
└── frontend/
    ├── package.json        # Node dependencies
    ├── vite.config.ts      # Vite configuration
    ├── tsconfig.json       # TypeScript configuration
    ├── src/
    │   ├── main.tsx
    │   ├── App.tsx
    │   ├── types.ts
    │   └── components/
    │   └── hooks/
    └── public/
```

---

## Mode Comparison

| Feature | Agent Mode | Model Mode |
|---------|-----------|-----------|
| Uses Agent | ✅ Yes | ❌ No |
| Authentication | Azure credential | API Key |
| Agent Name Required | ✅ Yes | ❌ No |
| Project Required | ✅ Yes | ❌ No |
| Model Selection | Agent-defined | User selects |
| Tools Support | ✅ Yes | ❌ No |

---

## Support & Debugging

### View Backend Logs

```powershell
Get-Content logs/server.log -Tail 50  # Last 50 lines
```

### Check Azure Subscription

```powershell
az account show
```

### Test API Endpoint

```powershell
Invoke-WebRequest -Uri http://localhost:8000/health
```

---

## Next Steps

1. **Deploy to Production:** Use Azure Container Instances or App Service
2. **Add Custom Tools:** Extend agent with additional capabilities
3. **Monitor & Log:** Set up Application Insights for observability
4. **Security:** Implement proper authentication and CORS policies

---

**Last Updated:** March 24, 2026  
**Version:** 1.0
