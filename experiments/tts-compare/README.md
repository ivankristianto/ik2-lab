# Local TTS voice cloning

Play the same four sentences, in English and Indonesian, read by local voice-cloning models, and compare them by ear. Each take shows its render time, peak memory, licence, and what a speech-to-text check heard.

Entry page: `https://www.ivankristianto.com/lab/tts-compare/` (not live yet).

Status: demo. Two models so far, VoxCPM2 8-bit and F5-TTS Indo v2. One reference voice, Ivan's own.

## Run it

No install, no build. Serve from the repo root, and put the samples next to the page:

```bash
python3 -m http.server 8787
```

Open `http://localhost:8787/experiments/tts-compare/`. The page reads `samples/samples.json` and the MP3s it lists. Without them it says no samples are published yet.

## Samples are not in git

The MP3s live in a separate folder, so the repo stays small and the audio can change without a release. `experiments/tts-compare/samples/` is git-ignored. In production, mount the folder into the container at `/srv/lab/experiments/tts-compare/samples/` (a Dokploy volume or bind mount, read only). The `Dockerfile` copies only the page and its stylesheet.

`samples.json` holds `models` (name, licence, revision) and `samples` (one entry per take: `script`, `lang`, `title`, `text`, `model`, `file`, `seconds`, `render_s`, `peak_gb`, `heard`, `status`, `note`). Add a model by adding a row to `models` and takes that name it.

## How the takes were made

- Four short scripts per language: plain narration, a question and exclamation, numbers and versions, developer terms.
- One reference clip of Ivan's voice, about 15 seconds, native sample rate converted only where a model needs it.
- Native WAV output, converted to 128 kbps mono MP3 for the page. No tempo change.
- VoxCPM2 8-bit through `mlx-audio` 0.6.5 on an Apple M4 Pro with 24 GB. F5-TTS Indo through `f5-tts` 1.1.22 on PyTorch MPS.
- A local Whisper check for missing words. It can hide a wrong pronunciation, so judge by listening.

## Known limits

- F5 Indo failed with an English reference and Indonesian text: the reference sentence leaks into the audio, numbers are dropped and terms are garbled. The takes stay on the page, marked as a problem.
- F5 Indo weights are CC-BY-NC, so those takes are experimental and noncommercial.
- Single takes with no fixed seed. This is a listening aid, not a benchmark.

## Where the data goes

Nowhere. The page only plays files. Nothing a visitor does is sent to a server.
