<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:0EA5E9,100:0369A1&height=220&section=header&text=Param%20Patel&fontSize=42&fontColor=E0F2FE&animation=fadeIn&fontAlignY=38&desc=Software%20Engineer%20%7C%20AI%20%2B%20Computer%20Vision&descAlignY=55&descSize=18)

<a href="https://github.com/ParamPate">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=38BDF8&center=true&vCenter=true&width=560&lines=Software+Engineer+%7C+AI+%2B+Computer+Vision;University+of+Toronto+%C2%B7+Software+Engineering;Building+systems+that+see+and+think" alt="Typing SVG" />
</a>

<br/>

![University of Toronto](https://img.shields.io/badge/University%20of%20Toronto-Honours%20B.Sc.%20Software%20Engineering%20(Co--op)-0284C7?style=flat-square&logo=google-scholar&logoColor=white)
![Location](https://img.shields.io/badge/Toronto,%20ON-0C4A6E?style=flat-square&logo=googlemaps&logoColor=white)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white)](https://parampate.github.io/Personal-Website/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0C4A6E?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/param-patel-9589b226a/)
[![Email](https://img.shields.io/badge/Email-0284C7?style=for-the-badge&logo=gmail&logoColor=white)](mailto:para.patel@mail.utoronto.ca)
<br/>
</div>

---

### 🧠 About Me

I'm a Software Engineering co-op student at the **University of Toronto Scarborough** (Honours B.Sc., Co-op). I write code, train neural networks, and build systems that see and think: perception pipelines for a driverless race car, RAG systems in production, and computer vision tools that ship to real clients. I usually split my time between multi-agent workflows, perception models, and way too many Valorant games.

**🎯 Open To:** Summer 2027 Internships · Software Engineering · Data Engineering · AI/ML Engineering · Full-Stack

---

### 🛠️ Tech Stack

**Languages**

![Python](https://skillicons.dev/icons?i=py) ![C](https://skillicons.dev/icons?i=c) ![C++](https://skillicons.dev/icons?i=cpp) ![Java](https://skillicons.dev/icons?i=java) ![JavaScript](https://skillicons.dev/icons?i=js) ![TypeScript](https://skillicons.dev/icons?i=ts) <img src="https://raw.githubusercontent.com/LelouchFR/skill-icons/main/assets/postgresql-dark.svg" height="48" alt="SQL" title="SQL" /> ![HTML/CSS](https://skillicons.dev/icons?i=html,css)

**AI & Vision**

![PyTorch](https://skillicons.dev/icons?i=pytorch) ![scikit-learn](https://skillicons.dev/icons?i=sklearn) ![OpenCV](https://skillicons.dev/icons?i=opencv)

**Full-Stack**

![React](https://skillicons.dev/icons?i=react) ![Svelte](https://skillicons.dev/icons?i=svelte) ![Vite](https://skillicons.dev/icons?i=vite) ![Node.js](https://skillicons.dev/icons?i=nodejs) ![FastAPI](https://skillicons.dev/icons?i=fastapi) ![Flask](https://skillicons.dev/icons?i=flask) ![Supabase](https://skillicons.dev/icons?i=supabase) ![SQLite](https://skillicons.dev/icons?i=sqlite) ![Firebase](https://skillicons.dev/icons?i=firebase) ![Android](https://skillicons.dev/icons?i=androidstudio)

**Systems & Tools**

![Linux](https://skillicons.dev/icons?i=linux) ![Docker](https://skillicons.dev/icons?i=docker) ![AWS](https://skillicons.dev/icons?i=aws) ![Git](https://skillicons.dev/icons?i=git) ![GitHub](https://skillicons.dev/icons?i=github) ![Vercel](https://skillicons.dev/icons?i=vercel) ![Raspberry Pi](https://skillicons.dev/icons?i=raspberrypi) ![Arduino](https://skillicons.dev/icons?i=arduino)

---

### 🚀 Featured Projects

<details>
<summary><b>🌬️ Breath of Life</b> · ESP32 / Wi-Fi CSI / Python / TypeScript · Hack the Valley</summary>
<br/>

Contactless breathing observation using two low-cost ESP32 boards and Wi-Fi Channel State Information.

| | |
|---|---|
| **Stack** | ESP32, Wi-Fi CSI, Python, TypeScript |
| **Event** | Hack the Valley |
| **Demo** | [Watch on YouTube](https://youtu.be/qeF7PjO_inE) |
| **Repository** | [ParamPate/Breath-of-Life](https://github.com/ParamPate/Breath-of-Life) |

- Detects breathing without cameras or wearables by reading how a person's chest motion disturbs the Wi-Fi signal between two ESP32 boards.
- Processes raw CSI streams in Python and shows the live breathing signal in a TypeScript dashboard.

</details>

<details>
<summary><b>🧱 SK Brickhouse</b> · TypeScript / Svelte / Vite / Vercel</summary>
<br/>

Scan a photo of loose LEGO pieces and see which sets they belong to.

| | |
|---|---|
| **Stack** | TypeScript, Svelte 5, Vite, Vitest, Playwright, Vercel |
| **APIs** | Brickognize, Rebrickable, BrickLink |
| **Repository** | [ParamPate/sk-brickrescue](https://github.com/ParamPate/sk-brickrescue) |

- Finds and crops individual pieces in the browser, adapting segmentation to light or dark tables, then identifies each crop through Brickognize.
- Ranks sets against full Rebrickable inventories, weighting rare parts and treating mold variants and prints as the same part.
- Verifies a pile against one set live (missing, extra, substitutes) and exports CSV, Excel, and BrickLink wanted lists.

</details>

<details>
<summary><b>🏓 RefAI</b> · Python / OpenCV / Kalman Filter / FastAPI / React</summary>
<br/>

An automated ping-pong referee that tracks the ball, detects bounces, and scores rallies in real time.

| | |
|---|---|
| **Stack** | Python, OpenCV, NumPy, Kalman filter, FastAPI, React |
| **Performance** | 90% bounce-detection accuracy at 7 fps |
| **Repository** | [Backend](https://github.com/ParamPate/AI-referee) · [Frontend](https://github.com/ParamPate/RefAI_FrontEnd) |

- Tracks the ball with HSV color detection and Kalman filtering, and detects bounces from vertical velocity reversal.
- Streams live game state from a FastAPI backend to a React interface.

</details>

<details>
<summary><b>🏀 NBA Playoff AI</b> · Python / scikit-learn / FastAPI / React / Supabase</summary>
<br/>

A match analysis system for comparing teams and testing what-if playoff scenarios.

| | |
|---|---|
| **Stack** | Python, scikit-learn, pandas, NumPy, FastAPI, React, Supabase |
| **Performance** | 78% holdout accuracy on 40 seasons of NBA data |
| **Repository** | [ParamPate/NBA-Playoff-AI-Match-Analysis-System](https://github.com/ParamPate/NBA-Playoff-AI-Match-Analysis-System) |

- Trained a Random Forest on 40 seasons of NBA metrics and derived matchup estimates from championship probabilities.
- Built a dashboard for comparing teams and running what-if scenarios.

</details>

<details>
<summary><b>✋ H.A.N.D.S.</b> · Python / PyTorch / YOLOv8 / MediaPipe · HackHive</summary>
<br/>

Haptic Assisted Navigation & Detection System: an accessibility prototype that guides visually impaired users to braille signage.

| | |
|---|---|
| **Stack** | Python, PyTorch, YOLOv8, MediaPipe, OpenCV, NumPy |
| **Performance** | 90% braille detection accuracy at 7 fps |
| **Repository** | [ParamPate/H.A.N.D.S](https://github.com/ParamPate/H.A.N.D.S) |

- Detects braille signs and tracks hand landmarks from a webcam feed.
- Gives spoken directions that guide the user's finger toward the sign.

</details>

<details>
<summary><b>🏛️ TAAM Artifact Management System</b> · Java / Android / Firebase</summary>
<br/>

An Android artifact management app for the Toronto Asian Art Museum.

| | |
|---|---|
| **Stack** | Java, Android, XML layouts, Firebase Realtime Database, cloud image storage |
| **Impact** | The museum asked to use the system |
| **Repository** | [ParamPate/TAAM-Artifact-Management-System](https://github.com/ParamPate/TAAM-Artifact-Management-System) |

- Built with a team to manage and view artifacts from the TAAM collection, with Firebase-backed records and cloud image storage.

</details>

---

### 💼 Experience

<details>
<summary><b>Europ Assistance (Redion)</b> · AI Engineer (Co-op)</summary>

`Sept 2026 – Present` · Placement through Apr 2027

- Built a Python RAG market intelligence system that retrieves and summarizes relevant data, reaching 90% accuracy across 100 questions.
- Engineered Python AI pipelines to optimize data workflows and eliminate manual processing.
- Integrated emerging LLMs into enterprise architecture and built SQL tracking for deployed AI performance and business impact.
- Designed secure, human-in-the-loop AI workflows for cross-functional teams.

`Python` `SQL` `RAG` `AI Orchestration`

</details>

<br/>

<details>
<summary><b>SK Brickhouse</b> · Software Developer (Contract)</summary>

`Oct 2026 – Present`

- Built a Windows desktop app (Python, Tkinter) that compares scanned LEGO parts with official Rebrickable set inventories, flags missing and surplus pieces, and exports BrickLink wanted lists.
- Built SK Brickhouse, a TypeScript/Svelte web app that segments loose pieces from photos in the browser, identifies them through Brickognize, and ranks the sets they belong to.
- Added live set verification with mold-variant substitutes, plus CSV and Excel exports that feed the desktop verification workflow.
- Deployed on Vercel with same-origin API proxies, and covered the app with Vitest unit tests and Playwright tests.

`Python` `Tkinter` `TypeScript` `Svelte` `Vite` `Vercel`

</details>

<br/>

<details>
<summary><b>University of Toronto Formula Racing (Driverless)</b> · Machine Learning Engineer</summary>

`July 2026 – Present` · Toronto, ON

- Engineered a real-time perception pipeline using a custom YOLO network to process camera feeds for autonomous racecar navigation.
- Built cone detection and classification by colour and size to map track boundaries.
- Optimized inference to stream localized bounding boxes and confidence scores to downstream systems in real time.

`Python` `YOLO` `Computer Vision`

</details>

<br/>

<details>
<summary><b>AMACSS · University of Toronto</b> · Software Engineer</summary>

`Sept 2025 – Present` · Toronto, ON

- Engineered a modular React front end for AMACSS web tools.
- Implemented internal software to automate event update pipelines.
- Improved client-side rendering and built scalable UI components.

`React` `JavaScript` `HTML/CSS`

</details>

<br/>

<details>
<summary><b>Flyrank</b> · Software Engineer</summary>

`June 2025 – Aug 2025`

- Built automated data pipelines and AI workflow delegation architectures.

`Python` `Data Pipelines` `AI Workflows`

</details>

<br/>

---

<div align="center">

*"Build systems that see and think."*

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:0EA5E9,100:0369A1&height=120&section=footer)

</div>
