# 🖥️ Linux System Health Monitor

### Comprehensive System Diagnostics, Health Monitoring & Automated Reporting Tool

![Linux](https://img.shields.io/badge/OS-Linux-FCC624?logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Language-Bash-green?logo=gnubash&logoColor=white)
![RHEL](https://img.shields.io/badge/Platform-Red%20Hat%20Enterprise%20Linux-red?logo=redhat)
![DevOps](https://img.shields.io/badge/Domain-DevOps-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

**Linux System Health Monitor** is a Bash-based system administration and monitoring tool designed to collect, analyze, and report important Linux system health information.

The project automates the process of checking system resources, monitoring performance, identifying potential issues, and generating comprehensive health reports.

It provides administrators and DevOps engineers with a centralized overview of system performance, resource utilization, security status, running services, and system activities.

The tool generates both **TXT and HTML reports**, making system diagnostics easier to understand, document, and review.

This project was developed and tested in a Red Hat Enterprise Linux 10 environment.

---

## 🎯 Why Is This Project Needed?

In real-world IT infrastructure, Linux servers continuously run applications, databases, websites, containers, and other critical services.

However, servers can experience problems such as:

- High CPU or memory utilization.
- Insufficient disk space.
- Network connectivity issues.
- Failed system services.
- Suspicious login activities.
- Unexpected system resource consumption.
- Security configuration problems.

Manually checking all these components requires multiple Linux commands and considerable administrative effort.

**This project aims to simplify that process through automated system health monitoring.**

Instead of checking every component individually, administrators can execute one script and receive a consolidated system health report.

### Real-World Use Cases

- Linux server administration.
- DevOps infrastructure monitoring.
- System performance analysis.
- Basic security auditing.
- Server maintenance and troubleshooting.
- Infrastructure health reporting.
- Identifying potential resource-related problems.

---

## ⚙️ Features & Monitoring Capabilities

The project includes the following monitoring modules:

| No. | Monitoring Module | Description |
|---|---|---|
| 01 | System Information | Hostname, OS, kernel, architecture and virtualization |
| 02 | System Uptime | Boot time, uptime and system load average |
| 03 | CPU Monitoring | CPU model, cores, frequency and utilization |
| 04 | Memory Monitoring | Total, used, free and available RAM, including swap |
| 05 | Disk Monitoring | Disk partitions, mount points and storage utilization |
| 06 | Network Monitoring | Network interfaces, IP addresses, traffic and connections |
| 07 | Process Monitoring | Running processes and top CPU/memory consumers |
| 08 | User Information | Logged-in users, account summary and login history |
| 09 | Temperature Monitoring | CPU, GPU and system temperature |
| 10 | Battery Information | Charger status and battery availability |
| 11 | Security Checks | Failed logins, root SSH access, firewall and security checks |
| 12 | Service Monitoring | Active services and failed service detection |
| 13 | Health Report | Overall health score, resource summary and recommendations |
| 14 | Email Alert System | Email notification integration |
| 15 | Login History | Recent login activities and failed login information |

---

## 📊 System Health Monitoring

The project calculates and displays an overall system health score along with important resource utilization information.

### Example from the project execution

- Overall System Health Score: 90/100
- CPU Usage: 8.7%
- Memory Usage: Approximately 75.9%
- Disk Usage: 35%

The monitoring report also identifies potential warnings and critical conditions.

**Important:** The health score is the project's own monitoring indicator, not an industry-standard health certification.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Bash Shell Scripting | Automation and monitoring logic |
| Red Hat Enterprise Linux 10 | Operating system |
| Linux Commands | System information and diagnostics |
| SSH | Remote administration capability |
| systemd | Service monitoring |
| procfs | System and process information |
| HTML | Report generation |
| Text Files | Logging and report storage |
| Git & GitHub | Version control and project management |
| VMware | Virtual Linux environment |

---

## 🏗️ Project Architecture

The project follows a simple monitoring workflow:

```text
       Linux System
            |
            v
   System Health Monitor
            |
            v
   Collect System Information
            |
            v
   Analyze System Resources
            |
            v
   Perform Security Checks
            |
            v
   Check Running Services
            |
            v
   Calculate Health Score
            |
            v
    Generate Reports
            |
       +----+----+
       |         |
       v         v
    TXT File  HTML File
       |
       v
  Alert Information
       |
       v
 Email Notification
 (Optional dependency)
```

---

## 💻 Installation & Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/System-Health-Monitor.git
```

### 2. Navigate to the Project

```bash
cd System-Health-Monitor
```

### 3. Give Execute Permission

```bash
chmod +x system_health_monitor.sh
```

### 4. Run the Monitoring Script

```bash
./system_health_monitor.sh
```

Some monitoring operations require elevated privileges to access protected system logs and diagnostic information.

For full system diagnostics, execute with appropriate privileges:

```bash
sudo ./system_health_monitor.sh
```

Use elevated privileges only when necessary and review the script before running it as root.

---

## 📁 Generated Reports

After execution, the project generates reports in dedicated directories.

```text
System-Health-Monitor/
│
├── system_health_monitor.sh
│
├── health_reports/
│   ├── health_report_YYYYMMDD_HHMMSS.txt
│   └── health_report_YYYYMMDD_HHMMSS.html
│
├── alerts/
│   └── alerts_YYYYMMDD_HHMMSS.txt
│
└── README.md
```

*The directory structure above represents the intended report organization; adjust it to match your actual repository.*

### Report Formats

**TXT Report:** Contains detailed system diagnostics in a readable text format.

**HTML Report:** Provides a browser-friendly presentation of system health information.

**Alert Report:** Stores alert-related information generated during monitoring.

---

## 🔐 Security Monitoring

The project performs several basic security checks, including:

- Failed login attempt checks.
- Root SSH login configuration checks.
- Firewall status checks.
- Suspicious process checks.
- World-writable file checks.
- Antivirus availability checks.

These checks provide basic visibility into the system's security configuration.

**Note:** This is a basic security-checking feature, not a replacement for a professional vulnerability scanner, antivirus solution, or security information and event management (SIEM) platform.

---

## 🚀 Future Improvements & Roadmap

The current project establishes a foundation for more advanced infrastructure monitoring.

My future goal is to transform this basic monitoring script into a more intelligent, automated and scalable DevOps monitoring solution.

### Phase 1: Advanced Monitoring

- Real-time CPU and memory monitoring.
- Configurable resource thresholds.
- Improved disk-space alerts.
- Better service failure detection.
- Historical performance tracking.

### Phase 2: DevOps Integration

- Docker container monitoring.
- Kubernetes cluster monitoring.
- Prometheus metrics integration.
- Grafana monitoring dashboards.
- Automated monitoring using Cron jobs and systemd timers.
- CI/CD pipeline integration using Jenkins or GitHub Actions.

### Phase 3: Cloud Infrastructure Monitoring

- AWS EC2 instance monitoring.
- CloudWatch integration.
- Remote Linux server monitoring through SSH.
- Centralized monitoring for multiple servers.
- Automated infrastructure health reporting.

### Phase 4: AI-Powered Monitoring

- Machine-learning-based anomaly detection.
- Intelligent resource usage predictions.
- Early detection of unusual system behavior.
- Automated incident classification.
- Predictive infrastructure maintenance.
- AI-assisted troubleshooting recommendations.

### Long-Term Vision

To evolve this project into an intelligent infrastructure monitoring platform capable of monitoring multiple Linux servers, detecting anomalies, generating alerts and supporting proactive infrastructure management.

---

## 🎓 What I Learned From This Project

Through this project, I gained practical experience in:

- Linux system administration.
- Bash scripting and automation.
- Linux process and resource management.
- CPU, RAM and disk monitoring.
- Network diagnostics.
- Linux service management.
- Basic security auditing.
- Log file analysis.
- HTML and TXT report generation.
- Troubleshooting real-world Linux permission issues.

This project helped me understand how Linux system administration concepts can be converted into practical automation tools.

---

## 👨‍💻 Project Information

**Project Name:** Linux System Health Monitor

**Category:** Linux Administration | DevOps | System Monitoring

**Operating System:** Red Hat Enterprise Linux 10

**Programming Language:** Bash Shell Scripting

**Project Type:** Automation and System Monitoring

**Developer:** [Your Name]

**GitHub:** [Your GitHub Profile]

---

## ⭐ Conclusion

The Linux System Health Monitor project demonstrates how Bash scripting and Linux system administration can be combined to automate essential infrastructure monitoring tasks.

It provides a foundation for understanding server health, resource utilization, security checks, service management and automated reporting.

This is not just a system monitoring script; it is a starting point toward building scalable, automated and intelligent infrastructure monitoring solutions.

**My objective is to continuously improve this project by integrating modern DevOps tools, cloud technologies and AI-driven monitoring capabilities.**

---

⭐ If you find this project useful, consider giving it a star!


