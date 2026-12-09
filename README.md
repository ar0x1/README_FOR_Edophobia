<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:111827,50:312E81,100:0891B2&height=220&section=header&text=EDOPHOBIA%20GAMES&fontSize=48&fontColor=FFFFFF&fontAlignY=38&desc=PLAY%20%E2%80%A2%20EXPLORE%20%E2%80%A2%20DISCOVER&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="Edophobia Games animated header" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&pause=1100&color=67E8F9&center=true&vCenter=true&width=760&height=42&lines=Three+browser+games.;One+creator+research+workspace.;Made+to+play.+Built+to+explore." alt="Three browser games. One creator research workspace. Made to play. Built to explore." />
</p>

<p align="center">
  <a href="https://edophobia.github.io/"><img src="https://img.shields.io/badge/OPEN-ARCADE-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open arcade" /></a>
  <a href="https://edophobia.github.io/outlierphobia/"><img src="https://img.shields.io/badge/EXPLORE-OUTLIERPHOBIA-0891B2?style=for-the-badge&logo=youtube&logoColor=white" alt="Explore Outlierphobia" /></a>
  <a href="https://github.com/Edophobia/edophobia.github.io"><img src="https://img.shields.io/badge/SOURCE-GITHUB-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Source repository" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/3-BROWSER%20GAMES-111827?style=flat-square" alt="Three browser games" />
  <img src="https://img.shields.io/badge/UNITY-WEBGL-black?style=flat-square&logo=unity" alt="Unity WebGL" />
  <img src="https://img.shields.io/badge/TOOLS-YOUTUBE%20DATA%20API-red?style=flat-square&logo=youtube" alt="YouTube Data API" />
  <img src="https://img.shields.io/badge/HOSTED-GITHUB%20PAGES-222222?style=flat-square&logo=githubpages" alt="GitHub Pages" />
</p>

---

## ✦ The experience

**Edophobia Games** brings together a mini arcade and a creator-research tool in one browser-first collection. Jump into a game, chase a high score, or use **Outlierphobia** to discover videos that outperform a channel's usual numbers.

