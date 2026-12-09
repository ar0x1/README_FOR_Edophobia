<div align="center">

# EDOPHOBIA GAMES

### Play. Explore. Find the outliers.

A collection of browser-playable games and creator-research tools — built for curiosity, experimentation, and a little bit of competition.

<p>
  <a href="https://edophobia.github.io/">🎮 Open the Arcade</a>
  ·
  <a href="https://edophobia.github.io/outlierphobia/">📊 Open Outlierphobia</a>
  ·
  <a href="https://github.com/Edophobia/edophobia.github.io">View source</a>
</p>

</div>

---

## What is this?

**Edophobia Games** is a browser-based collection hosted as a static website. The main page brings together three playable games, each with its own style and challenge. The same repository also contains **Outlierphobia**, a separate YouTube research tool for finding videos that perform unusually well compared with a channel's other uploads.

There is no single framework or build pipeline for the whole repository: the arcade games are exported Unity WebGL builds, while the launcher and Outlierphobia are built with standard web technologies.

## The arcade

<p align="center">
  <a href="https://edophobia.github.io/bloom-and-doom/"><img src="img/bloom-and-doom.jpg" alt="Bloom & Doom" width="31%"></a>
  <a href="https://edophobia.github.io/prism-pulse/"><img src="img/prism-pulse.jpg" alt="Prism Pulse" width="31%"></a>
  <a href="https://edophobia.github.io/squarewave/"><img src="img/squarewave.jpg" alt="Squarewave" width="31%"></a>
</p>

