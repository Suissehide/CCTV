# CCTV — CAM 01

> An interactive 3D surveillance camera that watches you.

---

## Overview

**CCTV** is an interactive web experience built with **Three.js**. A 3D security camera model stands guard on a concrete wall. It tracks your every move with the mouse — and resumes its autonomous patrol when you go still.

### Features

- **Mouse tracking** — the camera head pans and tilts to follow your cursor at all times
- **Idle patrol mode** — after 1.5s of inactivity, the camera performs random autonomous scanning sweeps
- **Security HUD** — monospace overlay with live date/time, blinking REC indicator, pan/tilt angles, and motion status
- **CRT effects** — animated film grain, scanlines, vignette, and glitch with chromatic aberration
- **Alert system** — on motion detected, a cartoon `!` pops above the camera with surveillance warning phrases
- **Dynamic cables** — two procedurally generated cables follow the model's movements in real time

---

## Tech Stack

| Layer | Technology |
|---|---|
| 3D rendering | [Three.js](https://threejs.org/) v0.169 (via CDN / importmap) |
| Model | GLB + PBR textures (albedo, normal, roughness, metallic, AO) |
| 2D effects | Canvas API (grain, glitch, chromatic aberration) |
| Server | Node.js — native HTTP server (`http` module) |
| Deployment | Docker + Traefik |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) ≥ 20 (or [Volta](https://volta.sh/) — version pinned in `package.json`)

### Run locally

```bash
npm start
```

Open [http://localhost:8080](http://localhost:8080).

---

## Deployment

The `deploy/` folder contains the Docker configuration for deployment behind **Traefik**.

### Files

```
deploy/
├── .env            # Environment variables (image name, Traefik host, port…)
├── Dockerfile      # Node Alpine image
└── compose.yaml    # Docker Compose stack
```

### Configure

Edit `deploy/.env`:

```env
TRAEFIK_HOST=cctv.your-domain.com
VERSION=1.0.0
```

### Deploy

```bash
cd deploy/
docker compose --env-file .env up -d --build
```

> The service joins the external `proxy` Traefik network and is automatically exposed over HTTPS.

---

## Project Structure

```
CCTV/
├── assets/
│   ├── cctv/
│   │   ├── cctv.glb               # 3D model
│   │   └── textures/              # PBR maps (albedo, normal, roughness…)
│   └── textures/
│       └── fst_*.jpg              # Concrete wall textures
├── deploy/                        # Docker / Traefik configuration
├── index.html                     # Full application (Three.js inline)
├── server.js                      # Static HTTP server
└── package.json
```
