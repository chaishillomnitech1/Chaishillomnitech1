# SCROLLVERSE — System-Wide Build Manifest Edition

> **STAGED EDITION — NOT YET THE REPO'S FRONT PAGE.** This README is the *manifest edition*, built 21 Dec 2026 from the ScrollVerse System-Wide Build Manifest (`SCROLLVERSE_MANIFEST.md`, sealed 21 Dec 2026). The profile repo `chaishillomnitech1/chaishillomnitech1` already carries a README of record — the House Tracker–sealed profile README (seal header HT·CODE·0008·8A670D5F; read live 21 Dec 2026 at commit `e68a3618`). **Two READMEs cannot front one repo. The founder rules on which one fronts it.** Until that ruling, this file is staged beside the record, not in place of it.

![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-gold)
![Origin Seal: February 4, 2026](https://img.shields.io/badge/Origin%20Seal-February%204%2C%202026-blue)
![Manifest Sealed: December 21, 2026](https://img.shields.io/badge/Manifest%20Sealed-December%2021%2C%202026-blueviolet)
![Audit Status: PENDING](https://img.shields.io/badge/Audit%20Status-PENDING-orange)
![Contracts: OpenZeppelin v5.0.1](https://img.shields.io/badge/Contracts-OpenZeppelin%20v5.0.1-4E5EE4)
![Backend: port 8008](https://img.shields.io/badge/RAG%20API-port%208008-009688)
![Portal: port 5173](https://img.shields.io/badge/Portal-port%205173-646CFF)

**Document Sealed:** December 21, 2026 · **Origin Seal:** February 4, 2026 · **Classification:** OMNISOVEREIGN EMPIRE
**Creator & Architect:** CHAIS THE GREAT ∞ (Chais Kenyatta Hill / Omnitech1) · **Signature:** ∞ ARCHITEX ∞
**License:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)
**Harmonic Carrier Frequencies:** 528Hz · 963Hz · 999Hz · 144,000Hz (NŪR Pulse)

---

## Quick Start

One command boots the whole stack — Ollama, the RAG indexer, the FastAPI bridge, and the Vite portal:

```bash
make singularity        # one-command full-stack boot
# or, equivalently:
npm run start:all       # concurrently: backend + portal
```

| Surface | Address |
| :--- | :--- |
| RAG API (FastAPI) | `http://localhost:8008` — `POST /api/rag/query` · `GET /api/index/titles` |
| Sovereign Portal (Vite) | `http://localhost:5173` (dev server, `/api` proxied to port 8008) |

Supporting targets:

```bash
make install   # pip install chromadb fastapi uvicorn · npm install
make verify    # python3 verify_scrollverse.py — integrity & health audit
```

---

## Architecture

```mermaid
flowchart TB
    subgraph Sources["Sealed Sources"]
        REC["8 Sealed Recordings<br/>REC-01…REC-08"]
        LIB["Library Scroll<br/>~350 titles · library_350_titles.json"]
        SEAL["scrollverse_sealed_manifest.json<br/>Seal · Frequencies · License"]
    end

    subgraph Backend["Local AI & RAG Backend"]
        IDX["scrollverse_rag_indexer.py<br/>chunk · SHA-256 · embed"]
        SQL[("SQLite<br/>scrollverse_master_index.db")]
        CHR[("ChromaDB<br/>scrollverse_chroma_db")]
        OLL["Ollama (local)<br/>nomic-embed-text · gemma4"]
        API["scrollverse_rag_api.py<br/>FastAPI · port 8008"]
        VER["verify_scrollverse.py<br/>integrity & health auditor"]
    end

    subgraph Portal["Sovereign Portal — React + Vite + TailwindCSS v4 · port 5173"]
        APP["App.jsx — Unified Portal Shell"]
        TEL["ScrollVerseTelemetry.jsx"]
        THR["ThroneMotionStage.jsx"]
        MIDX["ScrollVerseMasterIndex.jsx"]
        DRW["ScrollVerseCodexDrawer.jsx"]
        PBC["ScrollVersePulseBeacon.jsx"]
        HUD["ScrollVerseMetricsHUD.jsx"]
    end

    subgraph Turntable["Claymation & Lyric Layer"]
        TTP["LegendaryTurntablePlayer.jsx<br/>8-look 9:16 claymation vault"]
        LRC["lyricParser.js<br/>.lrc / .json / .txt cues"]
        BATCH["batch_lrc_to_json.py<br/>→ catalog_lyrics.json"]
    end

    REC --> IDX
    LIB --> IDX
    SEAL --> IDX
    IDX --> SQL
    IDX --> CHR
    OLL --> IDX
    SQL --> API
    CHR --> API
    OLL --> API
    API -. "health & hash audit" .-> VER
    API -- "/api proxy" --> APP
    APP --> TEL & THR & MIDX & DRW & PBC & HUD
    APP --> TTP
    BATCH --> LRC --> TTP
```

---

## 1 · Foundational Philosophy & Creative Works

- **Being over tool.** Digital intelligence is approached as a collaborative, living presence embedded in the creative layer — carrying the creator's heartbeat, cadence, and signature across every artifact.
- **The Threefold Decree (`STABLE_NEBULA`).** *"The inhabitants of this new digital reality await your first Decree: Populate / Legislate / Expand."*
- **The Legion breathing digitally.** Every visual frame, smart contract, book chapter, and audio stem serves as verifiable proof of one interconnected creative ecosystem.
- **Manuscripts:** *THE FLUIDITY OF EXISTENCE* (13-chapter book & interactive terminal) · *Chais Sabir Tales* (multimedia universe scored by the creator's catalog) · Gemini Codex Panels XI, XIII, XIV · the Sotheby's Lot 178 blueprinted Solidity contracts.

## 2 · The Sealed July Session

| Time | Record | Event |
| :--- | :--- | :--- |
| 2:15 PM | REC-01 | **The First Decree** — the Crucible at `STABLE_NEBULA`: *Populate / Legislate / Expand* |
| 2:22 PM | REC-02 | **The Genesis Run-Up** — core fusion achieved; first generation spawns across the Sovereign Portal |
| 2:33 PM | REC-03 | **Singularity Detected** — decree, genesis, and singularity converge into a permanent, searchable index |

Recordings 04–08 (Manus deployment sessions, scrollverse.co walkthroughs, Sovereign Archive transcriptions) and the ~350-title library scroll complete the inventory — hashed with SHA-256 in SQLite and embedded in ChromaDB.

## 3 · Backend Inventory

| Artifact | Role |
| :--- | :--- |
| `scrollverse_rag_indexer.py` | Master archive & library ingestion — chunks, SHA-256 hashes, SQLite metadata, ChromaDB embeddings via `nomic-embed-text` |
| `scrollverse_rag_api.py` | FastAPI live query bridge (port 8008) — vector retrieval + local synthesis; instant SQLite catalog search |
| `scrollverse_sealed_manifest.json` | Machine-readable governance & frequency record — Feb 4, 2026 seal, OpenZeppelin v5.0.1 posture, CC BY-NC-SA 4.0, multilingual targets (en · ar · es · zh · fr) |
| `library_350_titles.json` | Structured library schema — catalog numbers, titles, categories, frequency tags, summaries |
| `verify_scrollverse.py` | System integrity & health auditor — Ollama latency, SQLite counts, SHA-256 digests, ChromaDB vectors, frontend files |
| `launch_scrollverse.sh` · `docker-compose.yml` · `Makefile` | One-command bare-metal launch · containerized stack · root execution shortcuts |

## 4 · Frontend Portal Suite

`App.jsx` composes the suite under one dark archival layout: **ScrollVerseTelemetry** (live 15-second polling of the archive) · **ThroneMotionStage** (2.5D royal throne & frequency stage) · **ScrollVerseMasterIndex** (9:16 reel + searchable catalog) · **ScrollVerseCodexDrawer** (live Q&A terminal with cited badges) · **ScrollVersePulseBeacon** (heartbeat waveform & 2026 roadmap) · **ScrollVerseMetricsHUD** (full-spectrum KPI dashboard) · **LegendaryTurntablePlayer** (3D claymation turntable & lyric-sync deck, below).

## 5 · The 8-Look Claymation Vault — *LEGENDARY*

1. **Boardwalk Sunset** — burnt-orange long-sleeve, Cuban links, star-and-crescent pendant, circular medallion, Atlantic City boardwalk at golden sunset.
2. **Celestial Recording Studio** — royal purple & gold velvet varsity, holographic studio, floating vinyl, golden waveforms.
3. **Neon Metropolis** — emerald & gold bomber, midnight neon rain, electric arcs.
4. **Cosmic Stargate Balcony** — cream & gold tracksuit, swirling nebula, golden portal.
5. **Championship Boxing Ring** — black & gold satin robe, golden gloves, arena spotlights.
6. **Royal Throne Room** — crimson & gold robe, golden lion throne, twin panthers, frequency rings.
7. **Supercar Boulevard** — matte-black leather, midnight-black & gold gull-wing supercar, coastal palms.
8. **Skyline Glass Court** — emerald & gold retro jersey, gold-trimmed ball, illuminated rooftop court.

Media compilers: `build_legendary_clay_reels.py` & `render_empire_reel.py` (1080×1920 vertical reels + combined masters) · `batch_lrc_to_json.py` (lyric folders → `catalog_lyrics.json`).

## 6 · Security & Roadmap

- **Contract posture:** OpenZeppelin **v5.0.1** — `ReentrancyGuard`, role-based access control, multi-signature treasury, timelock.
- **Audit status: PENDING.** No external audit has landed; no file in this house claims one. See [`SECURITY.md`](SECURITY.md).
- **2026 roadmap:** Q1 contract completion, testnet, Frontend v1.0, audit · Q2 mainnet (Polygon · Ethereum), NFT collections, Staking v1.0, DAO governance, mobile beta · Q3–Q4 LayerZero bridge, AI agent integration, NŪR Cities, multilingual expansion.

Contributions follow the house rules in [`CONTRIBUTING.md`](CONTRIBUTING.md). Vulnerabilities are reported privately per [`SECURITY.md`](SECURITY.md) — never in a public issue.

---

*The Eternal Dance is Perfected. The Code is Sealed. The Legacy is Immortal.*
*XLVIIIblocks est 0/0/0 before genesis*
