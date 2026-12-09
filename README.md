# PyGuard — Python Static Code Analysis, Quality Assessment & Change Impact Analyzer

**Course:** Programming with Python (`IIT3241`) — Exam Code: `CSPY01`  
**Institution:** East Asia University of Technology (EAUT) — International Training & Cooperation Institute  
**Project Title:** *Development of Python Static Code Analysis Software for Error Detection and Code Quality Assessment*  
**Student:** Nguyen The Quang — **Student ID:** `20230173` — **Class:** `IT.K14.1`  
**Lecturer:** Pham Duc Duong (`duongpd@eaut.edu.vn`)

---

## 1. Project Overview

**PyGuard** is a modular desktop and command-line software application written in Python that performs:
1. **AST-Based Static Code Analysis:** Parses Python source files into Abstract Syntax Trees (`ast`) without executing untrusted code to detect **Syntax Errors (`SYN001`)**, **Security Vulnerabilities (`SEC001`–`SEC004`)**, and **Code Smells (`SMELL001`–`SMELL007`)** with exact line and column references.
2. **Quantitative Code Quality Assessment:** Calculates Total Lines (`LOC`), Source Lines of Code (`SLOC`), Comment Density (`%`), Docstring Coverage (`%`), **McCabe Cyclomatic Complexity ($M$)**, **Maintainability Index ($MI \in [0, 100]$)**, and a **Composite Quality Score ($0\text{–}100$, Grade `A`–`F`)**.
3. **Cross-File Dependency & Change Impact Analysis:** Builds an inter-module import and function call graph and runs **Breadth-First Search (BFS)** over reverse dependency edges to identify **Direct Callers (Depth 1)**, **Transitive Downstream Callers (Depth $\ge 2$)**, **Impact Risk Levels**, and **Git Diff Impact Mapping**.
4. **Persistent SQLite Storage (`SQLite3`):** Saves all scan sessions, per-file metrics, static findings, and dependency edges in `data/analysis_history.db` so historical analyses remain available across restarts.
5. **Interactive Desktop GUI (`Tkinter` / `ttk`) & Multi-Format Exports:** Provides a 4-tab desktop interface with real-time keyword search, severity/category filtering, an integrated source-code snippet inspector, and one-click export to **HTML, JSON, and CSV**.

---

## 2. Project Directory Structure

```text
NguyenTheQuang_20230173_pythonFinal/
├── main.py                         # Main entry point (GUI default + --cli headless mode)
├── PyGuard.exe                     # Standalone packaged Windows executable (optional convenience build)
├── requirements.txt                # Dependency specification (Python 3.10+ stdlib only)
├── config.example.json             # Example threshold and storage configuration
├── README.md                       # Installation, launch, and user documentation
├── analyzer/
│   ├── __init__.py
│   ├── models.py                   # Dataclasses for findings, metrics, edges, and reports
│   ├── ast_analyzer.py             # Core AST static rule engine & quality metric formulas
│   ├── dependency_analyzer.py      # Call graph builder, BFS impact analyzer & Git diff parser
│   └── report_exporter.py          # HTML, JSON, and CSV report exporter
├── database/
│   ├── __init__.py
│   └── db_manager.py               # SQLite3 relational persistence layer (4 normalized tables)
├── gui/
│   ├── __init__.py
│   └── app_window.py               # Tkinter/ttk desktop interface (4 tabs + code inspector)
├── data/
│   └── analysis_history.db         # Pre-initialized SQLite database with sample scan records
├── reports/
│   ├── sample_report.html          # Exported HTML dashboard report
│   ├── sample_report.json          # Exported JSON structured report
│   └── sample_report.csv           # Exported CSV findings table
├── sample_project/                 # Representative 5-module Python codebase for live demo
│   ├── config_settings.py          # Demonstrates SEC001, SMELL004, SMELL007
│   ├── database_service.py         # Demonstrates SEC002, SEC003, SEC004, SMELL005, SMELL006
│   ├── order_processor.py          # Demonstrates SMELL001, SMELL003, SMELL007
│   ├── report_generator.py         # Top-level module for 3-tier transitive call impact demo
│   └── utils_helper.py             # Clean benchmark module (100/100 Score, Grade A)
├── tests/
│   ├── __init__.py
│   ├── test_analyzer.py            # 20 automated unit & integration tests (Normal/Boundary/Error/Duplicate)
│   └── test_results_evidence.txt   # Recorded test execution log (20/20 OK)
└── docs/
    ├── NguyenTheQuang_20230173_Report.docx       # Word Report (>= 12 content pages)
    ├── NguyenTheQuang_20230173_Presentation.pptx # Oral defense presentation slides (13 slides)
    └── Test_Cases.md                             # Structured test cases table (TC-01 to TC-20)
```

---

## 3. Installation & Reproducible Launch Instructions

### Prerequisites
- **Python 3.10 or newer** (includes `tkinter`, `sqlite3`, `ast`, and `unittest` in the standard library).

### Step 1: Extract the Submission Archive
Unzip `NguyenTheQuang_20230173_pythonFinal.zip` and open a terminal in the project root directory:
```bash
cd NguyenTheQuang_20230173_pythonFinal
```

### Step 2: Launch the Interactive Desktop GUI
```bash
python main.py
```
*(On Windows, you can also double-click `PyGuard.exe` directly; on Linux/macOS, use `python3 main.py` if `python` points to Python 2).*  
When launched, the GUI automatically loads and scans `sample_project/`, displays the executive KPIs, populates all 4 tabs, and saves the scan session into `data/analysis_history.db`.

### Step 3: Run Headless Command-Line (CLI) Analysis & Export Reports
```bash
python main.py --cli sample_project --export-dir reports --impact-target database_service.execute_raw_query
```

### Step 4: Run the Automated Test Suite (20 Test Cases)
```bash
python -m unittest discover -s tests -v
```
