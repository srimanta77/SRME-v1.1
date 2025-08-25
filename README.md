# SRME-v1.1
SRME (Smart Reverse Malware Entropy Analyzer) is a professional, forensically sound tool for malware analysis and digital forensics. It provides entropy detection, secure case management, hashing, audit logging, and court-admissible reporting. Built for MSc research, evolving into a government-grade solution.

# SRME - Smart Reverse Malware Entropy Analyzer  
**Version:** v1.1  
**Author:** Srimanta Mondal  
**Website:** [https://srimantamondal.in](https://srimantamondal.in)  
**Classification:** 🚨 For Official Government Use Only  

---

## 📌 1. Mission Statement  
SRME is a **forensically sound software tool** designed to empower investigators, security analysts, and researchers in the field of digital forensics.  
Its mission is to:  

- Provide **modular and extensible analysis** for reverse engineering and malware detection.  
- Ensure every investigation is **court-admissible** through hashing, logging, and secure case management.  
- Support both **academic research** and **government operations**, where data integrity and reliability are paramount.  

---

## ⚠️ 2. Problem Statement  
In today’s cybersecurity landscape, investigators face **advanced and stealthy threats**:  

- **Malware Obfuscation:** Attackers frequently use packing, encryption, and polymorphic techniques to bypass traditional antivirus.  
- **Data Overload:** Government agencies often deal with **massive volumes of suspicious files** that need rapid triage.  
- **Evidentiary Standards:** Evidence must be **immutable and verifiable** to be accepted in court or official reports.  

SRME is developed to **bridge this gap** by combining **entropy analysis, secure hashing, and structured case management** into a single, reliable platform.  

---

## 🚀 3. Key Features  

- **🔐 Shannon Entropy Analysis**  
  Detects packed, encrypted, or obfuscated data — common red flags in malware samples.  

- **📑 FIPS-Compliant Hashing**  
  Generates MD5, SHA1, and SHA256 hashes for **evidence verification** and **integrity checks**.  

- **📂 Comprehensive Case Management**  
  Stores all evidence, notes, and analysis in a secure, **self-contained `.srmecase` file**.  

- **📜 Court-Ready Reporting**  
  Export findings and investigator notes to **professional PDF, CSV, or JSON reports**.  

- **🛡 Immutable Audit Logging**  
  Tracks every action in the investigation, ensuring a **verifiable chain of custody**.  

- **📊 Advanced Visualization Tools**  
  Interactive entropy charts, with planned support for **graph/tree views** for deeper data exploration.  

---

## ⚙️ 4. Installation & Setup  

### ✅ Prerequisites  
- Windows 10/11 (x64)  
- Python 3.10+  

### 🖥 Installation Steps  

1. **Clone the repository:**  
   ```bash
   git clone <repository_url>
   cd SRME

2. **Create and activate a virtual environment:**
   ```bash
    python -m venv .venv
    .\.venv\Scripts\activate

3. **Install required libraries:**
   ```bash
    pip install -r requirements.txt

4. **Run the application:**
   ```bash
    python srme.py



## 🛠 5. How to Use SRME

1. **Create a New Case**

    - Go to File > New Case.

    - A .srmecase file will be created, serving as the secure evidence container.

2. **Ingest Data**

    - Use the “Ingest” button on the toolbar to add suspicious files (e.g., .exe, .dll) into your case.

3. **Analyze Evidence**

    - Navigate to the File Analysis section.

    - Select a file to view its hash values and entropy visualization.

4. **Generate Reports**

    - Go to the Reporting page.

    - Add official notes and export to PDF (court-ready), CSV, or JSON.

## ⚖️ 6. Disclaimer

This software is intended solely for trained forensic professionals, government agencies, and authorized researchers.
All findings should be independently verified before use in legal or operational contexts.

## FOR OFFICIAL USE ONLY.

📌 SRME is part of an academic dissertation project (MSc Final Year) and is continuously evolving into a professional-grade forensic tool for government and research applications.
