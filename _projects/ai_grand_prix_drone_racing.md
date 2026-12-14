---
layout: page
title: "AI Grand Prix: Autonomous FPV Drone Racing"
description: "<strong>Top-5 AI Grand Prix finish.</strong> We built and open-sourced <strong>Sulimo</strong>, an autonomy stack that races a real quadcopter with only a <strong>monocular camera and IMU</strong>: learned gate perception, an <strong>error-state Kalman filter</strong>, and <strong>SE(3) geometric control</strong>."
img: assets/img/proj_sulimo_race.jpg
hover_video: assets/video/sulimo_race_preview.mp4
importance: 1
category: research
---

<div class="row mb-4">
  <div class="col-sm-12">
    <video width="100%" controls autoplay muted loop playsinline poster="{{ 'assets/img/proj_sulimo_race.jpg' | relative_url }}" style="border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.2);">
      <source src="{{ '/assets/video/sulimo_race.mp4' | relative_url }}" type="video/mp4">
    </video>
    <p style="color: var(--global-theme-color); font-weight: bold; margin-top: 6px;">Simulation vs. real flight — the autonomy stack flying a two-lap AI Grand Prix race course on the real drone, side by side with the same run in simulation.</p>
  </div>
</div>

---

## Overview

**Our team, AI of Sauron, finished in the top 5 of the 2026 AI Grand Prix autonomous drone racing competition, after reaching the finals as one of the top 4 of 15 semifinal teams.**

We designed and built the full autonomy stack ourselves, then open-sourced it as **[Sulimo (AIofSauron/sulimo on GitHub)](https://github.com/AIofSauron/sulimo)**.

**Sulimo**, the stack we developed, flies a racing quadcopter autonomously from takeoff, through a multi-gate course, and back to landing using only a **monocular camera, an onboard IMU, and a gate map**, with no external motion capture. At the Finals it recorded an official two-lap race of **23.92 s (11.90 s per lap)**, with all perception, estimation, and control running onboard a Jetson Orin NX.

<div class="row mt-3 mb-3">
  <div class="col-sm-4 text-center">
    <div class="card p-3" style="border-left: 4px solid var(--global-theme-color);">
      <h2 style="color: var(--global-theme-color); font-size: 2.5rem; margin: 0;">Top 5</h2>
      <p class="mb-0"><strong>2026 AI Grand Prix Finals</strong></p>
    </div>
  </div>
  <div class="col-sm-4 text-center">
    <div class="card p-3" style="border-left: 4px solid var(--global-theme-color);">
      <h2 style="color: var(--global-theme-color); font-size: 2.5rem; margin: 0;">11.90 s</h2>
      <p class="mb-0"><strong>Per lap in the official two-lap race</strong></p>
    </div>
  </div>
  <div class="col-sm-4 text-center">
    <div class="card p-3" style="border-left: 4px solid var(--global-theme-color);">
      <h2 style="color: var(--global-theme-color); font-size: 2.5rem; margin: 0;">Camera + IMU</h2>
      <p class="mb-0"><strong>No external motion capture</strong></p>
    </div>
  </div>
</div>

---

## Perception

- **Learned gate detection:** A TensorRT gate-corner network finds gate corners in the onboard camera image at 30+ fps on the Jetson Orin NX.
- **Close-range coverage:** A quantization-aware-trained (INT8) gate segment classifier keeps producing measurements when a gate is so close that it runs out of frame.
- **CPU fallback:** A classical C++ detector runs the same pipeline without a GPU, for simulation and testing.

## State Estimation

- **Error-state Kalman filter:** A 15-state ESKF fuses high-rate IMU data with gate measurements matched against the course map.
- **Vision-only position fixes:** Gate detections are the drone's only absolute position reference, so the filter carries the estimate through the gaps between gates on the IMU alone.

## Trajectory and Control

- **Minimum-snap trajectories:** The racing line is generated offline as a minimum-snap trajectory, with heading planned around the camera's tilt so the next gate stays in view.
- **Geometric control:** An SE(3) tracking controller with a tilt-prioritized SO(3) attitude loop commands body rates directly, avoiding the gimbal-lock problems of Euler-angle controllers at racing bank angles.
- **Flight sequencing:** A sequencer takes the drone through preflight, takeoff, the course, and landing, with a human pilot always holding arm/disarm and override switches.

## Course Mapping

- **Gate SLAM:** The course map is built by carrying the drone through the course by hand; a SLAM pipeline turns that walk into a verified gate map and trajectory package.

## Simulation to Real Flight

- **Lockstep simulation:** The full flight stack runs closed-loop in Gazebo with the real Betaflight firmware in lockstep, on a first-principles quadcopter model.
- **Sim-to-real parity:** The same code flies the simulator and the real drone, as the side-by-side video above shows.
- **Virtual qualifier:** The first version of the stack raced in the AI Grand Prix simulator on an unmapped course, using one-shot gate detection and an extended Kalman filter (EKF) to locate gates on the fly.

---

## How It Fits Together

1. **Map** — walk the course once to build the gate map and racing trajectory.
2. **See** — the onboard network detects gates in each camera frame.
3. **Estimate** — the ESKF fuses detections with the IMU into a full state estimate.
4. **Track** — the geometric controller flies the minimum-snap trajectory at racing speed.

---

## Tools

`ROS 2 Humble` · `C++17` · `Python` · `TensorRT` · `Jetson Orin NX` · `Betaflight` · `Gazebo` · `Error-State Kalman Filter (ESKF)` · `SE(3) Geometric Control` · `Gate SLAM`

_Autonomous drone racing — 2026 AI Grand Prix_