| Game | Genre | What to expect | Main controls |
|---|---|---|---|
| **[Bloom & Doom](https://edophobia.github.io/bloom-and-doom/)** | Garden / lane-defense strategy | Plant your garden, collect sunlight, and defend against incoming waves across day, night, pool, fog, and roof stages. Includes Adventure, Mini-games, Almanac, and Shop sections. | Mouse to play · `1`–`9` select seeds · `S` shovel · `F` fast-forward · `Esc` pause |
| **[Prism Pulse](https://edophobia.github.io/prism-pulse/)** | Neon rhythm platformer | Three levels with their own synthesized soundtracks: **Neon Skyline** (Easy), **Voltage Rush** (Hard), and **Event Horizon** (Extreme). | `Space` / click to jump · `P` practice · `Esc` pause · `F9` hitboxes · `F8` secret auto-play |
| **[Squarewave](https://edophobia.github.io/squarewave/)** | Rhythm platformer | Ride the signal, switching between cube jumps and ship flight across **First Signal** (Easy), **Overclock** (Hard), and **Flatline** (Extreme). | `Space` / click to jump or fly · `R` restart · `Z` / `X` checkpoints · `Esc` pause |

The arcade homepage recommends playing on a computer with a keyboard. Press `F11` for browser fullscreen.

## Outlierphobia

**Outlierphobia** is a standalone video-discovery workspace included in this repository at `/outlierphobia/`. Add YouTube channels, collect their uploads, compare each video's performance with nearby uploads, and save promising examples into organized folders.

### How the outlier score works

For each eligible video, Outlierphobia compares its view count with the **median performance of nearby uploads from the same channel**. The comparison is adjusted using an estimated view-growth curve so that videos of different ages can be compared more fairly.

```text
outlier score = video views / median(age-adjusted views of nearby uploads)
```

The app uses up to **14 neighboring uploads** — normally up to seven before and seven after the video. Uploads younger than one day are not used as comparison points. A score of `5x`, for example, means the video has roughly five times the age-adjusted view count of its neighboring-upload baseline. This is an analytical heuristic, not an official YouTube metric or a guarantee of future performance.

### What you can do

- **Build channel collections.** Create channel folders and add channels using a YouTube channel URL, `@handle`, channel ID, video URL, or a search term.
- **Explore uploads.** Load long-form videos and optionally include Shorts.
- **Find standouts.** Sort by outlier score, total views, views per day, upload date, channel subscribers, or video length.
- **Narrow the results.** Search video titles and filter by score, views, views per day, subscriber count, duration, and upload date.
- **Save research.** Organize videos into custom save folders, assign a video to more than one folder, and attach notes.
- **Back up your workspace.** Export a JSON backup and import it later. Imports merge into the current workspace instead of deleting existing folders or saved videos.
- **Keep data fresh.** Recent uploads have their view counts refreshed whenever the channel is opened; older view counts are refreshed on a daily cycle.

### YouTube API setup

Outlierphobia reads public video and channel information through the **YouTube Data API v3**, using an API key that you provide.

1. Open the [Google Cloud API Library](https://console.cloud.google.com/apis/library/youtube.googleapis.com) and enable **YouTube Data API v3** for a Google Cloud project.
2. Open [Google Cloud Credentials](https://console.cloud.google.com/apis/credentials) and create an API key.
3. Restrict the key to **YouTube Data API v3**. For a deployed site, also configure website/referrer restrictions for the domains where you use it.
4. Open Outlierphobia, go to **Settings → YouTube API key**, paste the key, and save it. The app checks the key before accepting it.

YouTube API quota limits apply. If the daily quota is exhausted, data refreshes may pause until the quota resets.

### Accounts and local data

Outlierphobia supports two storage modes:

| Mode | Sign-in | Workspace data | Video cache |
|---|---|---|---|
| **Firebase mode** (default when configured) | Google sign-in | User folders, channel information, saved videos, notes, and the user's API-key setting are stored in Firebase/Firestore. | IndexedDB in the browser |
| **Local mode** (`?local`) | No account sign-in | Workspace data is kept in that browser's local storage. | IndexedDB in the browser |

To open local mode during development, visit:

```text
http://localhost:8000/outlierphobia/?local
```

Local mode is useful for trying the interface without Firebase authentication. **It does not remove the YouTube API-key requirement** for loading YouTube data.

The JSON backup export intentionally excludes the YouTube API key. Keep your key private and use Google's API and referrer restrictions; do not commit personal API keys to the repository.

## Technology

| Area | Implementation |
|---|---|
| Arcade launcher | HTML, CSS, and browser-native JavaScript |
| Games | Unity WebGL exports, including loader scripts, WebAssembly, framework, and compressed game data |
| Outlierphobia UI | HTML and CSS |
| Outlierphobia logic | JavaScript ES modules |
| Video and channel data | YouTube Data API v3 |
| Sign-in and cloud workspace | Firebase Authentication and Cloud Firestore |
| Browser persistence | IndexedDB for video cache; `localStorage` for local-mode data and interface preferences |
| Hosting model | Static website, suitable for GitHub Pages |

The repository does not include a Node.js package manifest or a project-wide build command. The Unity games are already exported for the web.

## Run it locally

You only need Git and a local static-file server. No `npm install` step is required for the repository as it currently exists.

```bash
git clone https://github.com/Edophobia/edophobia.github.io.git
cd edophobia.github.io
python3 -m http.server 8000
```

Then open these addresses in your browser:

- Arcade homepage: `http://localhost:8000/`
- Bloom & Doom: `http://localhost:8000/bloom-and-doom/`
- Prism Pulse: `http://localhost:8000/prism-pulse/`
- Squarewave: `http://localhost:8000/squarewave/`
- Outlierphobia in local mode: `http://localhost:8000/outlierphobia/?local`

Use an HTTP server rather than opening the HTML files directly with `file://`. Outlierphobia loads JavaScript modules and uses browser storage APIs, which are designed to run from a web origin.

### Firebase mode in a fork

The current Firebase web configuration is read from `outlierphobia/config.js`. A fork that needs its own cloud accounts should use its own Firebase project, configure Google sign-in and the authorized domains, and set Firestore security rules that restrict each user to their own records. The rules are managed in Firebase and are not included in this repository, so verify them before deploying a fork. You can use `?local` when you only need browser-local testing.

## Deploy with GitHub Pages

This repository is named `edophobia.github.io` and includes a `.nojekyll` file. To publish it as a GitHub Pages user site:

1. Open the repository's **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select the `main` branch and the repository root (`/`).
4. Save the settings and let Pages publish the site.

The expected site addresses are `https://edophobia.github.io/` and `https://edophobia.github.io/outlierphobia/` once Pages deployment is enabled and complete.

## Repository map

```text
.
├── index.html                 # Main Edophobia Games launcher
├── .nojekyll                  # Disables Jekyll processing on GitHub Pages
├── img/                       # Arcade card screenshots
│   ├── bloom-and-doom.jpg
│   ├── prism-pulse.jpg
│   └── squarewave.jpg
├── bloom-and-doom/            # Bloom & Doom WebGL build
│   ├── index.html
│   ├── Build/                 # Unity loader, framework, WASM, and data
│   └── TemplateData/          # Unity WebGL template assets
├── prism-pulse/               # Prism Pulse WebGL build
│   ├── index.html
│   ├── Build/
│   └── TemplateData/
├── squarewave/                # Squarewave WebGL build
│   ├── index.html
│   ├── Build/
│   └── TemplateData/
└── outlierphobia/              # YouTube research application
    ├── index.html             # App structure and dialogs
    ├── app.js                 # API, scoring, caching, state, and UI logic
    ├── config.js              # Firebase web configuration
    └── style.css              # App styling and responsive layout
```

## Working on the project

- **Update the arcade homepage:** edit the cards, descriptions, links, or styling in the root `index.html`.
- **Update Outlierphobia:** edit `outlierphobia/index.html`, `outlierphobia/app.js`, and `outlierphobia/style.css` as needed. Keep the Firebase configuration in `outlierphobia/config.js` aligned with the Firebase project used for deployment.
- **Update a Unity game:** replace that game's exported `Build/` and `TemplateData/` assets with a matching Unity WebGL export, and keep the loader/data/framework/WASM filenames consistent with the game's `index.html`.

> **Unity source note:** this repository contains the exported WebGL builds, not the original Unity editor projects. You can host and play the included builds from this repository, but you cannot regenerate the games from source here unless the corresponding Unity projects are supplied separately.

## Browser notes and troubleshooting

- **A game stays on its loading screen:** use a modern browser with WebGL and WebAssembly enabled, and allow the initial game assets to download.
- **Outlierphobia cannot load channel data:** check that your API key is valid, YouTube Data API v3 is enabled, and the key's restrictions allow the site origin. Also check whether the YouTube API quota has been reached.
- **The app does not start from a folder opened on disk:** start the local HTTP server shown above and use the `http://localhost:8000` address.
- **Google sign-in does not work on a custom deployment:** confirm that the deployment domain is an authorized Firebase Authentication domain. For interface testing without sign-in, use `?local`.
- **The game controls feel awkward on a phone:** the arcade homepage recommends a computer with a keyboard; the games are best experienced with keyboard controls.

## Credits and project notes

- The arcade homepage presents the games as AI-built browser experiences and displays per-game attribution labels.
- The games are fan-made experiences inspired by **Geometry Dash**. This project is not affiliated with or endorsed by RobTop Games.
- Outlierphobia uses public data from the YouTube Data API v3 and Firebase services. YouTube, Google, Firebase, and Unity are trademarks of their respective owners; this project is not an official product of those companies.

## License

There is currently no `LICENSE` file in this repository. Until the maintainer adds an explicit license, do not assume that the source, game builds, artwork, or other assets are available for unrestricted reuse or redistribution. Contact the repository owner for permission.

---

<div align="center">

**Made for the Edophobia community.**

</div>
