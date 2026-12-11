# LilBuddy4

EDIT: And we are up to 5: https://github.com/anttiluode/LilBuddy With attempt to give it eyes. Image vector from webcam. 

A frozen Qwen3-1.7B with the LilBuddy3 J-lens pack, notebook, chat and gist brake. After writing each thought Qwen votes on keeping it, telling, asking, recalling a memory, checking the clock, consulting a peer, or reading news. No virtual day. Start Ollama locally if you want peer replies.

    pip install -r requirements.txt
    python lilbuddy.py

Ollama should be listening on 127.0.0.1:11434. On the first peer choice LilBuddy requests gemma3:1b from the local Ollama server, pulling the model if missing. You can preload with `ollama pull gemma3:1b`. Only a short question is sent, and at most 55 generated tokens and 320 characters of answer are kept. Qwen's calibrated lens reads Qwen, including its response to Gemma's words. Clock returns a timezone-aware local timestamp. News reads one title from the public Hacker News top stories API, without a key or fetching linked pages. Network failures are recorded in the thought. Observations have host-written provenance and appear alongside the action shares in the UI. A generated line about a tool does not create an observation.

Fatigue retains the previous per-thought adaptation plus elapsed-time decay with a five-minute half-life. The meter previews decay during pauses, and the next thought applies elapsed decay including time since shutdown. Recall searches up to 300 saved thought gists by centred cosine similarity, excluding the last three completed thoughts. A successful recall places a marked excerpt into the context for the next thought. Old LilBuddy3 state can be read; its recall archive starts filling with new thoughts.

## Round 3

    python lilbuddy.py --research
    python round3.py
    python round3.py --smoke --thoughts 8 --seeds 1

Research mode offers recall as its only new sense. Round 3 keeps the brake on and runs paired fresh starts with identical recall options. One arm delivers the retrieved text and one withholds it. Existing thread return rules operate in both. Compare centred returns per switch at threshold 0.5 across seeds. Check how often recall actually won and delivered an eligible memory before interpreting a null result. Each arm writes score.json, prechoice.npy (one pre-vote gist per thought), and mind.json with the matching votes and observations under results/. Smoke mode checks plumbing only.

Sources: [LilBuddy3](https://github.com/anttiluode/LilBuddy3), [news API](https://github.com/HackerNews/API), [Ollama peer](https://ollama.com/library/gemma3:1b).
