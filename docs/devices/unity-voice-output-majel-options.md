# Unity Voice Output: Majel Barrett Options and Setup

This document covers practical ways to turn text output into a Star Trek-style computer voice in Unity, with a focus on Majel Barrett authenticity, licensing reality, and implementation speed.

## Bottom line recommendation

If your requirement is **exactly Majel Barrett's voice**, there is no clearly public, self-serve developer model/API to plug into today.

- Best authenticity: a direct licensing path through rights holders (high friction, unknown cost, no public SDK details)
- Easiest implementation: a standard cloud TTS API with a legally distinct "Majel-inspired" voice profile
- Best balance for infrastructure prototyping: ElevenLabs TTS API (fast integration, low-latency model options, clear pricing page, straightforward REST/WebSocket patterns)

## What research indicates right now

### 1) Official Majel synthesis exists, but public developer access is unclear

The Roddenberry Archive and OTOY announced the archival recreation work was completed from 2008 phonetic recordings, with the goal of using it in their archive experience. Public documentation does not describe a general public API product, downloadable model, or published developer pricing.

Implication for this repo: assume **no self-serve official Majel model** until explicitly licensed.

### 2) Production usage has been custom, not a public "click-to-use" model

Public interviews around modern Trek productions describe either archival clip restoration or bespoke synthesis workflows, not an open commercial endpoint developers can subscribe to.

### 3) Fast path for VR simulation infrastructure

Use a modern TTS vendor for now, ship your audio pipeline, and keep a voice-provider abstraction so you can swap in a licensed Majel endpoint later if it becomes available.

## API vs local download model

### Official Majel route (if obtained)

- Most likely access pattern: negotiated/license-controlled delivery
- Could be API, curated phrase library, or supervised integration package
- Downloadable "open model" should be treated as unavailable unless rights holders confirm otherwise
- Cost model: likely custom (not publicly posted)

### Practical route for development now

- Access pattern: cloud API (HTTP and optional WebSocket streaming)
- No model download required for baseline usage
- You send text, receive audio bytes (for example mp3), then play in Unity

## Cost and licensing notes (practical route)

Using ElevenLabs as the baseline provider:

- Free tier exists, but generated output is non-commercial and requires attribution
- Paid plans provide commercial rights and start at low monthly cost (for example Starter tier)
- API metering for TTS is character-based (for example $0.05/1K chars for Flash/Turbo, $0.10/1K chars for Multilingual v2/v3 per current public pricing page)
- Pay-as-you-go is available

Important legal point:

- Do not clone a real person's voice (especially a recognizable performer) unless you have rights/permission and platform policy compliance
- For early infrastructure work, use a legally safe custom voice that evokes "ship computer" style without impersonation

## Unity architecture (recommended)

Text source and speech should be decoupled:

1. `Command/NLP layer` emits text strings to speak
2. `SpeechQueue` decides ordering, interruption, priority, and cooldown
3. `TtsClient` requests audio from a backend relay
4. `AudioPlayer` receives clips and plays through one or more `AudioSource` components

Prefer this service boundary:

- Unity client never stores third-party API keys
- Unity calls your backend endpoint such as `POST /api/tts`
- Backend calls provider API and returns audio bytes (or signed URL)

## Unity setup steps (HTTP file response path)

### Step 1: Create a backend relay

Minimal behavior:

- Input: `{ "text": "...", "voicePreset": "enterpriseComputer" }`
- Server resolves provider voice ID and model ID
- Server calls provider TTS endpoint
- Server returns `audio/mpeg` bytes

### Step 2: Add a Unity speech service

Create a component that:

- Accepts text
- Calls your backend
- Converts response bytes to `AudioClip`
- Queues playback

Example (skeleton):

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;

public class ComputerSpeechService : MonoBehaviour
{
    [SerializeField] private string ttsUrl = "https://your-backend.example/api/tts";
    [SerializeField] private AudioSource audioSource;

    public void Speak(string text)
    {
        StartCoroutine(SpeakRoutine(text));
    }

    private IEnumerator SpeakRoutine(string text)
    {
        var body = JsonUtility.ToJson(new TtsRequest { text = text, voicePreset = "enterpriseComputer" });
        using var request = new UnityWebRequest(ttsUrl, UnityWebRequest.kHttpVerbPOST);
        request.uploadHandler = new UploadHandlerRaw(System.Text.Encoding.UTF8.GetBytes(body));
        request.downloadHandler = new DownloadHandlerBuffer();
        request.SetRequestHeader("Content-Type", "application/json");

        yield return request.SendWebRequest();

        if (request.result != UnityWebRequest.Result.Success)
        {
            Debug.LogError("TTS request failed: " + request.error);
            yield break;
        }

        // If backend returns MP3 bytes, decode using your runtime decoder pipeline.
        // Alternative: backend stores file and returns URL, then use UnityWebRequestMultimedia.GetAudioClip.
    }

    [System.Serializable]
    private class TtsRequest
    {
        public string text;
        public string voicePreset;
    }
}
```

Implementation note:

- Unity's built-in runtime MP3 handling is easiest via URL (`UnityWebRequestMultimedia.GetAudioClip`)
- For direct byte streams, you may need a decoder plugin or a WAV return format from backend

### Step 3: Add a speech queue for realism

Implement queue behavior for computer-like cadence:

- Priority classes (alerts > confirmations > ambient chatter)
- Optional "beep" pre-roll
- Interrupt policy (for example red alert lines can preempt current speech)
- Duplicate suppression (avoid repeating identical lines rapidly)

### Step 4: Choose latency mode

- Simple mode: per-line HTTP request returning full file
- Real-time mode: streaming or WebSocket flow for lower time-to-first-audio

For ElevenLabs specifically, HTTP streaming and WebSocket TTS are both documented, with `eleven_flash_v2_5` positioned for lower latency.

## "Best" option decision framework

Use this quick rule:

- Need exact canon voice identity in a released product:
  - pursue direct rights/licensing outreach first
  - do not assume public AI clone availability
- Need to build now and iterate quickly:
  - implement provider-agnostic API path with a legally safe voice profile
  - start with an easy API provider and swap voices later

Given current public info, that second path is the most practical way to make your VR Enterprise computer operational now.

## Suggested implementation milestones for this repo

1. Define `ISpeechOutputService` contract in project architecture docs/code
2. Build local backend relay with one provider integration
3. Add Unity queue player and basic command-to-speech bridge
4. Add provider abstraction for future "official Majel" path
5. Add governance note: no unauthorized celebrity cloning

## Sources checked

- [OTOY / Roddenberry Archive release (April 2023)](https://home.otoy.com/roddenberryarchive_april2023/)
- [MovieWeb interview summary on Rod Roddenberry comments](https://movieweb.com/rod-roddenberry-majel-barrett-roddenberry-computer-voice/)
- [ComicBook.com interview summary about Picard workflow](https://comicbook.com/startrek/news/picard-season-3-star-trek-episode-9-enterprise-d-computer-voice-majel-barrett-next-generation/)
- [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
- [ElevenLabs docs intro](https://elevenlabs.io/docs/overview/intro)
- [ElevenLabs quickstart](https://elevenlabs.io/docs/eleven-api/quickstart)
- [ElevenLabs streaming TTS guide](https://elevenlabs.io/docs/eleven-api/guides/how-to/text-to-speech/streaming)
- [ElevenLabs realtime WebSocket TTS guide](https://elevenlabs.io/docs/eleven-api/guides/how-to/websockets/realtime-tts)
- [ElevenLabs billing/commercial rights notes](https://elevenlabs.io/docs/overview/administration/billing)
