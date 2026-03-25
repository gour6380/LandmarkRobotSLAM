# LandmarkRobotSLAM

> 2D Graph SLAM project that estimates robot trajectories and landmark positions from noisy motion and sensor data in a simulated grid world.

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](#)
[![Environment](https://img.shields.io/badge/Workflow-Jupyter%20Notebook-orange.svg)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)

## Overview

This project implements Simultaneous Localization and Mapping (SLAM) for a robot moving through a 2D grid world. Using only noisy motion updates and landmark sensor measurements, the system estimates the robot's full trajectory and reconstructs the map of landmark positions over time.

The work comes from the Udacity Computer Vision Nanodegree project on landmark detection and robot tracking. The repository includes the exploratory notebooks, the completed `sense` function in `robot_class.py`, and a Graph SLAM implementation in Notebook 3 that builds and solves a global constraint system over robot poses and landmarks.

## Key Features

### Core Capabilities
- **Noisy landmark sensing**: `robot_class.py` returns visible landmarks as `[landmark_index, dx, dy]` measurements with configurable measurement range and noise.
- **Constraint initialization**: Notebook 3 initializes an interlaced 2D `omega` matrix and `xi` vector for all robot poses and landmarks.
- **Graph SLAM estimation**: The SLAM pipeline updates motion and measurement constraints using inverse-noise weighting and solves for `mu = inv(omega) * xi`.

### Validation
- **Executed sample run**: The notebook includes a completed SLAM run on a 100x100 world with 5 landmarks and 20 time steps.
- **Provided test cases**: Both built-in SLAM test cases were executed and produced pose and landmark estimates close to the notebook's reference outputs.

## Problem Statement

A robot operating in an unknown environment needs to estimate where it is while also building a map of landmarks around it. This is difficult because both robot motion and sensing are noisy, and the robot only observes partial information at each time step.

In this project, the goal is to recover robot poses and landmark locations in a simulated 2D world using Graph SLAM constraints rather than direct access to the ground-truth map.

## Objectives

- Implement the robot `sense` function with measurement noise and visibility limits.
- Build the `omega` and `xi` constraint structures for a 2D Graph SLAM formulation.
- Estimate the robot trajectory and landmark positions from noisy motion and measurement data.
- Validate the implementation against the provided SLAM test cases.

## Results

The executed Notebook 3 sample run uses:

| Item | Value |
|------|-------|
| World size | `100.0 x 100.0` |
| Time steps | `20` |
| Landmarks | `5` |
| Motion noise | `2.0` |
| Measurement noise | `2.0` |

Observed notebook outputs from the executed sample run:

- True landmarks printed by `make_data`: `[[63, 74], [100, 22], [43, 80], [63, 34], [54, 19]]`
- True final robot pose: `[48.13015, 13.25846]`
- Estimated final robot pose from SLAM: `[46.487, 12.347]`
- Approximate final-pose error for that run: `1.88` units

The two provided test cells in Notebook 3 were also executed and produced estimated pose and landmark lists close to the notebook's expected outputs, which supports the correctness of the implementation.

## Demo / Outputs

- Interactive notebook walkthrough: `1. Robot Moving and Sensing.ipynb`
- Main SLAM implementation and validation: `3. Landmark Detection and Tracking.ipynb`
- Exported notebook artifacts: `1. Robot Moving and Sensing.html`, `3. Landmark Detection and Tracking.html`
- Visualization assets: `images/`

## Tech Stack

**Languages & Tools**
- Python
- Jupyter Notebook
- Git and GitHub

**Libraries**
- NumPy
- pandas
- matplotlib
- seaborn
- SciPy
- Pillow

## Project Structure

```text
LandmarkRobotSLAM/
├── README.md
├── requirements.txt
├── helpers.py
├── robot_class.py
├── 1. Robot Moving and Sensing.ipynb
├── 1. Robot Moving and Sensing.html
├── 2. Omega and Xi, Constraints.ipynb
├── 3. Landmark Detection and Tracking.ipynb
├── 3. Landmark Detection and Tracking.html
├── 4. Zip Your Project Files and Submit.ipynb
├── filelist.txt
└── images/
```

## File Guide

| File / Folder | Purpose |
|---------------|---------|
| `robot_class.py` | Robot model with noisy motion and completed landmark sensing |
| `helpers.py` | Visualization utilities and random world/data generation |
| `1. Robot Moving and Sensing.ipynb` | Explains robot motion, landmarks, and the sensing task |
| `2. Omega and Xi, Constraints.ipynb` | Introduces the matrix formulation behind Graph SLAM |
| `3. Landmark Detection and Tracking.ipynb` | Main project notebook with Graph SLAM implementation and tests |
| `4. Zip Your Project Files and Submit.ipynb` | Submission packaging instructions from the course project |
| `images/` | Diagrams and visualization assets used in the notebooks |

## Dataset

This project does not rely on an external dataset. Instead, it generates simulated worlds and motion/measurement sequences using `make_data` in `helpers.py`.

## Methodology

1. Generate a square world with random landmark locations.
2. Simulate robot sensing and motion over `N` time steps with configurable noise.
3. Initialize a global constraint matrix `omega` and vector `xi` for all robot poses and landmarks.
4. Add measurement constraints between robot poses and observed landmarks.
5. Add motion constraints between consecutive robot poses.
6. Solve the linear system to recover the full state vector `mu`.

## Architecture / Pipeline

```text
Simulated World -> Noisy Measurements + Motion -> Graph Constraints (omega, xi) -> Linear Solve -> Robot Poses + Landmark Map
```

## Setup

### Prerequisites
- Python 3
- Jupyter Notebook

### Installation

```bash
git clone https://github.com/gour6380/LandmarkRobotSLAM.git
cd LandmarkRobotSLAM
pip3 install -r requirements.txt
```

## How to Run

### 1. Launch Jupyter

```bash
jupyter notebook
```

### 2. Review the notebooks in order

1. `1. Robot Moving and Sensing.ipynb`
2. `2. Omega and Xi, Constraints.ipynb`
3. `3. Landmark Detection and Tracking.ipynb`

### 3. Recreate the main workflow

- Use Notebook 1 to inspect robot motion and sensing behavior.
- Use Notebook 2 to understand how `omega`, `xi`, and `mu` are formed.
- Use Notebook 3 to generate a world, run Graph SLAM, visualize landmarks, and compare against the provided tests.

## Expected Outputs

- A list of estimated robot poses over time
- A list of estimated landmark positions
- A visualization of the final robot pose and landmark map
- Notebook outputs for the two provided validation cases

## Limitations

- The project uses a simulated 2D world rather than real robot sensor data.
- The main implementation lives in notebooks, so the workflow is notebook-centric rather than packaged as a standalone Python module.
- Output quality depends on the noise settings and the randomly generated world configuration.

## Repository

- GitHub: [gour6380/LandmarkRobotSLAM](https://github.com/gour6380/LandmarkRobotSLAM)

## License

The original project materials reference MIT licensing, but this repository does not currently include a standalone `LICENSE` file.
