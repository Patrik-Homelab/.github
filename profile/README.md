## 🏠 Welcome to Patrik's Homelab

This organization houses the code, infrastructure tooling, and custom applications that run on my personal home server. While my [main profile](https://github.com/patrick11514) contains my broader open-source work, dotfiles, and astrophotography tools, this space is dedicated to the services powering my daily life, smart home, media hosting, and self-hosted CI/CD.

### 🖥️ Hardware Specifications

My homelab is built for a balance of power efficiency and storage reliability:
* **Compute:** Intel N100 with 32GB DDR4 RAM
* **Main Storage:** ~4.8TB usable capacity configured in ZFS RAIDZ1 (4x 2TB HDDs)
* **Surveillance Storage:** 1x 3TB WD Purple dedicated to camera recordings

### 🏗️ Infrastructure & Environment

The physical server runs **Proxmox VE**, organizing workloads into Virtual Machines and LXC containers on an internal network.

Traffic is routed securely via an Nginx Gateway (SSL & reverse proxy), while Pi-hole handles network-wide DNS and ad-blocking. The infrastructure is segmented by purpose:
* **Smart Home & Surveillance:** Home Assistant (HAOS) VM and Frigate NVR.
* **Media & Storage:** Nextcloud for private cloud, Samba for network storage, and Jellyfin for media streaming.
* **App Hosting:** Dedicated LXC containers for Node.js / SvelteKit web apps and bots, alongside legacy PHP support.
* **Databases & Docker:** MariaDB and Redis LXCs, plus a Docker Swarm VM managing containerized services (Portainer, Vaultwarden, Pterodactyl Wings).
* **CI/CD & Previews:** Self-hosted GitHub Actions runners and an isolated PR Preview Host powered by `Preview-Deployer`.

### 🧱 Hosted Projects

#### 🌐 Public Repositories
* **[Preview-Deployer](https://github.com/Patrik-Homelab/Preview-Deployer)** — Bootstrap scripts and lifecycle tooling to turn a Debian LXC into an isolated PR Preview Deployment Host (`systemd`, `mariadb`, `nginx`, and GitHub Actions).
* **[Web](https://github.com/Patrik-Homelab/Web)** — Personal portfolio website hosted at [patrick115.eu](https://patrick115.eu), built with SvelteKit.
* **[FileManager](https://github.com/Patrik-Homelab/FileManager)** — SvelteKit application for uploading and managing files (primarily images) on the server.
* **[FamilyAPP](https://github.com/Patrik-Homelab/FamilyAPP)** — Centralized family application (gift lists, scheduling, and daily tools).
* **[EnergyFaceHA](https://github.com/Patrik-Homelab/EnergyFaceHA)** — Home Assistant custom integration for the EnergyFace (EFx20 / SDS Micro) solar thermal controller.
* **[storcube-ha](https://github.com/Patrik-Homelab/storcube-ha)** — Home Assistant custom integration for Storcube/ASGOFT battery monitoring.
* **[WeatherApp](https://github.com/Patrik-Homelab/WeatherApp)** — Cross-platform weather app built with Tauri, SvelteKit, and TypeScript.

#### 🔒 Private & Internal Projects
In addition to the public repositories above, this organization hosts several private homelab services and experiments:
* **AI & Automation:** `NinaAI` (AI observatory watcher for N.I.N.A powered by Gemini), `TondaBot` (Gemini-powered Discord assistant), `AgentManager`, `personal_ai`
* **Media & Streaming:** `StreamPlatform` (multi-streaming control platform for YouTube, Twitch & Kick), `NowPlaying`, `SpotSync`, `Ytdlp-fe`
* **Apps & Utilities:** `PteroFrontend`, `CalSync`, `Shortner`

### 🛠️ Homelab Tech Stack

* **Frontend & Apps:** SvelteKit (Svelte 5), TypeScript, Tailwind CSS, Tauri
* **Backend & Integrations:** Node.js, Python (Home Assistant), Bash / `systemd`
* **Databases & Cache:** MariaDB / MySQL (Drizzle ORM), Redis
* **Infrastructure & CI/CD:** Proxmox VE (LXC & VMs), Docker Swarm, Nginx, Pi-hole, Self-hosted GitHub Actions Runners

---
*Looking for my npm packages, Arch Linux dotfiles, or other open-source tools? Head back over to my main profile at [@patrick11514](https://github.com/patrick11514).*
