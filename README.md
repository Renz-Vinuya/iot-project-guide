# IoT Project Guide

My step-by-step format for documenting and publishing IoT / Wokwi projects on GitHub. Follow it every time so every project repo looks and works the same.

## Contents

1. [Repo naming](#1-repo-naming)
2. [Project folder structure](#2-project-folder-structure)
3. [Export from Wokwi](#3-export-from-wokwi)
4. [Write the README](#4-write-the-readme)
5. [The Wokwi button](#5-the-wokwi-button)
6. [Push to GitHub](#6-push-to-github)
7. [Example](#7-example)

---

## 1. Repo naming

Use lowercase words joined by hyphens, in the pattern `board-what-it-does`.

| Good                          | Avoid                      |
| ----------------------------- | -------------------------- |
| `arduino-uno-traffic-light`   | `Simple_Traffic_LIght`     |
| `esp32-dht22-weather-station` | `project1`                 |
| `pico-servo-sweep`            | `My IoT Project (final)`   |

Also set these on GitHub:

- **Description:** one line, e.g. "Traffic light simulation with LCD countdown on Arduino Uno (Wokwi)"
- **Topics:** `wokwi`, `arduino` (or the board), `simulation`, `iot`

One repo per project, so each gets its own README and Wokwi button.

## 2. Project folder structure

```
repo-name/
├── sketch.ino        # or main.py / main.c, whatever Wokwi gave you
├── diagram.json
├── libraries.txt
├── docs/
│   └── circuit.png   # screenshot of the circuit
└── README.md
```

`wokwi-project.txt` is optional. The Wokwi button in the README replaces it.

## 3. Export from Wokwi

1. Finish the project and click **Save**.
2. Click the **Download** icon to get the ZIP.
3. Unzip it into a folder named after the repo.
4. Screenshot the circuit and save it as `docs/circuit.png`.
5. Copy the project link (`https://wokwi.com/projects/<id>`). It is also inside `wokwi-project.txt`.

## 4. Write the README

Copy [`templates/PROJECT_README.md`](templates/PROJECT_README.md) into the project folder as `README.md`, then fill in every section and replace `<WOKWI_PROJECT_URL>`.

## 5. The Wokwi button

Put this at the top of the project README:

```markdown
[![Run on Wokwi](https://img.shields.io/badge/Run%20on-Wokwi-00b8d4?style=for-the-badge&logo=arduino&logoColor=white)](https://wokwi.com/projects/<PROJECT_ID>)
```

Before pushing, open the link in a private window to confirm it works while logged out.

## 6. Push to GitHub

1. Create the empty repo on GitHub (name, description, topics).
2. In the project folder:

```bash
git init
git add .
git commit -m "Add <project name> Wokwi project"
git branch -M main
git remote add origin https://github.com/<username>/<repo-name>.git
git push -u origin main
```

If asked for a password, use a personal access token, or sign in through GitHub Desktop / VS Code.

Run through [`templates/CHECKLIST.md`](templates/CHECKLIST.md) before pushing.

## 7. Example

See [`examples/arduino-uno-traffic-light`](examples/arduino-uno-traffic-light/README.md) for a finished README.
