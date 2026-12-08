<div align="center">

[English](README.md) | [Français](README_FR.md)

<br><br>

<img src="assets/logo.png" alt="Bloume SAS Logo" width="120">

# Bloume SAS
### *Solutions Logicielles Next-Gen*

[![Organisation](https://img.shields.io/badge/Organisation-BloumeSAS-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/BloumeSAS)
[![Statut](https://img.shields.io/badge/Statut-Mode_Innovation-06b6d4?style=for-the-badge)](https://github.com/BloumeSAS)
[![Site_Web](https://img.shields.io/badge/Site_Web-bloume.fr-10b981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bloume.fr)
[![Licence](https://img.shields.io/badge/Licence-Propriétaire-ef4444?style=for-the-badge)](#)
[![Mise à jour](https://img.shields.io/badge/dynamic/json?color=a855f7&style=for-the-badge&label=Mise%20%C3%A0%20jour&query=%24.updated_at&url=https%3A%2F%2Fapi.github.com%2Frepos%2FBloumeSAS%2F.github)](https://github.com/BloumeSAS/.github/commits/main)

---

<p align="center">
  <b>Pionnier de la prochaine ère des infrastructures numériques.</b><br>
  Nous concevons, déployons et exploitons des plateformes auto-hébergées pour l'identité, la sécurité, la communication et la croissance — de l'infrastructure proxy aux SDK anti-fraude open source.
</p>

</div>

<br>

## 🧭 Vue d'ensemble de l'écosystème

| Projet | Description | Stack | Statut |
| :--- | :--- | :--- | :---: |
| **[Bloume SAS](https://bloume.fr)** | Plateforme corporate & site de l'entreprise | Next.js 16 · TypeScript · Prisma | 🟢 `Actif` |
| **[BloumeID](#-bloumeid)** | Fingerprinting, anti-spoofing & threat intelligence, open source et auto-hébergé | Next.js 16 · PostgreSQL · Valkey/Redis | 🟢 `Actif` |
| **[UHQ Panel OS](#-uhq-panel-os)** | Panel open source auto-hébergé pour gérer, superviser et revendre des proxies | NestJS · React/Vite · Prisma · Docker | 🟢 `Actif` |
| **[UHQ.Monster](#-uhqmonster)** | Infrastructure proxy haute performance & moteur de scraping assisté par IA | Next.js · Python (FastAPI/asyncio) · Groq AI | 🟢 `Actif` |
| **UHQ Panel OS Docs** | Site de documentation officiel de UHQ Panel OS | VitePress | 🟢 `Actif` |
| **[BloumeChat](#-bloumechat)** | Plateforme de chat et de communauté temps réel avec salons vocaux permanents | Next.js · NestJS · LiveKit | 🟡 `En cours` |
| **BloumeMail** | Email-as-a-Service : boîtes temporaires, alias, campagnes, app mobile | Next.js 16 · Mailcow · Prisma | 🟢 `Actif` |
| **XAuth (Omega)** | Infrastructure open source de licence & télémétrie logicielle (HWID, AES-GCM, webhooks) | React · Express · TypeScript · MySQL | 🟢 `Actif` |
| **BloumeActu** | Plateforme d'actualités mondiale et multilingue pilotée par IA (pipeline de contenu autonome) | React · NestJS · Prisma · Groq AI | 🟠 `Phase initiale` |

<br>

## ⚙️ Détails Techniques

<details open>
<summary><b>🪪 BloumeID</b></summary>
<br>

Alternative open source et auto-hébergée à **Fingerprint.com Pro** et **ThumbmarkJS Pro**, sans coût par requête ni dépendance SaaS tierce.

- **104 signaux déterministes & sondes anti-spoof** : Canvas 2D, WebGL 1/2, WebGPU, OfflineAudioContext, détection de polices, détection de bots/headless (Playwright, Puppeteer, Selenium, CDP).
- **Compatibilité Dual-API** : remplacement direct des SDK `ThumbmarkJS` et `Fingerprint.com`.
- **GeoLite2 + Trie CIDR Radix** (54 000+ plages) : résolution Pays/Ville/ASN/VPN/Proxy/Tor/Datacenter en &lt;1ms.
- **Rule Engine SOC & webhooks signés HMAC** : règles dynamiques `allow` / `challenge` / `block` / `flag`, protection anti-SSRF.
- SDK publié : [`@bloume/id`](https://www.npmjs.com/package/@bloume/id) · Console admin avec carte choroplèthe, classements ASN, journal d'audit.

</details>

<details open>
<summary><b>🛰️ UHQ Panel OS</b></summary>
<br>

Plateforme complète pour opérateurs de proxies, livrée en une seule image Docker, sous **licence MIT**.

- **API REST NestJS** + PostgreSQL/Prisma, panel admin **React/Vite/Tailwind**, **moteur de proxy TCP** intégré (HTTP + CONNECT).
- Dashboard en direct : threads, sessions, santé du pool et trafic via WebSocket.
- Quotas, limites de bande passante/threads, expiration, filtres pays, listes blanches d'IP, ports dédiés.
- Système d'add-ons pour étendre le panel sans toucher au cœur.
- Maintenu par Bloume SAS, sponsorisé par UHQ.Monster. [Docs](https://uhq-panel-os-docs.bloume.fr) · [Changelog](https://github.com/BloumeSAS/UHQ-Panel-OS/blob/main/CHANGELOG.md)

</details>

<details open>
<summary><b>👾 UHQ.Monster</b></summary>
<br>

Écosystème robuste de gestion de proxies pour le scraping à forte concurrence, l'automatisation sociale et la protection anti-bot.

- **Infrastructure intelligente** : routage en temps réel par latence/taux de succès, sessions persistantes, détection captcha/403, scaling adaptatif du pool.
- **Scraping assisté par IA** : Llama-3 via Groq pour extraire des données de proxies depuis des sources non structurées ; intègre RedScrape, GeoNode, Webshare, DataImpulse et des dizaines de sources publiques.
- **Monitoring temps réel** : dashboard en direct, analytics de trafic par domaine.
- Frontend Next.js + moteur proxy Python/FastAPI asynchrone, PostgreSQL via Prisma.

</details>

<details open>
<summary><b>💬 BloumeChat</b></summary>
<br>

Plateforme de communication temps réel axée sur des salons vocaux permanents à basse latence.

- Salons vocaux permanents, serveurs/salons façon Discord, i18n stricte et typage fort sur tout le code.
- Sécurité par défaut : validation des entrées, échappement des sorties, identifiants publics Snowflake (les ID internes ne sont jamais exposés).
- API versionnée (`/api/v2/...`), couche voix/média temps réel basée sur LiveKit.

</details>

<details open>
<summary><b>📧 BloumeMail</b></summary>
<br>

- **Infrastructure** : backend Mailcow auto-hébergé, boîtes temporaires et alias, comptes mailbox réels, campagnes marketing.
- **Clients** : application web (Next.js), API publique, application mobile Android, extension navigateur.
- **Paiements** : abonnements et paiements uniques Stripe, i18n (FR/EN).

</details>

<details open>
<summary><b>🔐 XAuth (Omega)</b></summary>
<br>

Infrastructure de classe Entreprise pour la licence et la télémétrie logicielle : chiffrement AES-GCM, liaison HWID, restrictions IP, webhooks HMAC. Cœur rendu open source pour la transparence et l'auditabilité (marque blanche/revente strictement interdites).

</details>

<details open>
<summary><b>📰 BloumeActu</b></summary>
<br>

Plateforme d'actualités mondiale et multilingue qui agrège, reformule et publie des articles via un pipeline IA autonome (Groq), la supervision humaine se limitant à la modération et au paramétrage.

</details>

<br>

## 🛠️ Stack Technologique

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

## 👥 Gouvernance

**Wesley Beaufort**
*Président Directeur Général*

**Jules Beaufort**
*Fondateur, Lead Développeur & Mandataire (Pleins Pouvoirs)*

<br>

🌐 **[bloume.fr](https://bloume.fr)**

<br>

<sub>Ce README reflète les dépôts de l'organisation au dernier commit connu, maintenu synchronisé par le workflow <a href=".github/workflows/update-readme.yml">update-readme</a>.</sub>

<br>

© 2026 **Bloume SAS**. Tous droits réservés.
*Solutions Logicielles Next-Gen pour un monde connecté.*

</div>
