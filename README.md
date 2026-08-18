# 🚚 AZUL — Vehicle Routing Optimization System

A desktop application that solves the **Vehicle Routing Problem (VRP)** using **Ant Colony Optimization (ACO)**, with a branded Tkinter GUI for configuring the solver, running optimizations, visualizing routes, and exporting results.

---

## 📊 Project Overview

AZUL takes a depot, a set of customer locations with delivery demands, a distance matrix, and a fleet of capacity-limited vehicles, and finds efficient delivery routes using an Ant Colony Optimization metaheuristic. Results are shown as a text summary, an interactive route map, and a convergence plot, and can be exported to CSV.

The app can either load real order/distance data from CSV files, or fall back to randomly generated sample data — making it easy to demo without a real dataset on hand.

---

## ✨ Features

- **Ant Colony Optimization (ACO) solver** for the Capacitated VRP — pheromone-guided route construction with configurable ants, iterations, and pheromone decay
- **Branded Tkinter GUI** ("AZUL") with a parameters panel and a tabbed results area
- **Two data sources**: load and preprocess real distance/order CSVs, or auto-generate random sample data if none is provided
- **Route visualization** — depot, customers, and each vehicle's route plotted in distinct colors on a Matplotlib canvas embedded in the GUI
- **Convergence plot** — tracks the best distance found over optimization iterations
- **CSV export** of the final routes (vehicle, from/to node, distance, and demand per leg)
- **Adjustable parameters** directly from the UI: number of customers, number of vehicles, vehicle capacity, iterations, and number of ants
- **Detailed console statistics** — per-vehicle distance, capacity utilization, and any unserved customers

---

## 🧠 How It Works

1. **Data loading** — `load_and_preprocess_data()` reads a distance CSV (source/destination/distance) and an orders CSV (destination/weight), builds a symmetric distance matrix, and aggregates demand per city. If loading fails, `generate_sample_data()` creates a random depot + customer layout instead.
2. **Solver initialization** — `VRPSolver` sets up a pheromone matrix and a heuristic matrix (inverse distance) for all node pairs.
3. **Solution construction** — for each "ant," the solver builds one route per vehicle by probabilistically choosing the next customer based on pheromone strength (`alpha`) and heuristic desirability (`beta`), respecting vehicle capacity.
4. **Pheromone update** — after each iteration, pheromone trails evaporate and are reinforced along the best route found, guiding future ants toward better solutions.
5. **Convergence tracking** — the best distance found after each iteration is recorded for the convergence plot.
6. **Visualization & export** — the GUI plots the final routes and convergence curve, and can export the route breakdown to CSV.

---

## ⚙️ Requirements

```bash
pip install numpy pandas matplotlib pillow
```

`tkinter` ships with most standard Python installations (on Linux you may need `sudo apt install python3-tk`).

- Python 3.8+

---

## 🚀 Usage

Run the notebook/script and the AZUL window will open:

```bash
jupyter nbconvert --to script FinalSmart.ipynb --stdout | python3
# or, if converted to a .py file:
python azul_app.py
```

1. **(Optional) Browse** to a folder containing your distance/order CSVs, or leave it blank to use auto-generated sample data.
2. Set **Number of Customers**, **Number of Vehicles**, **Vehicle Capacity**, **Iterations**, and **Number of Ants**.
3. Click **Run Optimization** — progress and final stats print in the *Optimization Results* tab.
4. Click **View Routes** to see the route map, or **Show Convergence** to see how the algorithm improved over iterations.
5. Click **Export Results** to save the route breakdown as a CSV file.

---

## ⚠️ Before You Put This on GitHub

A couple of things to fix so the project runs cleanly for anyone who clones it:

1. **Hardcoded absolute file paths.** `load_and_preprocess_data()` currently points at a machine-specific path:
   ```python
   distance_path = os.path.join(data_path, 'D:/University/Smart Systems and Computation Intelligence/Projects/datasets/distance.csv')
   ```
   Because the second argument is an absolute path, `os.path.join` actually **discards `data_path` entirely** — the "Browse" button in the GUI has no effect on where the file is read from. Replace this with a relative filename (e.g., `os.path.join(data_path, 'distance.csv')`) so the Browse button works and the app runs on any machine.
2. **Optional logo file.** The GUI tries to load `azul_logo.png` and silently falls back to a text logo if it's missing — that's fine, but if you want the branded look, include the logo file in the repo (or remove the reference if you don't have one to share).
3. **No sample datasets included.** If you want people to try the "real data" path instead of only the auto-generated sample data, include a small example `distance.csv` / `order_large.csv` in a `data/` folder.

---

## 📁 Suggested Repository Structure

```
├── azul_app.py           # Main application (VRPSolver + AZULApp GUI)
├── data/                 # Example distance.csv / order_large.csv (optional)
├── azul_logo.png         # Optional branding logo
├── requirements.txt      # numpy, pandas, matplotlib, pillow
└── README.md             # This file
```

---

## 📌 Definitions

- **VRP (Vehicle Routing Problem)** — the problem of finding optimal routes for a fleet of vehicles delivering to a set of customers from a central depot
- **ACO (Ant Colony Optimization)** — a metaheuristic inspired by ant foraging behavior, where artificial "ants" build solutions guided by pheromone trails and heuristic information
- **Pheromone (τ)** — a value on each edge that increases when it's part of good solutions, biasing future route construction toward it
- **Heuristic (η)** — problem-specific desirability of an edge, here the inverse of distance (closer nodes are more attractive)
- **Alpha (α) / Beta (β)** — weights controlling how much pheromone vs. heuristic information influences node selection
- **Evaporation rate** — the fraction of pheromone that decays each iteration, preventing premature convergence
