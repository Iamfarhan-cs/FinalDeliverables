# Task Scheduling in Cloud Computing

A cloud task scheduling simulation platform built for a Final Year Project.
Implements **FCFS**, **SJF**, and **EFT** scheduling algorithms across
**10 heterogeneous Virtual Machines** with mathematically simulated execution.

Based on the IEEE paper:
*"Parallel Enhanced Whale Optimization Algorithm for Independent Tasks Scheduling on Cloud Computing"*
DOI: [10.1109/ACCESS.2024.3364700](https://doi.org/10.1109/ACCESS.2024.3364700)

---

## Prerequisites

You need **one** of the following installed on your machine:

### Option A — Docker (Recommended)

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)

### Option B — Run Locally (without Docker)

- [Python 3.12+](https://www.python.org/downloads/)
- [Node.js 20+](https://nodejs.org/)

---

## How to Run

### Option A — Docker (One Command)

```bash
docker compose up --build
```

Wait for all containers to start, then open:

- **Dashboard**: [http://localhost:3000](http://localhost:3000)
- **Backend API**: [http://localhost:5000/health](http://localhost:5000/health)

To stop:

```bash
docker compose down
```

---

### Option B — Run Locally (without Docker)

#### 1. Start the Backend

```bash
cd backend
pip install -r requirements.txt
python run.py
```

The backend starts at **http://localhost:5000**.

#### 2. Start the Frontend (in a new terminal)

```bash
cd frontend
npm install
npm run dev
```

The frontend starts at **http://localhost:3000**.

---

## How to Use

1. Open **http://localhost:3000** in your browser.
2. Click **Upload Dataset** and upload a CSV or TXT file with 100–1000 tasks.
3. The system automatically runs **all 3 algorithms** (FCFS, SJF, EFT) and displays results.
4. You can also select a single algorithm and click **Run Experiment**.
5. View the **comparison table**, **metrics**, **Gantt chart**, **VM statistics**, and **logs**.
6. Click **Export CSV** to download the results.

---

## Dataset Format

The system accepts `.csv` or `.txt` files with **100 to 1000 tasks**.

### CSV format (3 columns with header)

```csv
id,execution_time,arrival_time
1,5000,0
2,3000,0
3,8000,1
```

### CSV format (single column — just execution times)

```
5000
3000
8000
```

### TXT format (3 space-separated values per line)

```
1 5000 0
2 3000 0
3 8000 1
```

### TXT format (single value per line — just execution times)

```
5000
3000
8000
```

- `execution_time` = task length in MI (Million Instructions)
- `arrival_time` = when the task arrives (0 = all arrive at start)

---

## Project Architecture

```
├── docker-compose.yml          # Docker orchestration
├── backend/                    # Python FastAPI backend
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── run.py                  # Entry point
│   ├── app/                    # API & database layer
│   │   ├── main.py             # FastAPI application
│   │   ├── api/                # REST endpoints
│   │   ├── db/                 # SQLite database
│   │   ├── models/             # ORM models
│   │   └── services/           # Business logic
│   ├── simulation/             # Cloud simulation engine
│   │   ├── vm.py               # Virtual Machine model (MIPS-based)
│   │   ├── task.py             # CloudTask / Cloudlet model
│   │   ├── datacenter.py       # Datacenter with 10 heterogeneous VMs
│   │   └── engine.py           # Simulation engine (no real-time delays)
│   ├── algorithms/             # Scheduling algorithms
│   │   ├── base.py             # Abstract base scheduler
│   │   ├── fcfs.py             # Multi-VM First Come First Served
│   │   ├── sjf.py              # Multi-VM Shortest Job First
│   │   └── eft.py              # Earliest Finish Time
│   ├── metrics/                # Mathematical metrics engine
│   │   ├── calculator.py       # Makespan, Throughput, Utilization, etc.
│   │   └── models.py           # MetricsResult dataclass
│   └── tests/                  # Unit tests
│       ├── test_algorithms.py  # Algorithm correctness tests
│       └── test_metrics.py     # Metric validation tests
└── frontend/                   # React dashboard
    ├── Dockerfile
    ├── package.json
    └── src/                    # React components
```

---

## Scheduling Algorithms

| Algorithm      | Description                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| **FCFS** | Tasks processed in arrival order; each assigned to the first available VM   |
| **SJF**  | Shortest tasks scheduled first; assigned to VM yielding earliest completion |
| **EFT**  | Each task assigned to the VM that produces the minimum finish time          |

### VM Configuration (10 Heterogeneous VMs)

| VMs                    | MIPS |
| ---------------------- | ---- |
| VM-0, VM-1, VM-2       | 1000 |
| VM-3, VM-4, VM-5, VM-6 | 2000 |
| VM-7, VM-8, VM-9       | 3000 |

Execution time formula: `execution_time = task_length / vm_mips`

---

## Metrics

| Metric                         | Formula                               |
| ------------------------------ | ------------------------------------- |
| **Makespan**             | max(finish time across all VMs)       |
| **Throughput**           | total_tasks / makespan                |
| **Resource Utilization** | mean(vm_busy_time / makespan) × 100% |
| **Waiting Time**         | start_time − arrival_time            |
| **Turnaround Time**      | finish_time − arrival_time           |
| **Response Time**        | start_time − arrival_time            |

---

## Running Tests

```bash
cd backend
pip install -r requirements.txt
python -m pytest tests/ -v
```

---

## Tech Stack

- **Backend**: Python 3.12, FastAPI, SQLAlchemy, SQLite
- **Frontend**: React 18, Vite, Nginx
- **Containerization**: Docker, Docker Compose
- **Simulation**: Custom CloudSim-style mathematical engine (no real-time delays)

---

## Author

Farhan Anjum — Final Year Project, 2026
