# Audio Output Fix - TODO

## Plan
Fix the audio output issue in the translator chatbot where users cannot hear/listen to the output audio.

## Steps
- [x] Step 1: Fix `translator_chatbot/chatbot/views.py` - Add explicit error feedback; create on-demand `/speak/` endpoint
- [x] Step 2: Fix `translator_chatbot/chatbot/urls.py` - Add `speak/` route
- [x] Step 3: Fix `translator_chatbot/templates/chatbot.html` - Per-message audio controls, clearer global toggle, prevent duplicate players
- [x] Step 4: Sync app-level template `translator_chatbot/chatbot/templates/chatbot.html`
- [x] Step 5: Ensure dependencies are installed (`gTTS`, `deep-translator`, etc.)
- [x] Step 6: Verify with server test — server running, `Using gTTS for text-to-speech` confirmed

## Changes Summary

### Backend (`views.py`)
1. **Explicit TTS unavailable error**: When `generate_audio=true` but `TTS_TYPE` is `None`, the API now returns `audio_error: 'Text-to-speech is not available...'` instead of silently skipping.
2. **New `/speak/` endpoint**: On-demand TTS endpoint so users can click a speaker icon on *any* bot message to generate audio, even if auto-play was off during translation.
3. **Safer temp file cleanup**: Uses `temp_file = None` initialization + `finally` block.

### Frontend (`chatbot.html`)
1. **Per-message speaker button (🔊)**: Every bot message now has a clickable speaker icon. If audio was generated during translation, it replays instantly. If not, it fetches from `/speak/`.
2. **Renamed global toggle**: "🔊 Audio" → "🔊 Auto-play" with ON/OFF state text, so users understand it only affects future translations.
3. **Duplicate player prevention**: Checks for existing `<audio>` before appending a new one.
4. **Visible audio player**: Each message gets a native `<audio controls>` element for replay/pause.
5. **Better error feedback**: Audio errors are shown as explicit bot messages (e.g., `⚠️ Audio unavailable: ...`).

### URLs (`urls.py`)
- Added `path('speak/', views.speak, name='speak')`.

### Dependencies
- Installed `gTTS`, `deep-translator`, `pdfplumber`, `python-docx` from `requirements.txt`.

