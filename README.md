<div align="center">

[English](README.md) | [Français](README_FR.md)

<br><br>

<img src="assets/logo.png" alt="Bloume SAS Logo" width="120">

# Bloume SAS
### *Next-Gen Software Solutions*

[![Organization](https://img.shields.io/badge/Organization-BloumeSAS-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/BloumeSAS)
[![Status](https://img.shields.io/badge/Status-Innovation_Mode-06b6d4?style=for-the-badge)](https://github.com/BloumeSAS)
[![Website](https://img.shields.io/badge/Website-bloume.fr-10b981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bloume.fr)
[![License](https://img.shields.io/badge/License-Proprietary-ef4444?style=for-the-badge)](#)
[![Last Updated](https://img.shields.io/badge/dynamic/json?color=a855f7&style=for-the-badge&label=Last%20Updated&query=%24.updated_at&url=https%3A%2F%2Fapi.github.com%2Frepos%2FBloumeSAS%2F.github)](https://github.com/BloumeSAS/.github/commits/main)

---

<p align="center">
  <b>Pioneering the next era of digital infrastructure.</b><br>
  We design, ship and operate self-hosted platforms for identity, security, communication and growth — from proxy infrastructure to open-source anti-fraud SDKs.
</p>

</div>

<br>

## 🧭 Ecosystem Overview

| Project | Description | Stack | Status |
| :--- | :--- | :--- | :---: |
| **[Bloume SAS](https://bloume.fr)** | Corporate platform & company website | Next.js 16 · TypeScript · Prisma | 🟢 `Active` |
| **[BloumeID](#-bloumeid)** | Open-source self-hosted fingerprinting, anti-spoofing & threat intelligence | Next.js 16 · PostgreSQL · Valkey/Redis | 🟢 `Active` |
| **[UHQ Panel OS](#-uhq-panel-os)** | Open-source self-hosted panel to manage, monitor & resell proxies | NestJS · React/Vite · Prisma · Docker | 🟢 `Active` |
| **[UHQ.Monster](#-uhqmonster)** | High-performance proxy infrastructure & AI-assisted scraping engine | Next.js · Python (FastAPI/asyncio) · Groq AI | 🟢 `Active` |
| **UHQ Panel OS Docs** | Official documentation site for UHQ Panel OS | VitePress | 🟢 `Active` |
| **[BloumeChat](#-bloumechat)** | Real-time chat & community platform with permanent voice channels | Next.js · NestJS · LiveKit | 🟡 `In Progress` |
| **BloumeMail** | Email-as-a-Service: temp inboxes, aliases, campaigns, mobile app | Next.js 16 · Mailcow · Prisma | 🟢 `Active` |
| **XAuth (Omega)** | Open-source license & telemetry infrastructure (HWID, AES-GCM, webhooks) | React · Express · TypeScript · MySQL | 🟢 `Active` |
| **BloumeActu** | AI-driven, multilingual global news platform (autonomous content pipeline) | React · NestJS · Prisma · Groq AI | 🟠 `Early Stage` |

<br>

## ⚙️ Technical Deep Dive

<details open>
<summary><b>🪪 BloumeID</b></summary>
<br>

Open-source, self-hosted alternative to **Fingerprint.com Pro** and **ThumbmarkJS Pro**, without per-request cost or SaaS lock-in.

- **104 deterministic signals & anti-spoof probes**: Canvas 2D, WebGL 1/2, WebGPU, OfflineAudioContext, font fingerprinting, bot/headless detection (Playwright, Puppeteer, Selenium, CDP).
- **Dual-API compatibility**: drop-in replacement for both `ThumbmarkJS` and `Fingerprint.com` SDKs.
- **GeoLite2 + CIDR radix trie** (54,000+ ranges): country/city/ASN/VPN/Proxy/Tor/Datacenter resolution in &lt;1ms.
- **SOC rule engine & HMAC-signed webhooks**: dynamic `allow` / `challenge` / `block` / `flag` rules with anti-SSRF protection.
- Published SDK: [`@bloume/id`](https://www.npmjs.com/package/@bloume/id) · Admin console with choropleth map, ASN rankings, audit log.

</details>

<details open>
<summary><b>🛰️ UHQ Panel OS</b></summary>
<br>

Complete platform for proxy operators, shipped as a single Docker image and released under the **MIT license**.

- **NestJS REST API** + PostgreSQL/Prisma, **React/Vite/Tailwind** admin panel, built-in **TCP proxy engine** (HTTP + CONNECT).
- Live dashboard: threads, sessions, pool health and traffic over WebSocket.
- Quotas, bandwidth/thread limits, expiry, country filters, IP allow-lists, dedicated ports.
- Add-on system to extend the panel without touching the core.
- Maintained by Bloume SAS, sponsored by UHQ.Monster. [Docs](https://uhq-panel-os-docs.bloume.fr) · [Changelog](https://github.com/BloumeSAS/UHQ-Panel-OS/blob/main/CHANGELOG.md)

</details>

<details open>
<summary><b>👾 UHQ.Monster</b></summary>
<br>

Robust proxy management ecosystem for high-concurrency scraping, social automation and bot protection.

- **Smart infrastructure**: real-time latency/success-rate routing, sticky sessions, captcha/403 detection, adaptive pool scaling.
- **AI-powered scraping**: Llama-3 via Groq to extract proxy data from unstructured sources; integrates RedScrape, GeoNode, Webshare, DataImpulse and dozens of public sources.
- **Real-time monitoring**: live dashboard, per-hostname traffic analytics.
- Next.js frontend + Python/FastAPI async proxy engine, PostgreSQL via Prisma.

</details>

<details open>
<summary><b>💬 BloumeChat</b></summary>
<br>

Real-time communication platform focused on low-latency, always-on voice channels.

- Permanent voice channels, Discord-style servers/channels, strict i18n and strong typing across the codebase.
- Security-by-default: input validation, output escaping, Snowflake `publicId`s (internal DB IDs never exposed).
- Versioned API (`/api/v2/...`), LiveKit-based real-time voice/media layer.

</details>

<details open>
<summary><b>📧 BloumeMail</b></summary>
<br>

- **Infrastructure**: self-hosted Mailcow backend, temporary & alias mailboxes, real mailbox accounts, marketing campaigns.
- **Clients**: web app (Next.js), public API, Android mobile app, browser extension.
- **Payments**: Stripe subscriptions & one-time billing, i18n (FR/EN).

</details>

<details open>
<summary><b>🔐 XAuth (Omega)</b></summary>
<br>

Enterprise-grade license & software-telemetry infrastructure: AES-GCM encryption, HWID binding, IP restrictions, HMAC webhooks. Open-sourced core for transparency and auditability (white-labelling/resale strictly prohibited).

</details>

<details open>
<summary><b>📰 BloumeActu</b></summary>
<br>

Global, multilingual news platform aggregating, rewriting and publishing articles through an autonomous AI pipeline (Groq), with human oversight limited to moderation and configuration.

</details>

<br>

## 🛠️ Technology Stack

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![PostgreSQL](https://img.shields.io/badge/postgresql-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-626CD9?style=for-the-badge&logo=Stripe&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_AI-F55036?style=for-the-badge&logo=lightning&logoColor=white)

</div>

<br>

---

<div align="center">

## 👥 Governance

**Wesley Beaufort**
*Chief Executive Officer*

**Jules Beaufort**
*Founder, Lead Developer & Mandated Proxy (Full Powers)*

<br>

🌐 **[bloume.fr](https://bloume.fr)**

<br>

<sub>This README reflects the organization's repositories as of their latest commit, and is kept in sync by the <a href=".github/workflows/update-readme.yml">update-readme</a> workflow.</sub>

<br>

© 2026 **Bloume SAS**. All rights reserved.
*Next-Gen Software Solutions for a Connected World.*

</div>
