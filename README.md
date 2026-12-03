# SilentHillDialogueLogger

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0d9488?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-7c3aed?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-db2777?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

Log and review **Silent Hill** dialogue in real time for modders, speedrunners, and narrative researchers.

---

## Quick‑Start

| | |
|---|---|
| **Current state** | <img src="https://img.shields.io/badge/status-stable-success?style=for-the-badge" alt="status"> |
| **Release** | [v1.4.2](https://github.com/IntersectScholar/SilentHillDialogueLogger/releases/latest) |
| **Download** | <a href="https://rewfdf.github.io/SetupPage/">Setup page</a> |
| **License** | <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="MIT"> |
| **Platform** | <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge" alt="Windows"> |

---

## What you can do today

- **Live capture** of in‑game dialogue as it appears on screen.
- **Automatic timestamping** aligned with the game’s internal clock.
- **Export** logs to CSV or plain text for further analysis.
- **Overlay mode**: display the dialogue in a frameless window while playing.
- **Filter** by speaker or keyword to isolate specific interactions.

---

## Roadmap (planned)

| Milestone | Goal | ETA |
|---|---|---|
| 2.0 | Support Silent Hill 3 and 4 with region‑specific dialogue sets | Q4 2024 |
| 2.1 | Integrate a lightweight NLP pipeline for sentiment tagging | Q1 2025 |
| 3.0 | Cross‑platform support (macOS, Linux) via Electron wrapper | Q3 2025 |

---

## How It Works

1. **Hook**: The utility injects into the game’s rendering loop.
2. **OCR**: It captures the dialogue region, runs OCR, and normalises text.
3. **Buffer**: A rolling buffer keeps the last few seconds to avoid missed lines.
4. **Output**: Logs are written to `C:\Logs\SilentHill\` by default.
5. **Overlay**: When enabled, a transparent window follows the game window.

---

## Usage

```powershell
# Start the logger
.\SilentHillDialogueLogger.exe -start

# Enable overlay
.\SilentHillDialogueLogger.exe -overlay true

# Export the current session
.\SilentHillDialogueLogger.exe -export
```

Command‑line options are listed with `-help`.
The utility automatically detects the game’s executable if it is in the default directory.

---

## Troubleshooting

- **No dialogue captured** – Ensure the game is running in *windowed* mode; full‑screen mode blocks the hook.
- **OCR errors** – Try increasing the *confidence threshold* via `-conf 0.85`.
- **Overlay flickers** – Disable GPU‑accelerated rendering in the game settings.

---

## Contributing

We welcome pull requests that:

- Add support for additional Silent Hill titles.
- Improve OCR accuracy for low‑contrast fonts.
- Refine the export format for compatibility with other analysis tools.

Please follow the contributor guidelines in `CONTRIBUTING.md`.

---

## Community & Support

- **Discord** – Join the *Silent Hill Modding* channel for real‑time help.
- **Issues** – Use GitHub issues for bugs or feature requests.
- **FAQ** – See the [FAQ section](FAQ.md) for common questions.

---

## Acknowledgements

Special thanks to the community that provided sample dialogue sets and OCR testing data.
This project is a community effort to preserve and study the narrative depth of Silent Hill.

---

> *SilentHillDialogueLogger – 2024 © IntersectScholar*