This repository is the README showcase and its image assets. The playable website and application source live in **[Edophobia/edophobia.github.io](https://github.com/Edophobia/edophobia.github.io)**.

## 🎮 Pick your game

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="https://edophobia.github.io/bloom-and-doom/"><img src="./assets/bloom-and-doom.jpg" width="100%" alt="Bloom & Doom game cover" /></a>
      <h3>🌱 Bloom &amp; Doom</h3>
      <strong>GARDEN DEFENSE</strong>
      <p>Build your garden, collect sunlight, and hold the line against waves of invaders.</p>
      <sub>Adventure · Mini-games · Almanac · Shop</sub><br />
      <a href="https://edophobia.github.io/bloom-and-doom/"><strong>▶ PLAY NOW</strong></a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://edophobia.github.io/prism-pulse/"><img src="./assets/prism-pulse.jpg" width="100%" alt="Prism Pulse game cover" /></a>
      <h3>💠 Prism Pulse</h3>
      <strong>NEON RHYTHM PLATFORMER</strong>
      <p>Jump through a neon world where timing, music, and reflexes collide.</p>
      <sub>Neon Skyline · Voltage Rush · Event Horizon</sub><br />
      <a href="https://edophobia.github.io/prism-pulse/"><strong>▶ PLAY NOW</strong></a>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://edophobia.github.io/squarewave/"><img src="./assets/squarewave.jpg" width="100%" alt="Squarewave game cover" /></a>
      <h3>〰️ Squarewave</h3>
      <strong>SIGNAL-RIDING PLATFORMER</strong>
      <p>Switch between cube and ship movement, follow the beat, and survive the signal.</p>
      <sub>First Signal · Overclock · Flatline</sub><br />
      <a href="https://edophobia.github.io/squarewave/"><strong>▶ PLAY NOW</strong></a>
    </td>
  </tr>
</table>

### ⌨️ Quick controls

| Game | Controls |
|---|---|
| **Bloom &amp; Doom** | Mouse · `1`–`9` seeds · `S` shovel · `F` fast-forward · `Esc` pause |
| **Prism Pulse** | `Space` / click jump · `P` practice · `Esc` pause · `F9` hitboxes · `F8` secret auto-play |
| **Squarewave** | `Space` / click jump or fly · `R` restart · `Z` / `X` checkpoints · `Esc` pause |

> Best experienced on a desktop browser with a keyboard. Use `F11` for browser fullscreen.

## 📊 Outlierphobia

**Find the videos that break the pattern.** Outlierphobia is a YouTube research workspace. Add channels, browse their uploads, spot unusually high-performing videos, and save useful examples into folders with notes.

- **Collect:** organize channels into custom folders using URLs, handles, IDs, or video links.
- **Discover:** compare uploads using an age-adjusted outlier score.
- **Filter:** search titles and narrow results by score, views, views per day, subscribers, duration, and date.
- **Research:** save videos to multiple folders and attach notes.
- **Back up:** export and import workspace data as JSON.

**The score:** Outlierphobia compares a video's views with the age-adjusted median of up to 14 nearby uploads (normally up to seven before and seven after). A score of `5×` means approximately five times the adjusted views of its comparison baseline. It is a research heuristic—not an official YouTube metric or a prediction of future performance.

**Services:** YouTube Data API v3 supplies public video/channel information. Firebase Authentication and Cloud Firestore provide Google sign-in and cloud workspace storage. IndexedDB caches video data locally. Add your own API key in **Settings → YouTube API key**; local mode (`?local`) avoids Firebase sign-in but still requires a YouTube API key. API quota limits apply.

## ⚙️ Built with

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,unity,firebase,github&perline=6" alt="HTML, CSS, JavaScript, Unity, Firebase and GitHub" />
</p>

| Area | Stack |
|---|---|
| Arcade launcher | HTML, CSS, JavaScript |
| Games | Unity WebGL, WebAssembly |
| Outlierphobia | HTML, CSS, JavaScript modules |
| Video research | YouTube Data API v3 |
| Accounts and cloud data | Firebase Authentication, Cloud Firestore |
| Browser cache | IndexedDB |
| Hosting | GitHub Pages |

## 🚀 Run locally

The playable project is maintained in the source repository. Run it from the project root with a local web server:

```bash
git clone https://github.com/Edophobia/edophobia.github.io.git
cd edophobia.github.io
python3 -m http.server 8000
```

Open **http://localhost:8000/**. Outlierphobia's local workspace is at **http://localhost:8000/outlierphobia/?local**. Use HTTP rather than opening the HTML file directly. Local mode does not remove the YouTube API-key requirement.

## 🗂️ Repositories

**This showcase repository**

```text
README_FOR_Edophobia/
├── README.md
└── assets/
    ├── bloom-and-doom.jpg
    ├── prism-pulse.jpg
    └── squarewave.jpg
```

**Playable project:** [Edophobia/edophobia.github.io](https://github.com/Edophobia/edophobia.github.io) — contains the launcher, three exported Unity WebGL builds, and the Outlierphobia app (`index.html`, `app.js`, `config.js`, `style.css`). The repository contains exported WebGL builds, not the original Unity Editor projects.

## ✧ Project notes

- The games are fan-made experiences inspired by **Geometry Dash** and are not affiliated with or endorsed by RobTop Games.
- Keep personal YouTube API keys private. Restrict keys to YouTube Data API v3 and the intended website origins.
- No license is included in this showcase repository. Do not assume its assets or documentation may be redistributed without permission.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891B2,50:312E81,100:111827&height=120&section=footer&animation=fadeIn" width="100%" alt="Edophobia Games animated footer" />
  <strong>Thanks for visiting Edophobia Games.</strong><br />
  <sub>Play something. Discover something. Repeat.</sub>
</p>
