```markdown
<div align="center">

# ⚙️ CPU Scheduling Visualizer & Simulator

**Interactive Operating System Process Scheduling Simulator with Gantt Chart & Comparative Analytics**

🌐 **Live Demo:** [cpu-scheduler-1-5c1l.onrender.com](https://cpu-scheduler-1-5c1l.onrender.com)

[English Version](#-english) • [نسخه فارسی](#-فارسی)

</div>

---

# 🌐 English

**CPU Scheduling Visualizer** is a full-stack web application and simulation engine built to model, execute, and compare classic Operating System (OS) CPU scheduling algorithms. It provides an interactive web interface to configure custom process workloads, visualize execution timelines via dynamic Gantt charts, and evaluate key performance metrics side by side.

---

## ✨ Supported Scheduling Algorithms

The simulation engine (`src/algorithms/` & `src/scheduling/policies.py`) supports both non-preemptive and preemptive scheduling policies:
* **FCFS** (First-Come, First-Served)
* **SJF** (Shortest Job First)
* **SRTF** (Shortest Remaining Time First)
* **RR** (Round Robin with configurable time quantum)
* **Priority Scheduling** (Preemptive / Non-preemptive)
* **HRRN** (Highest Response Ratio Next)
* **SPN** (Shortest Process Next)
* **MLQ** (Multi-Level Queue)
* **MLFQ** (Multi-Level Feedback Queue)

---

## 📊 Key Features

* **Interactive Gantt Chart:** Visualizes exact process execution intervals, context switches, and CPU idle times.
* **Side-by-Side Algorithm Comparison:** Compare multiple algorithms simultaneously across identical process sets.
* **Comprehensive Performance Metrics:** Automatically computes Completion Time (`CT`), Turnaround Time (`TAT`), Waiting Time (`WT`), Response Time (`RT`), CPU Utilization (`%`), and Throughput.
* **Modular Backend Architecture:** Clean separation between scheduling policies, core simulation engine, service layer, and REST API routers.
* **Containerized Deployment:** Includes a ready-to-use `Dockerfile` for one-command deployment.

---

## 🏗️ Repository Structure

```text
cpu_scheduler/
├── src/
│   ├── algorithms/          # Modular algorithm implementations (FCFS, SJF, SRTF, RR, Priority)
│   ├── scheduling/          # Core simulation engine, policies, schemas & service layer
│   ├── api/routers/         # REST API endpoints for simulation and comparison
│   ├── main.py              # Application entry point
│   ├── schemas.py           # Global request/response models
│   └── utils.py             # Helper utilities
├── frontend/
│   ├── index.html           # Interactive dashboard UI
│   └── app.js               # Client-side logic, Gantt chart rendering & metrics table
├── Dockerfile               # Docker container configuration
└── requirements.txt         # Python dependencies

```

---

## 🚀 Quick Start

### Option 1: Run Locally

1. **Clone the repository:**
```bash
git clone [https://github.com/sjmlli/cpu_scheduler.git](https://github.com/sjmlli/cpu_scheduler.git)
cd cpu_scheduler

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Start the server:**
```bash
uvicorn src.main:app --reload

```


4. Open `frontend/index.html` in your browser (or visit the local server URL).

### Option 2: Run with Docker

```bash
docker build -t cpu-scheduler .
docker run -p 8000:8000 cpu-scheduler

```

---

# 🇮🇷 فارسی

**شبیه‌ساز و تصویرساز الگوریتم‌های زمان‌بندی پردازنده (CPU Scheduling Visualizer)** یک اپلیکیشن تحت وب و موتور شبیه‌سازی کامل برای مدل‌سازی، اجرا و مقایسه الگوریتم‌های کلاسیک زمان‌بندی پردازش‌ها در سیستم‌عامل است. این پروژه امکان تعریف پردازش‌های دلخواه، مشاهده ترتیب اجرا روی **نمودار گانت (Gantt Chart)** و مقایسه دقیق معیارهای کارایی را به صورت تعاملی فراهم می‌کند.

---

## ✨ الگوریتم‌های پشتیبانی‌شده

موتور شبیه‌سازی پروژه (`src/algorithms/` و `src/scheduling/policies.py`) طیف کاملی از سیاست‌های انحصاری (Non-Preemptive) و غیرانحصاری (Preemptive) را پیاده‌سازی کرده است:

* **FCFS** (اولین ورودی، اولین خروجی)
* **SJF** (کوتاه‌ترین کار اولین)
* **SRTF** (کوتاه‌ترین زمان باقی‌مانده اولین)
* **RR** (نوبت چرخشی / Round Robin با کوانتوم زمانی قابل تنظیم)
* **Priority Scheduling** (زمان‌بندی بر اساس اولویت)
* **HRRN** (بالاترین نسبت پاسخ بعدی)
* **SPN** (کوتاه‌ترین پردازش بعدی)
* **MLQ** (صف چندسطحی)
* **MLFQ** (صف چندسطحی با بازخورد)

---

## 📊 ویژگی‌های کلیدی

* **نمودار گانت پویا (Interactive Gantt Chart):** نمایش دقیق بازه‌های زمانی اجرای هر پردازش روی CPU.
* **مقایسه هم‌زمان الگوریتم‌ها:** امکان انتخاب و مقایسه چند الگوریتم به صورت هم‌زمان روی یک مجموعه پردازش یکسان.
* **محاسبه خودکار شاخص‌های عملکرد:** محاسبه زمان تکمیل (`CT`)، زمان چرخش (`TAT`)، زمان انتظار (`WT`)، زمان پاسخ (`RT`)، درصد بهره‌وری پردازنده (`CPU Utilization`) و توان عملیاتی (`Throughput`).
* **معماری ماژولار و تمیز:** جداسازی کامل موتور شبیه‌سازی، سیاست‌های زمان‌بندی، لایه سرویس و روترهای API.
* **پشتیبانی از Docker:** دارای فایل `Dockerfile` آماده برای اجرای سریع و بدون دردسر روی سرور.

---

## 🚀 راهنمای نصب و اجرا

### روش اول: اجرای محلی (Local)

۱. دریافت پروژه از گیت‌هاب:

```bash
git clone [https://github.com/sjmlli/cpu_scheduler.git](https://github.com/sjmlli/cpu_scheduler.git)
cd cpu_scheduler

```

۲. نصب پیش‌نیازها:

```bash
pip install -r requirements.txt

```

۳. اجرای سرور بک‌اند:

```bash
uvicorn src.main:app --reload

```

سپس فایل `frontend/index.html` را در مرورگر باز کنید.

### روش دوم: اجرا با داکر (Docker)

```bash
docker build -t cpu-scheduler .
docker run -p 8000:8000 cpu-scheduler

```

```

```
