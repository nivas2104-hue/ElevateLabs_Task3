# 🛡️ Task 3 — Vulnerability Assessment using Nessus Essentials

## 📘 Overview
In this task, a **vulnerability assessment** was conducted using **Tenable Nessus Essentials** to identify potential weaknesses and misconfigurations in a Windows environment. The goal was to perform a **Basic Network Scan** on the local host (`127.0.0.1`) and analyze detected vulnerabilities.

---

## 🧰 Tools & Environment
- **Tool Used:** Tenable Nessus Essentials  
- **Platform:** Windows 11  
- **Browser:** Microsoft Edge  
- **Scan Policy:** Basic Network Scan  
- **Target:** localhost (127.0.0.1)  
- **Scan Duration:** ~18 minutes  

---

## ⚙️ Setup & Configuration
1. Installed **Nessus Essentials** on Windows.  
2. Accessed the Nessus web interface via `https://localhost:8834/`.  
3. Registered the product and activated **Nessus Essentials** license.  
4. Created a **Basic Network Scan** targeting `127.0.0.1`.  
5. Launched the scan and waited for completion.


---

## 📊 Scan Results
- **Policy Used:** Basic Network Scan  
- **Scanner:** Local Scanner  
- **Status:** Completed  
- **Host(s):** 1  
- **Total Vulnerabilities:** 24  
- **Severity Breakdown (CVSS v3):**
  - 🔴 Critical – 0  
  - 🟠 High – 0  
  - 🟡 Medium – 2  
  - 🟢 Low/Info – Remaining  

---

## 🔍 Key Findings
The most significant findings were related to **SSL/TLS certificate configuration**:

| Vulnerability | Severity | Description |
|----------------|-----------|--------------|
| SSL Certificate Cannot Be Trusted | Medium | The SSL certificate presented by the host is not trusted by the system's certificate store. |
| Self-Signed SSL Certificate | Medium | The certificate is self-signed and does not come from a trusted Certificate Authority (CA). |


---

## 🛠️ Mitigation & Recommendations
1. **Use a Valid SSL Certificate:**  
   Replace self-signed certificates with certificates issued by a trusted Certificate Authority (CA).  

2. **Enable Certificate Verification:**  
   Ensure your system and applications verify certificate chains to avoid man-in-the-middle (MITM) vulnerabilities.  

3. **Regular Vulnerability Scanning:**  
   Schedule periodic scans to detect new vulnerabilities after updates or configuration changes.  

---

## 📈 Conclusion
The Nessus Essentials scan successfully identified SSL-related vulnerabilities in the local environment. While no critical or high-severity issues were found, SSL misconfigurations highlight the importance of using trusted certificates even in local or test environments.

This assessment demonstrates the practical application of vulnerability scanning tools in identifying and mitigating security risks.

---

### 📂 Repository Structure
