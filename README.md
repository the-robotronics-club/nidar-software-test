# PX4 SITL + Gazebo — Practical Test Assessment

<p align="center">
  <img src="https://img.shields.io/badge/PX4-SITL-blue?style=flat-square" alt="PX4 SITL"/>
  <img src="https://img.shields.io/badge/Simulator-Gazebo-orange?style=flat-square" alt="Gazebo"/>
  <img src="https://img.shields.io/badge/Status-Open%20for%20Submissions-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/github/issues-pr/the-robotronics-club/nidar-software-test?style=flat-square" alt="Open PRs"/>
</p>

<p align="center">
  A practical evaluation repo for candidates testing autonomous flight software in simulation.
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

---

## Demo
Here's a reference run showing PX4 SITL + Gazebo executing a full takeoff → hover → land sequence, as an example of what your submission video should demonstrate:

[![PX4 SITL + Gazebo Demo](https://img.youtube.com/vi/8UNI8khIg1E/0.jpg)](https://youtu.be/8UNI8khIg1E)

▶ **[Watch on YouTube](https://youtu.be/8UNI8khIg1E)**

Your own submission video should follow the same idea — both the Gazebo simulation and flight controller output visibly running and executing the test.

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
<details>
<summary><strong>Click to expand full requirements</strong></summary>

1. Do **not** commit directly to `main`.
2. Create a branch: `candidate/<your-github-username>`.
3. Add `INSTRUCTIONS.md` with setup commands + demo video link.
4. Open a PR into `main`.
5. Leave `README.md` and other existing files untouched.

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

<p align="center">Good luck, and happy flying.</p>
