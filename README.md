# open-innovation-voice-for-genimi
open innnovation voice agent for google gemini

To solve a real-world Voice AI challenge for an Open Innovation track using Google Gemini, the biggest breakthrough is shifting away from slow, legacy 3-stage pipelines (Speech-to-Text → LLM → Text-to-Speech) to a native bidirectional multimodal streaming architecture powered by the Gemini Live API (gemini-3.8-live).

Instead of a "walkie-talkie" experience where users wait seconds for a turn, the Gemini Live API opens a stateful WebSocket (WSS) connection that streams raw audio (and optional camera/screen frames) in both directions simultaneously—supporting natural barge-in (interruptions), affective tone adaptation, 70+ languages, and real-time tool/function calling.
1. High-Impact Open Innovation Use Cases
Because Open Innovation rewards broad real-world applicability, position your prototype as a Voice + Vision Field Copilot with pluggable tools:

Multilingual Field Operations & Maintenance: Technicians point a phone camera at machinery while speaking in their local language; Gemini diagnoses faults visually/acoustically, cites manuals, and triggers repair tickets via API.

Vernacular Agri-Advisory & Supply Chain: Farmers or rural operators speak naturally in regional languages while showing crop/soil conditions on video to receive instant triage, weather-linked alerts, and automated order logging.

Hands-Free Healthcare / Emergency Triage: Paramedics or clinic workers log vitals, query patient histories, and receive step-by-step protocol guidance hands-free.

2. Production Reference Architecture


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0955917c-6a8f-4037-9e2f-f18265d7d381" />

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER (Web / Mobile / Edge)               │
│  ┌──────────────────────┐   ┌──────────────────────┐   ┌─────────────┐  │
│  │ Mic (16kHz PCM Audio)│   │ Camera / Screen Feed │   │ Speaker     │  │
│  │                      │   │ (JPEG <= 1 FPS)      │   │ (24kHz PCM) │  │
│  └──────────┬───────────┘   └──────────┬───────────┘   └──────▲──────┘  │
└─────────────┼──────────────────────────┼──────────────────────┼─────────┘
              │ (1) Full-Duplex WebSocket (WSS)                 │
              ▼                                                 │
┌─────────────────────────────────────────────────────────────────────────┐
│                  ORCHESTRATION LAYER (Cloud Run / FastAPI)              │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  Bidirectional Stream Relay & Session State (Google ADK / SDK)    │  │
│  │   • Decouples Upstream (User Audio/Video) & Downstream (AI Audio) │  │
│  │   • Handles Barge-In / Interruption Signals                       │  │
│  │   • Intercepts Tool / Function Call Payloads                      │  │
│  └──────────────────┬─────────────────────────────┬──────────────────┘  │
└─────────────────────┼─────────────────────────────┼─────────────────────┘
                      │ (2) Stateful WSS            │ (3) Tool Execution
                      ▼                             ▼
