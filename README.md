<h1 align="center">PX4 SITL + Gazebo — Practical Test Assessment</h1>

<p align="center">
  <img src="https://img.shields.io/badge/PX4-SITL-blue?style=for-the-badge&logo=airplayvideo&logoColor=white" alt="PX4 SITL"/>
  <img src="https://img.shields.io/badge/Simulator-Gazebo-orange?style=for-the-badge&logo=gazebo&logoColor=white" alt="Gazebo"/>
  <img src="https://img.shields.io/badge/Status-Open%20for%20Submissions-brightgreen?style=for-the-badge" alt="Status"/>
</p>

<p align="center">
  <img src="https://img.shields.io/github/issues-pr/the-robotronics-club/nidar-software-test?style=flat-square&color=informational" alt="Open PRs"/>
  <img src="https://img.shields.io/github/last-commit/the-robotronics-club/nidar-software-test?style=flat-square" alt="Last Commit"/>
  <img src="https://img.shields.io/github/contributors/the-robotronics-club/nidar-software-test?style=flat-square" alt="Contributors"/>
  <img src="https://img.shields.io/github/stars/the-robotronics-club/nidar-software-test?style=flat-square" alt="Stars"/>
</p>

<p align="center">
 A practical evaluation repo for candidates testing autonomous flight software in simulation.<br/>
  <sub>Fork it. Fly it. Prove it.</sub>
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick%20Start-blue?style=flat-square"/></a>
  <a href="#demo"><img src="https://img.shields.io/badge/Watch%20Demo-red?style=flat-square"/></a>
  <a href="#candidate-requirements"><img src="https://img.shields.io/badge/Requirements-yellow?style=flat-square"/></a>
  <a href="#faq"><img src="https://img.shields.io/badge/FAQ-lightgrey?style=flat-square"/></a>
</p>

---

## Table of Contents
- [Overview](#overview)
- [Demo](#demo)
- [Quick Start](#quick-start)
- [Requirements](#candidate-requirements)
- [Submission Structure](#expected-branch-structure)
- [Evaluation Criteria](#evaluation-criteria)
- [FAQ](#faq)

---

## Overview
This repo is the hands-on portion of our software testing evaluation. You'll spin up **PX4 SITL** paired with **Gazebo**, run a basic automated flight sequence, and submit proof of a working test run via pull request.

**Toolchain candidates typically use:**

<p align="left">
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"/>
  <img src="https://img.shields.io/badge/MAVSDK-00599C?style=flat-square" alt="MAVSDK"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/QGroundControl-4285F4?style=flat-square" alt="QGroundControl"/>
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu"/>
</p>

> **New here?** Jump to [Quick Start](#quick-start) to get flying in minutes, or watch the [demo](#demo) first to see what a passing run looks like.

---

## Demo

<p align="center">
  <a href="https://youtu.be/llQ6FosUVVo">
    <img src="https://img.youtube.com/vi/llQ6FosUVVo/maxresdefault.jpg" width="640" alt="PX4 SITL + Gazebo Demo"/>
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/8UNI8khIg1E"><img src="https://img.shields.io/badge/Watch%20on%20YouTube-red?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube"/></a>
</p>

Reference run of PX4 SITL + Gazebo executing a full **Takeoff → Hover → Land** sequence — exactly the kind of proof your own submission video should capture.

| What to show | Why it matters |
|---|---|
| Gazebo viewport, visibly simulating | Confirms the sim is actually running, not just the console |
| Flight controller / telemetry output | Confirms PX4 is receiving and executing commands |
| Full sequence start to finish | No cuts — reviewers should see it end-to-end |

> Your video doesn't need to match this one's toolchain — MAVSDK, ROS 2, or QGC scripting are all fine, as noted in the [FAQ](#faq).

---

## Quick Start
```bash
# 1. Fork & clone this repo
git clone https://github.com/the-robotronics-club/nidar-software-test
cd nidar-software-test

# 2. Create your candidate branch
git checkout -b candidate/<your-github-username>

# 3. Set up PX4 + Gazebo (see ASSESSMENT.md for full instructions)
# 4. Run your flight test
# 5. Add INSTRUCTIONS.md and open a PR
```

---

## Candidate Requirements
<details open>
<summary><strong>Click to expand/collapse full requirements</strong></summary>

- [ ] Do **not** commit directly to `main`
- [ ] Create a branch: `candidate/<your-github-username>`
- [ ] Add `INSTRUCTIONS.md` with setup commands + demo video link
- [ ] Open a PR into `main`
- [ ] Leave `README.md` and other existing files untouched

</details>

---

## Expected Branch Structure
```text
.
├── README.md
└── INSTRUCTIONS.md   ← added in your branch
```

---

## Evaluation Criteria
| Criteria | Weight | What we look for |
|---|:---:|---|
| Reproducibility | High | Commands run cleanly, no missing steps |
| Video Verification | High | PX4 + Gazebo visibly running and executing the test |
| Git Hygiene | Medium | Correct branch name, focused PR, no stray edits |
| Clarity | Medium | Well-organized, easy to follow instructions |

---

## FAQ
<details>
<summary><strong>Which flight modes are acceptable?</strong></summary>
Takeoff → Hover → Land, or an Offboard mode sequence, are both fine.
</details>

<details>
<summary><strong>Where should I host my demo video?</strong></summary>
Any public link works — Google Drive, YouTube (unlisted is fine), or Loom.
</details>

<details>
<summary><strong>Can I use MAVSDK, ROS 2, or the QGroundControl shell?</strong></summary>
Yes — use whichever toolchain you're comfortable with, as long as it's documented in <code>INSTRUCTIONS.md</code>.
</details>

---

<p align="center">
  <strong>Good luck, and happy flying.</strong><br/>
  <sub>Questions? Open an issue — we're happy to help.</sub>
</p>

<p align="center">
  <a href="https://github.com/the-robotronics-club/nidar-software-test/fork"><img src="https://img.shields.io/badge/Fork%20this%20repo-blueviolet?style=flat-square"/></a>
  <a href="https://github.com/the-robotronics-club/nidar-software-test/issues"><img src="https://img.shields.io/badge/Ask%20a%20question-teal?style=flat-square"/></a>
</p>
