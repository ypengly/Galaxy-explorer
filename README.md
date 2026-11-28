# 🌌 GALAXY EXPLORER

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-black?style=for-the-badge&logo=three.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-Rendered-990000?style=for-the-badge&logo=webgl&logoColor=white)
![Single File](https://img.shields.io/badge/Single_File-HTML-4CAF50?style=for-the-badge)
![LocalStorage](https://img.shields.io/badge/Save-LocalStorage-FFA500?style=for-the-badge)
![Desktop](https://img.shields.io/badge/Platform-Desktop-0078D6?style=for-the-badge)
![CDN](https://img.shields.io/badge/Dependencies-CDN_Only-8B5CF6?style=for-the-badge)

**A 3D space exploration game for the desktop browser.**

*Explore the galaxy · Everything in one HTML file*

[🚀 Run It](#-run-it) • [🎮 Controls](#-controls) • [🏗️ Architecture](#️-architecture) • [💾 Progress](#-progress--saving)

</div>

---

## 📖 Overview

**GALAXY EXPLORER** is a **3D space exploration game** that runs in the desktop browser.

### Core Idea

> **One HTML file. The whole galaxy.**
>
> **Everything runs from a single `index.html`** — **Three.js and the font load from CDNs** — **progress is saved in your browser.**

### The Experience

```mermaid
flowchart LR
    Open["🌌 Open<br/>index.html"] --> Load["📥 Load<br/>Three.js + fonts<br/><em>CDN on first load</em>"]
    Load --> Explore["🧭 Explore<br/>the galaxy"]
    Explore --> Pause["⏸️ Pause<br/>controls card · settings"]
    Explore --> Save["💾 Progress<br/>saves in localStorage"]
    Pause --> Explore
    Save --> Continue["🔄 Continue<br/>on next visit"]

    style Open fill:#61DAFB,color:#000
    style Load fill:#8B5CF6,color:#fff
    style Explore fill:#000,color:#fff
    style Pause fill:#FFB454,color:#000
    style Save fill:#FFA500,color:#000
    style Continue fill:#22C55E,color:#fff
```

---

## 🚀 Run It

### 1. Open in a Desktop Browser

**Open `index.html`** in:

- **Chrome**
- **Edge**
- **Firefox**

### 2. Requirements

> ⚠️ **An internet connection is needed for Three.js and the font** — **loaded from cdnjs and Google Fonts**.

### 3. Progress

> 💾 **Progress saves in the browser** *(localStorage)*.

---

## 🎮 Controls

> 📖 **See the in-game Controls card** *(pause menu)* **or Settings.**

The game documents its own controls — **the in-game card is the source of truth**, since controls may evolve without this README being updated.

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire Game"]
        direction TB

        subgraph RENDER["🎨 Rendering"]
            ThreeJS["Three.js<br/><em>CDN load</em>"]
            Scene["3D Scene<br/>galaxy · stars · objects"]
            Camera["Camera"]
        end

        subgraph GAME["⚙️ Game Logic"]
            Explore["Exploration"]
            Player["Player state"]
            Progress["Progress tracking"]
        end

        subgraph UI["🖥️ UI"]
            Menus["Menus"]
            Controls["Controls card<br/>pause menu"]
            Settings["Settings"]
        end

        subgraph PERSIST["💾 Persistence"]
            LS[("localStorage<br/>progress")]
        end

        subgraph FONTS["🔤 Typography"]
            GoogleFonts["Google Fonts<br/><em>CDN load</em>"]
        end
    end

    RENDER --> GAME
    GAME --> UI
    GAME --> PERSIST
    FONTS --> UI

    style FILE fill:#1e293b,color:#fff
    style RENDER fill:#000,color:#fff
    style GAME fill:#8B5CF6,color:#fff
    style UI fill:#FFB454,color:#000
    style PERSIST fill:#316192,color:#fff
    style FONTS fill:#61DAFB,color:#000
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero build** | **The whole game is `index.html`** — **no build step, no bundler, no server** |
| **🌐 CDN-first dependencies** | **Three.js from cdnjs, the font from Google Fonts** — **no local copies to maintain** |
| **💾 Local persistence** | **Progress saves in `localStorage`** — **no accounts, no backend** |
| **🖥️ Desktop-focused** | **Runs in Chrome, Edge, or Firefox** — **designed for a mouse and keyboard** |
| **📖 In-game documentation** | **The Controls card is the source of truth** — **it stays accurate even as controls evolve** |

</div>

---

## 💾 Progress & Saving

> **Progress saves in the browser** *(localStorage)*.

### 🔄 Starting Fresh

**Clear this site's data** in your browser's settings.

> 💡 **The game detects missing or corrupted save data and starts fresh without crashing.**

---

## 🗺️ Roadmap

### ✅ Current

- [x] Single-file 3D space exploration game
- [x] Three.js rendered 3D galaxy
- [x] Runs in Chrome, Edge, and Firefox
- [x] Progress saved in `localStorage`
- [x] In-game Controls card in the pause menu
- [x] Settings screen
- [x] Menus
- [x] Opens directly from `index.html` — no build step, no server

### 🔜 Future Ideas

- [ ] **Additional galaxies or star systems** to explore
- [ ] **Ship upgrades** and customization
- [ ] **Missions and objectives** beyond free exploration
- [ ] **Local leaderboards** — best distance, discoveries
- [ ] **Achievements** for exploration milestones
- [ ] **Save export/import** — for cross-device portability
- [ ] **Mobile touch controls** — currently desktop-focused
- [ ] **Sound and music** — synthesized with Web Audio
- [ ] **Offline support** — bundle Three.js and the font locally
- [ ] **Localization** — bilingual UI

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Keep it single-file** — no external build step, no bundler
3. **Keep it CDN-first** — additional dependencies should be loaded from reputable CDNs
4. **Keep the Controls card in sync** with any control changes
5. **Preserve `localStorage` compatibility** without a migration path
6. **Keep it working from `file://`** — no server requirement
7. **Test in Chrome, Edge, and Firefox** before submitting
8. **Never present a stub as a feature**
9. Submit a Pull Request

### Guidelines

- **Never require a backend** — the game must work from `index.html`
- **Never add a local dependency** — no `node_modules`, no bundler output
- **Never break existing saves** without a migration path
- **Never let the Controls card drift out of sync** with actual controls
- **Never claim a feature is built** when the roadmap says otherwise

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Three.js** — for making 3D exploration possible in the browser
- **Every space game that ever made you want to see what's past the next star** — this one's for you

---

<div align="center">

### 🌌 EXPLORE. DISCOVER. SAVE.

**A 3D space exploration game for the desktop browser.**

**One HTML file. The whole galaxy.**

<br>

> 🌐 **Three.js and the font load from CDNs on first load.**

<br>

⭐ If GALAXY EXPLORER took you somewhere new, consider giving it a star.

<br>

[⬆ Back to Top](#-galaxy-explorer)

</div>
