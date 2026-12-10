<div align="center">

# Machine Learning — Complete Course Portfolio (ESILV A4 · CCC2)

**Cybersecurity & Cloud Computing (CCC2) · Academic Year 2026–2027**

[![GitHub Profile](https://img.shields.io/badge/GitHub-Joseph--RAYAR-181717?style=for-the-badge&logo=github)](https://github.com/Joseph-RAYAR)
[![Final ML Project Repo](https://img.shields.io/badge/Final_Project_Code-machine--learning--project-1A56DB?style=for-the-badge&logo=github)](https://github.com/Joseph-RAYAR/machine-learning-project)
[![PhishGuard AI Web App](https://img.shields.io/badge/PhishGuard_AI-Live_Scanner_Code-0F766E?style=for-the-badge&logo=fastapi)](https://github.com/Joseph-RAYAR/machine-learning-project/tree/main/web_app)
[![Watch Presentation](https://img.shields.io/badge/Play_Presentation-josephrayar.me-0EA5B0?style=for-the-badge&logo=googlechrome)](https://www.josephrayar.me/esliv/ML/hackathon_presentation_video)
[![Kaggle Leaderboard](https://img.shields.io/badge/Bobathon-Kaggle_Leaderboard-20BEFF?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/competitions/bobathon-esilv/leaderboard)

</div>

---

## Course Architecture & Visual Roadmap

```mermaid
flowchart LR
    subgraph LABS["1. Practical Labs (Labs 1 - 6)"]
        direction TB
        L1["Lab 1: Student Success & Engine Temp"] --> L2["Lab 2: Supervised ML & Decision Trees"]
        L2 --> L3["Lab 3: Imbalanced Classification (Tomek vs NearMiss)"]
        L3 --> L4["Lab 4: Feature Selection & Lasso"]
        L4 --> L5["Lab 5: Project Work Session (No Submission)"]
        L5 --> L6["Lab 6: Grid Search & Ensemble Learning"]
    end

    subgraph HACK["2. ESILV Bobathon Hackathon"]
        direction TB
        H1["Team: the_outliers"] --> H2["Certificates: Lesson 1 & Lesson 2"]
        H2 --> H3["Pipeline Code: src/parkinsons"]
        H3 --> H4["Presentation Video (josephrayar.me) + Kaggle Leaderboard"]
    end

    subgraph PROJ["3. Final ML Project (4 Steps)"]
        direction TB
        S1["Step 1: Project Spec (15%)"] --> S2["Step 2: Data Prep & Baselines (25%)"]
        S2 --> S3["Step 3: AutoML, Boosting & Deep Learning (30%)"]
        S3 --> S4["Step 4: Final Report, Slides & Zip (30%)"]
    end

    LABS --> HACK --> PROJ
```

---

## 1. Hackathon — ESILV Bobathon (`the_outliers`)

- **Team Name:** `the_outliers`
- **Team Members:** **Joseph RAYAR**, **OLIVIA GHOUMO**, **Carol Maud Chiara MOUANGA COMLAN**, **Saurel SAGUO**
- **Kaggle Competition Leaderboard:** [Bobathon ESILV Leaderboard](https://www.kaggle.com/competitions/bobathon-esilv/leaderboard)
- **Domain / Task:** Machine learning pipeline (`src/parkinsons`) & skore/Bobathon hackathon engineering workflow.

### Watch Presentation Video

> **Note:** Because the recorded hackathon presentation (`ESILV_A4_BOBATHON-VIDEO_...mp4`) is `303.5 MB` (exceeding GitHub's `100 MB` single-file limit), it is hosted on the portfolio site. Click below to watch it directly at [`josephrayar.me/esliv/ML/hackathon_presentation_video`](https://www.josephrayar.me/esliv/ML/hackathon_presentation_video):

<div align="center">

<a href="https://www.josephrayar.me/esliv/ML/hackathon_presentation_video">
  <img src="assets/hackathon_video_thumbnail.jpg" alt="Watch Bobathon Presentation on josephrayar.me" width="760" />
</a>

</div>

### Hackathon Deliverables Included
| Deliverable | File |
| :--- | :--- |
| **Certification — Lesson 1** | [`ESILV_A4_CCC2_Lesson 1 Certificate.pdf`](Hackathon/Certification%20Lesson%201%20and%20Lesson%202/ESILV_A4_CCC2_Lesson%201%20Certificate.pdf) |
| **Certification — Lesson 2** | [`ESILV_A4_CCC2_Lesson 2 Certificate.pdf`](Hackathon/Certification%20Lesson%201%20and%20Lesson%202/ESILV_A4_CCC2_Lesson%202%20Certificate.pdf) |
| **Hackathon Source Code Archive** | [`ESILV_A4_CCC2_Bobathon-Code_...zip`](Hackathon/Code%20+%20Video%20Presentation/ESILV_A4_CCC2_Bobathon-Code_Joseph%20RAYAR,OLIVIA%20GHOUMO,%20Carol%20Maud%20Chiara%20MOUANGA%20COMLAN,%20Saurel%20SAGUO.zip) |
| **Presentation Video (`303.5 MB`)** | [Watch on `josephrayar.me`](https://www.josephrayar.me/esliv/ML/hackathon_presentation_video) |

---

## 2. Labs 1 to 6 (`Lab 1 to 6/`)

| Lab | Topic Covered | Status | File(s) |
| :---: | :--- | :---: | :--- |
| **Lab 1** | Synthetic Classification (`StudentSuccess`) & Regression (`EngineTemperature`) | Submitted | [`Lab1 StudentSuccess and EngineTempeture.ipynb`](Lab%201%20to%206/Lab1%20StudentSuccess%20and%20EngineTempeture.ipynb) |
| **Lab 2** | Part I: Wine Quality Prediction · Part II: Data Quality, Imbalanced Data & Decision Trees | Submitted | [`Part 1`](Lab%201%20to%206/Lab2_Part1_Joseph_Rayar_A4-CCC2_ESILV.ipynb) · [`Part 2`](Lab%201%20to%206/Lab2_Part2_Joseph_Rayar_A4-CCC2_ESILV.ipynb) · [`Lab 2 Zip`](Lab%202%20ESILV_CCC2-Joseph_RAYAR.zip) |
| **Lab 3** | Imbalanced Classification: Tomek Links vs. Near Miss | Submitted | [`LAB3_Joseph_Rayar_A4-CCC2_ESILV.ipynb`](Lab%201%20to%206/LAB3_Joseph_Rayar_A4-CCC2_ESILV.ipynb) |
| **Lab 4** | Feature Selection: Filters, Redundancy, and Lasso | Submitted | [`LAB4_Joseph_Rayar_A4-CCC2_ESILV.ipynb`](Lab%201%20to%206/LAB4_Joseph_Rayar_A4-CCC2_ESILV.ipynb) |
| **Lab 5** | **Dedicated Project Work Session** | **No Submission Required** | *In-class / group work on Final ML Project* |
| **Lab 6** | Grid Search and Ensemble Learning (Breast Cancer Wisconsin) | Submitted | [`LAB6_Joseph_Rayar_A4-CCC2_ESILV.ipynb`](Lab%201%20to%206/LAB6_Joseph_Rayar_A4-CCC2_ESILV.ipynb) |

---

## 3. Final ML Project — 4-Step Submission Progression

- **Project Title:** *Automated Phishing URL & Malicious Domain Detection Using Lexical, Structural, and Webpage Telemetry* (PhiUSIIL Dataset — `235,795` URLs)
- **Team Members:** **Joseph RAYAR** & **Dhruvi Yogeshbhai MISTRY**
- **Full Source Code, Live Web App ([`PhishGuard AI`](https://github.com/Joseph-RAYAR/machine-learning-project/tree/main/web_app)) & Reproducible Pipeline:**  
  👉 **[`github.com/Joseph-RAYAR/machine-learning-project`](https://github.com/Joseph-RAYAR/machine-learning-project)**

| Step | Weight | Deliverable Description | Submission File(s) |
| :---: | :---: | :--- | :--- |
| **Step 1** | `15%` | Project Definition, Business Scope & PhiUSIIL Dataset Selection | [`Step_1_Project_Specification_...pdf`](Project%20Submissions/Step_1_Project_Specification_Joseph%20RAYAR_Dhruvi%20Yogeshbhai%20MISTRY_ESILV-CCC2-A4.pdf) |
| **Step 2** | `25%` | Leakage-Free Domain Split, Shortcut-Bias EDA & Baselines | [`Step_2_Data_Prep_and_Baseline_Report_...pdf`](Project%20Submissions/Step_2_Data_Prep_and_Baseline_Report_Joseph%20RAYAR_Dhruvi%20Yogeshbhai%20MISTRY_ESILV-CCC2-A4.pdf) |
| **Step 3** | `30%` | AutoML v0.1, Feature Selection, Boosting, Stacking & `TabularResNet` | [`Step_3_Model_Development_and_Experiments_Report_...pdf`](Project%20Submissions/Step_3_Model_Development_and_Experiments_Report_Joseph%20RAYAR_Dhruvi%20Yogeshbhai%20MISTRY_ESILV-CCC2-A4.pdf) |
| **Step 4** | `30%` | Final Scientific Report (All Stages), 8-Slide Defense Deck & Complete Archive | [`Final Report PDF`](Project%20Submissions/Step_4_Project%20Report_Joseph%20RAYAR_Dhruvi%20Yogeshbhai%20MISTRY_ESILV-CCC2-A4.pdf) · [`Presentation PPTX`](Project%20Submissions/Step_4_Project%20Presentation_Joseph%20RAYAR_Dhruvi%20Yogeshbhai%20MISTRY_ESILV-CCC2-A4.pptx) · [`Submission Zip`](Project%20Submissions/Step_4_Project%20Zip%20File_Joseph%20RAYAR_Dhruvi%20Yogeshbhai%20MISTRY_ESILV-CCC2-A4.zip) |

---

## Repository Structure

```text
├── README.md
├── .gitignore
├── assets/hackathon_video_thumbnail.jpg         # Video thumbnail linking to josephrayar.me
├── Lab 2 ESILV_CCC2-Joseph_RAYAR.zip
├── Lab 1 to 6/                                  # Course lab notebooks (Labs 1-4, Lab 6; Lab 5 = project work)
├── Hackathon/
│   ├── Certification Lesson 1 and Lesson 2/     # Course certificates (PDF)
│   └── Code + Video Presentation/               # Hackathon code archive (video hosted on josephrayar.me)
└── Project Submissions/                         # All 4-step official ESILV project deliverables
```

---

## Author & Links

- **Student:** **Joseph RAYAR** — ESILV A4 (Cybersecurity & Cloud Computing — CCC2)
- **GitHub Profile:** [github.com/Joseph-RAYAR](https://github.com/Joseph-RAYAR)
- **Portfolio Site:** [josephrayar.me](https://www.josephrayar.me)
- **Final ML Project Repository:** [github.com/Joseph-RAYAR/machine-learning-project](https://github.com/Joseph-RAYAR/machine-learning-project)
