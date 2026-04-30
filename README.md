# Real-Time Scheduling Simulator (RM & EDF)

A web-based **Real-Time Scheduling Simulator** that demonstrates and compares two important real-time operating system scheduling algorithms:

- **Rate Monotonic Scheduling (RMS / RM)**
- **Earliest Deadline First (EDF)**

This project is designed to help users understand how real-time tasks are scheduled, how CPU utilization is calculated, how preemption works, and how missed deadlines are detected through interactive simulation and visual charts.

---

## Project Overview

The **Real-Time Scheduling Simulator using RM and EDF Algorithms** was developed as part of an Operating Systems coursework project. It simulates scheduling techniques used in real-time systems where tasks must complete execution within strict deadlines.

The simulator allows users to input tasks with execution time, period, and deadline values, then runs the selected scheduling algorithm to analyze:

- Scheduling efficiency
- CPU utilization
- Deadline handling
- Preemption behavior
- Execution timeline

---

## Problem Statement

To develop a simulator that demonstrates and compares real-time scheduling algorithms **RM** and **EDF**, while analyzing task execution, deadlines, CPU utilization, and scheduling behavior.

---

## Features

- Simulates **Rate Monotonic Scheduling (RMS)**
- Simulates **Earliest Deadline First (EDF)**
- Allows users to add, edit, and remove tasks/processes
- Calculates CPU utilization
- Checks schedulability conditions
- Detects preemptions
- Detects missed deadlines
- Calculates hyperperiod using LCM
- Displays Gantt chart visualization
- Provides event logs during simulation
- Compares RM and EDF algorithm performance
- Shows visual metrics such as CPU utilization, deadline misses, and preemptions

---

## Technology Stack

### Programming Language

- HTML
- CSS
- JavaScript

### Libraries / Frameworks

- ReactJS
- Babel
- Matplotlib concept used in report for visualization reference

### Tools Used

- VS Code
- GitHub
- Web Browser

---

## Scheduling Algorithms Used

### 1. Rate Monotonic Scheduling (RMS)

Rate Monotonic Scheduling is a **static priority scheduling algorithm**. In RMS, tasks with shorter periods are assigned higher priority.

#### RMS Priority Rule

```text
Shorter Period = Higher Priority
```

#### RMS Schedulability Condition

```text
U <= n(2^(1/n) - 1)
```

Where:

- `U` = Total CPU utilization
- `n` = Number of tasks

RMS is simple and predictable, but it may not fully utilize 100% of CPU capacity.

---

### 2. Earliest Deadline First (EDF)

Earliest Deadline First is a **dynamic priority scheduling algorithm**. In EDF, the task with the earliest absolute deadline gets the highest priority.

#### EDF Priority Rule

```text
Earliest Deadline = Highest Priority
```

#### EDF Schedulability Condition

```text
U <= 1.0
```

EDF can theoretically achieve full CPU utilization on a uniprocessor system, but its priorities must be recalculated dynamically.

---

## Important Formulas

### CPU Utilization

```text
U = Σ(Ci / Ti)
```

Where:

- `Ci` = Execution time of task i
- `Ti` = Period of task i

### Hyperperiod

```text
Hyperperiod = LCM(T1, T2, T3, ..., Tn)
```

### Absolute Deadline

```text
Absolute Deadline = Release Time + Relative Deadline
```

---

## Module-Wise Breakdown

### 1. Task Module

Defines each task with the following parameters:

- Task name / label
- Execution time
- Period
- Deadline

### 2. Schedulability Module

Checks whether the given task set is schedulable using:

- RMS utilization bound
- EDF utilization condition

### 3. Simulation Module

Runs the scheduling logic and handles:

- Task release
- Task execution
- Preemption
- Deadline checking
- Idle CPU state

### 4. Output Module

Displays the result of simulation, including:

- Execution logs
- CPU utilization
- Deadline misses
- Preemptions
- Total ticks

### 5. Visualization Module

Generates visual output such as:

- Gantt chart
- Utilization charts
- Deadline miss comparison
- Algorithm comparison view

### 6. Controller Module

Controls the complete simulation workflow from task input to final output generation.

---

## Project Flow

```text
Start
  ↓
Input Tasks
  ↓
Compute CPU Utilization
  ↓
Check Schedulability
  ↓
Run Simulation
  ↓
Select Task Based on Priority
  ↓
Execute Task
  ↓
Check Deadlines
  ↓
Generate Output
  ↓
End
```

---

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/jesik012/Real-Time-Scheduling-Simulator.git
```

### Step 2: Open the Project Folder

```bash
cd Real-Time-Scheduling-Simulator
```

### Step 3: Open in VS Code

```bash
code .
```

### Step 4: Run the Project

Open the main HTML file in your browser.

If you are using VS Code, you can also use the **Live Server** extension:

1. Install Live Server extension
2. Right-click on the HTML file
3. Click **Open with Live Server**

---

## Sample Default Tasks

| Task | Execution Time (C) | Period (T) | Deadline (D) |
|---|---:|---:|---:|
| T1 | 1 | 4 | 4 |
| T2 | 2 | 6 | 6 |
| T3 | 2 | 10 | 10 |

---

## Screens / Sections

The simulator includes the following major sections:

- **Simulate Tab**: Run RMS or EDF simulation
- **Compare Algorithms Tab**: Compare RMS and EDF performance
- **Theory Tab**: Learn important scheduling concepts and formulas
- **Gantt Chart Area**: View task execution timeline
- **Event Log**: Track releases, completions, preemptions, and missed deadlines

---

## Repository

```text
Repository Name: Real-Time Scheduling Simulator
GitHub Link: https://github.com/jesik012/Real-Time-Scheduling-Simulator
```

---

## Future Scope

- Add a graphical user interface with more customization
- Include more scheduling algorithms such as Round Robin and Priority Scheduling
- Improve visualization and animation
- Add export option for simulation results
- Deploy the project as a web-based tool
- Add backend support for saving task sets and simulation history

---

## References

- Operating Systems textbooks
- Python documentation
- Matplotlib documentation
- Online tutorials and resources

---

## Conclusion

This project successfully demonstrates real-time scheduling algorithms used in operating systems. It helps users compare RMS and EDF based on CPU utilization, preemption handling, deadline management, and execution timeline visualization.

The simulator is useful for students, beginners, and anyone learning real-time operating system scheduling concepts.
