Backend Engineer with 4.5+ years of experience in building, maintaining and deploying containerized `Python`, `Django`, `PostgreSQL` and `Celery` Based Systems end-to-end.

Key Highlights :

#### Dailystockhunt ([https://dailystockhunt.com](https://dailystockhunt.com))
`Indian Stock Market news platform with automated news ingestion, GPT sentiment analysis, and real-time investor alerts.`
- Redis-locked Celery news worker running every 3 min during market hours.
- Concurrent NSE PDF/XML parsing with OpenAI sentiment & Hindi translation.
- ICICI Breeze & Accord feeds powering Nifty/BSE/NSE heatmaps & circuit updates.
- Multi-channel alerts (price, deals, IPO, watchlist) via Brevo email & FCM push.

#### Whatsapp BSP
`1:1 WhatsApp customer chat, bulk template campaigns via Meta's Cloud API.`
- Rate-limited Celery dispatch: 5,000+ broadcasts at Meta's 80 msg/s cap.
- SHA-256 idempotency, PostgreSQL SKIP LOCKED, and batched DB writes.
- Auto-flags undeliverable contacts with 26-hour retries on transient errors.
- HMAC-verified Meta webhooks streaming live 1:1 chat via Redis SSE & FCM.


#### Youtube Video Clipper ([https://yt-vidclipper-fe.vercel.app](https://yt-vidclipper-fe.vercel.app)) 
`Clip, speed edit, download or share a YouTube video interval without downloading the full file.`
- IP-rate-limited stream slicing: 5s–5m clips (720p/480p) without full downloads.
- Isolated Celery workers separating heavy FFmpeg jobs from emails & disk cleanup.
- Mid-crash re-queueing, Redis poison-pill guard, and SIGTERM task cancellation.
- Docker Compose on GCP VM with GitHub Actions tests and auto-deploy.

  #### Youtube video clipper MCP
  `Model Context Protocol (MCP) server letting AI agents clip, monitor, cancel, and download YouTube videos directly from chat.`
  - Local stdio MCP server (async httpx, uvx) for clipping, status, download & cancel.
  - 3s in-tool polling with live progress updates—avoiding N LLM round-trips.
  - Timestamp normalization (HH:MM:SS, MM:SS, sec) preventing TimeField bugs.
  - 64 KB chunked MP4 downloads with path-traversal-safe filename sanitization.
