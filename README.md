# PX4 Simulation Software Test Assessment

Welcome! This repository serves as the practical evaluation for candidate software testing on **PX4 SITL with Gazebo**. 

Your goal is to execute a basic software flight test in simulation, document your steps, and submit a video demonstrating your successful test run.

---

## Task Overview

You need to set up a PX4 Software-In-The-Loop (SITL) simulation with Gazebo, perform a basic automated flight test (e.g., Takeoff $
ightarrow$ Hover $
ightarrow$ Land or Offboard mode sequence), and record your screen.

### Candidate Requirements:
1. **DO NOT** commit directly to the `main` branch.
2. Create a **new branch** named `candidate/<your-github-username>`.
3. Add a single file to your branch named `INSTRUCTIONS.md` containing:
   * The exact terminal commands you ran to set up and execute the test.
   * A link to a **demo video** (Google Drive, YouTube, Loom, etc.) showing the simulation in action.
4. Open a **Pull Request (PR)** against the `main` branch once finished.

---

## Required Submission Structure

Your branch submission should look like this:

```text
.
├── README.md
└── INSTRUCTIONS.md   <-- Add this file in your branch
```

---

## Format for `INSTRUCTIONS.md`

Your `INSTRUCTIONS.md` file must follow this format:

```markdown
# Candidate Test Submission

**Candidate Name:** Your Name  
**Demo Video Link:** [Click here to watch the demo video](https://youtu.be/8UNI8khIg1E)

---

## Setup & Execution Commands

### 1. Environment Setup
```bash
# Add commands used to set up PX4 / Gazebo environment
```

### 2. Simulation Launch
```bash
# Add command used to launch SITL simulation
```

### 3. Flight Test Execution
```bash
# Add commands or script execution used for testing (e.g. commander takeoff / MAVSDK script)
```

---

## Test Results
Briefly summarize the outcome of your test run (e.g., "Drone successfully took off to 2.5m, hovered for 10 seconds, and landed automatically").
```

---

## Evaluation Criteria

* **Clarity & Reproducibility:** Instructions should be easy to follow and run without missing dependencies.
* **Video Verification:** Clear video evidence of PX4 and Gazebo running together and executing the flight commands.
* **Git Hygiene:** Clean branch naming and pull request submission without modifying `README.md`.

Good luck!
