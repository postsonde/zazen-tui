# 🌀 ⛩️Zazen TUI
> **⚡ RAW INTERFACE // postsonde·**<br>
> A minimalist terminal user interface (TUI) for Zazen & Kinhin meditation, built with [Textual](https://textualize.io) and the **Dracula** theme.

<p align="center">
  <img src="screenshot.gif" alt="Zazen Terminal Suite Demo" width="85%" />
</p>

## ✨ Key Features

- **Rotating Spiral & Focus Mode (`a`):** Smooth open spiral animation with a Dracula color gradient — auto-fades UI hints after 2.5 seconds for distraction-free sitting.
- **Complete Zen Session Flow (`p` / `k` / `2`):** Configure preparation countdown (`0–5 min`), Zazen (`1–120 min`), Kinhin walking meditation (`5–15 min`), and an optional 2nd Zazen round.
- **Synthesized Singing Bowl Audio (`s`):** Generates harmonic singing bowl and bell tones in-memory via `paplay` / `aplay` with a subtle Visual Bell.
- **Multi-Language & Koans (`Ctrl+P` / `l` / `c`):** Switch between German, English, and Japanese via the Command Palette and cycle through traditional Zen Koans.

## 📦 Installation

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B) ![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B) [![PyPI](https://img.shields.io/pypi/v/zazen-tui?color=1E40AF&logo=pypi&logoColor=FFD43B)](https://pypi.org/project/zazen-tui/)

```bash
pipx install zazen-tui
```

## 🚀 Usage

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)

```bash
zazen
```

### Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Start / Pause session |
| `↑` / `↓` | Adjust Zazen (`±5 min`) |
| `←` / `→` | Fine-tune Zazen (`±1 min`) |
| `p` | Set preparation timer (`0–5 min`) |
| `k` | Cycle Kinhin duration (`Off / 5m / 10m / 15m`) |
| `2` | Toggle 2nd Zazen round |
| `a` | Toggle spiral animation |
| `t` | Cycle timer display (`Bar / Digits / Hidden`) |
| `s` | Cycle sound (`Bowl / Bell / System / Mute`) |
| `c` | Next Zen Koan |
| `l` | Cycle language (`DE / EN / JP`) |
| `Ctrl+P` | Command Palette |
| `r` | Reset timer |
| `q` | Quit |

## 📄 License

* [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)  **🄯** ![All Lights Returned](https://img.shields.io/badge/All%20Lights%20Returned-D4AF37) **©** [postsonde](https://postsonde.github.io)·

---

<p align="center"><code>Status: Active | postsonde.github.io | License: GNU GPLv3 | Simulated Gemini/Web Hybrid</code></p>