┌───────────────────────────────────────┐ ┌───────────────────────────────┐
│      GOOGLE GEMINI LIVE API           │ │   ENTERPRISE ACTION LAYER     │
│  • Model: gemini-3.8-live             │ │  • CRM / Ticketing / ERP APIs │
│  • Native Audio-In / Audio-Out        │ │  • BigQuery / Firestore RAG   │
│  • Affective Dialog & 70+ Languages   │ │  • Google Search Grounding    │
│  • Non-Blocking Function Calling      │ │  • SMS / WhatsApp / Email     │
└───────────────────────────────────────┘ └───────────────────────────────┘
```



┌─────────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER (Web / Mobile / Edge)               │
│  ┌──────────────────────┐   ┌──────────────────────┐   ┌─────────────┐  │
│  │ Mic (16kHz PCM Audio)│   │ Camera / Screen Feed │   │ Speaker     │  │
│  │                      │   │ (JPEG <= 1 FPS)      │   │ (24kHz PCM) │  │
│  └──────────┬───────────┘   └──────────┬───────────┘   └──────▲──────┘  │
└─────────────┼──────────────────────────┼──────────────────────┼─────────┘
              │ (1) Full-Duplex WebSocket (WSS)                 │
              ▼                                                 │
┌─────────────────────────────────────────────────────────────────────────┐
│                  ORCHESTRATION LAYER (Cloud Run / FastAPI)              │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  Bidirectional Stream Relay & Session State (Google ADK / SDK)    │  │
│  │   • Decouples Upstream (User Audio/Video) & Downstream (AI Audio) │  │
│  │   • Handles Barge-In / Interruption Signals                       │  │
│  │   • Intercepts Tool / Function Call Payloads                      │  │
│  └──────────────────┬─────────────────────────────┬──────────────────┘  │
└─────────────────────┼─────────────────────────────┼─────────────────────┘
                      │ (2) Stateful WSS            │ (3) Tool Execution
                      ▼                             ▼
┌───────────────────────────────────────┐ ┌───────────────────────────────┐
│      GOOGLE GEMINI LIVE API           │ │   ENTERPRISE ACTION LAYER     │
│  • Model: gemini-3.8-live             │ │  • CRM / Ticketing / ERP APIs │
│  • Native Audio-In / Audio-Out        │ │  • BigQuery / Firestore RAG   │
│  • Affective Dialog & 70+ Languages   │ │  • Google Search Grounding    │
│  • Non-Blocking Function Calling      │ │  • SMS / WhatsApp / Email     │
└───────────────────────────────────────┘ └───────────────────────────────┘


Key Architectural Decisions
Server-to-Server Proxy Pattern: Have the client connect via WebSocket to your backend (e.g., FastAPI on Google Cloud Run), which maintains the authenticated WebSocket session to Gemini. This protects your API keys, enforces rate limits, and lets your backend securely execute database/API tool calls.

Decoupled Async Loops: Run two concurrent async tasks per session—one forwarding incoming client audio chunks (audio/pcm;rate=16000) to Gemini, and another streaming Gemini’s 24kHz audio responses and tool triggers back to the client so neither blocks the other.

Actionable Tool Calling: Register domain-specific Python functions as tools so the voice agent doesn't just talk—it queries databases, creates tickets, or updates records mid-conversation.

3. Working End-to-End Codebase
4. 
fastapi==0.115.6
uvicorn[standard]==0.34.0
google-genai>=1.0.0

import asyncio
import base64
import json
import os
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from fastapi.responses import FileResponse
from google import genai
from google.genai import types

app = FastAPI()

# Initialize the Google GenAI SDK (uses GEMINI_API_KEY env var)
client = genai.Client(http_options={"api_version": "v1alpha"})
MODEL_ID = "gemini-3.8-live"

# 1. Define real-world backend tools the Voice Agent can trigger
def create_service_ticket(issue_summary: str, priority: str = "medium") -> dict:
    """Creates a real-world support or field-maintenance ticket."""
    # Replace with your actual DB / CRM / Firestore / ERP integration
    ticket_id = f"TKT-{abs(hash(issue_summary)) % 10000:04d}"
    print(f"[TOOL EXECUTED] Created {ticket_id} | Priority: {priority} | {issue_summary}")
    return {
        "status": "created",
        "ticket_id": ticket_id,
        "priority": priority,
        "message": f"Ticket {ticket_id} logged and assigned to field dispatch."
    }

tools = [types.Tool(function_declarations=[
    types.FunctionDeclaration(
        name="create_service_ticket",
        description="Log a real-world incident, repair request, or customer action item.",
        parameters=types.Schema(
            type=types.Type.OBJECT,
            properties={
                "issue_summary": types.Schema(type=types.Type.STRING, description="Clear description of the issue"),
                "priority": types.Schema(type=types.Type.STRING, enum=["low", "medium", "high"])
            },
            required=["issue_summary"]
        )
    )
])]

live_config = types.LiveConnectConfig(
    response_modalities=[types.Modality.AUDIO],
    speech_config=types.SpeechConfig(
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(voice_name="Puck")
        )
    ),
    system_instruction=types.Content(
        parts=[types.Part.from_text(
            text=(
                "You are a concise, empathetic real-world field assistant. "
                "Respond naturally in the user's spoken language. Keep spoken replies "
                "under 3 sentences unless asked for detail, and use tools immediately "
                "when the user asks to log an issue or take action."
            )
        )]
    ),
    tools=tools,
)

@app.get("/")
async def get_ui():
    return FileResponse("index.html")

@app.websocket("/ws/voice")
async def voice_endpoint(websocket: WebSocket):
    await websocket.accept()
    async with client.aio.live.connect(model=MODEL_ID, config=live_config) as session:

        async def client_to_gemini():
            try:
                while True:
                    raw_msg = await websocket.receive_text()
                    data = json.loads(raw_msg)
                    if "audio" in data:
                        pcm_bytes = base64.b64decode(data["audio"])
                        await session.send(
                            input=types.LiveClientRealtimeInput(
                                media_chunks=[
                                    types.Blob(data=pcm_bytes, mime_type="audio/pcm;rate=16000")
                                ]
                            )
                        )
            except WebSocketDisconnect:
                pass

        async def gemini_to_client():
            try:
                async for response in session.receive():
                    # Handle audio output chunks
                    server_content = response.server_content
                    if server_content and server_content.model_turn:
                        for part in server_content.model_turn.parts:
                            if part.inline_data and part.inline_data.data:
                                b64_audio = base64.b64encode(part.inline_data.data).decode("utf-8")
                                await websocket.send_json({"audio": b64_audio})

                    # Handle interruption (barge-in) signal
                    if server_content and server_content.interrupted:
                        await websocket.send_json({"interrupted": True})

                    # Handle real-time tool/function calls
                    if response.tool_call:
                        function_responses = []
                        for call in response.tool_call.function_calls:
                            if call.name == "create_service_ticket":
                                result = create_service_ticket(**call.args)
                                function_responses.append(
                                    types.FunctionResponse(
                                        id=call.id,
                                        name=call.name,
                                        response=result
                                    )
                                )
                        if function_responses:
                            await session.send(
                                input=types.LiveClientToolResponse(
                                    function_responses=function_responses
                                )
                            )
            except Exception as e:
                print(f"Stream closed: {e}")

        await asyncio.gather(client_to_gemini(), gemini_to_client())

        <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Gemini Live Real-World Voice Agent</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 600px; margin: 4rem auto; text-align: center; }
    button { padding: 14px 28px; font-size: 16px; border-radius: 8px; cursor: pointer; border: none; }
    #startBtn { background: #1a73e8; color: white; }
    #stopBtn { background: #d93025; color: white; display: none; }
    #status { margin-top: 20px; color: #444; font-weight: 500; }
  </style>
</head>
<body>
  <h2>Gemini Live Voice Copilot</h2>
  <button id="startBtn">Start Live Conversation</button>
  <button id="stopBtn">End Session</button>
  <div id="status">Idle — Click Start to talk</div>

  <script>
    let ws, audioCtx, processor, micStream;
    let nextPlayTime = 0;

    const startBtn = document.getElementById("startBtn");
    const stopBtn = document.getElementById("stopBtn");
    const statusEl = document.getElementById("status");

    function float32ToInt16Base64(float32Array) {
      const int16 = new Int16Array(float32Array.length);
      for (let i = 0; i < float32Array.length; i++) {
        const s = Math.max(-1, Math.min(1, float32Array[i]));
        int16[i] = s < 0 ? s * 0x8000 : s * 0x7FFF;
      }
      const bytes = new Uint8Array(int16.buffer);
      let binary = "";
      for (let i = 0; i < bytes.byteLength; i++) binary += String.fromCharCode(bytes[i]);
      return btoa(binary);
    }

    function playPcm24k(base64Audio) {
      const binary = atob(base64Audio);
      const bytes = new Uint8Array(binary.length);
      for (let i = 0; i < binary.length; i++) bytes[i] = binary.charCodeAt(i);
      const int16 = new Int16Array(bytes.buffer);
      const float32 = new Float32Array(int16.length);
      for (let i = 0; i < int16.length; i++) float32[i] = int16[i] / 32768.0;

      const buffer = audioCtx.createBuffer(1, float32.length, 24000);
      buffer.getChannelData(0).set(float32);

      const source = audioCtx.createBufferSource();
      source.buffer = buffer;
      source.connect(audioCtx.destination);

      const now = audioCtx.currentTime;
      if (nextPlayTime < now) nextPlayTime = now;
      source.start(nextPlayTime);
      nextPlayTime += buffer.duration;
    }

    startBtn.onclick = async () => {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)({ sampleRate: 16000 });
      const proto = location.protocol === "https:" ? "wss" : "ws";
      ws = new WebSocket(`${proto}://${location.host}/ws/voice`);

      ws.onopen = async () => {
        statusEl.textContent = "Connected — Speak naturally (try interrupting or asking to log a ticket)";
        startBtn.style.display = "none";
        stopBtn.style.display = "inline-block";

        micStream = await navigator.mediaDevices.getUserMedia({ audio: true });
        const source = audioCtx.createMediaStreamSource(micStream);
        processor = audioCtx.createScriptProcessor(4096, 1, 1);

        processor.onaudioprocess = (e) => {
          if (ws.readyState === WebSocket.OPEN) {
            const b64 = float32ToInt16Base64(e.inputBuffer.getChannelData(0));
            ws.send(JSON.stringify({ audio: b64 }));
          }
        };
        source.connect(processor);
        processor.connect(audioCtx.destination);
      };

      ws.onmessage = (event) => {
        const msg = JSON.parse(event.data);
        if (msg.audio) playPcm24k(msg.audio);
        if (msg.interrupted) nextPlayTime = audioCtx.currentTime;
      };

      ws.onclose = () => {
        statusEl.textContent = "Session ended.";
        startBtn.style.display = "inline-block";
        stopBtn.style.display = "none";
      };
    };

    stopBtn.onclick = () => {
      if (processor) processor.disconnect();
      if (micStream) micStream.getTracks().forEach(t => t.stop());
      if (ws) ws.close();
    };
  </script>
</body>
</html>

Run Locally or Deploy to Cloud Run

Install & Run:
pip install -r requirements.txt
export GEMINI_API_KEY="your-api-key"
uvicorn backend:app --host 0.0.0.0 --port 8080
Deploy to Google Cloud Run (with WebSocket timeout support):
gcloud run deploy gemini-voice-agent \
  --source . \
  --timeout=3600 \
  --set-env-vars GEMINI_API_KEY="your-api-key" \
  --allow-unauthenticated

  4. How to Make It Stand Out in Open Innovation
Add Live Camera Frames: Send periodic JPEG snapshots (mime_type="image/jpeg") over the same WebSocket so the voice agent can see what the user is pointing at—turning a voice bot into a true multimodal field inspector.

Connect Real Grounding & Actions: Wire the tools array to BigQuery (live telemetry/inventory), Google Search grounding, or WhatsApp/SMS webhooks so a 15-second voice call triggers an end-to-end real-world workflow.

Enable Telephony / PSTN Bridge: For rural or low-bandwidth users without smartphones, bridge Twilio or Exotel audio streams directly into your /ws/voice endpoint so anyone can call a standard phone number and talk to Gemini.
        
