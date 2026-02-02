## Overview

This project contains **performance testing and stress testing** of the web application using **Apache JMeter**. The goal is to evaluate the application’s performance under varying loads and identify bottlenecks.

---

## Project Structure

```
performance-testing/
│
├── jmeter/
│   ├── load_test.jmx       # Load testing plan for simulating 50-500 users
│   ├── stress_test.jmx     # Stress testing plan to identify max load capacity
│
├── reports/
│   ├── aggregate_report.png # Summary of metrics and test results
│   ├── summary_report.png   # Graphical representation of load & stress test
│
└── README.md
```

---

## Prerequisites

1. **Install JMeter**

   * Download Apache JMeter: [https://jmeter.apache.org/download_jmeter.cgi](https://jmeter.apache.org/download_jmeter.cgi)
   * Extract and add `bin/` folder to your PATH (optional, but recommended)
   * Verify installation:

     ```bash
     jmeter -v
     ```

2. **Java**

   * Apache JMeter requires **Java 8+**. Make sure Java is installed:

     ```bash
     java -version
     ```

---

## Running Tests

### 1. Load Test

* File: `jmeter/load_test.jmx`
* Simulates **50–500 users** performing a product search over **10 minutes** with gradual ramp-up.
* Steps to run:

  ```bash
  cd jmeter
  jmeter -n -t load_test.jmx -l ../reports/load_test_results.jtl
  ```
* Reports generated as `.png` in `reports/` folder.

### 2. Stress Test

* File: `jmeter/stress_test.jmx`
* Gradually increases load to identify **maximum capacity** before performance degradation.
* Steps to run:

  ```bash
  cd jmeter
  jmeter -n -t stress_test.jmx -l ../reports/stress_test_results.jtl
  ```

---

## Reports

## Reports
Generated reports are available in the `reports/` folder:

1. **Aggregate Report** (`aggregate_report.png`)  
   - Shows performance metrics such as average response time, throughput, and errors.

2. **Summary Report** (`summary_report.png`)  
   - Summarizes the overall test results in a single view.

---

## How to Run Tests
1. Open JMeter GUI:  
   ```bash
   ~/Downloads/apache-jmeter-5.6.3/bin/jmeter
