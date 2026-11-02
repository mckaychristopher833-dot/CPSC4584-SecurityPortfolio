# Week 9: SQL Injection Attempt on Appointment Scheduling System
**Course:** CPSC 4584 | Special Topics in Information Security  
**Date:** October 26, 2026  
**Analyst:** Christopher McKay
**Case ID:** SQLI-2026-1024-001  

---

## Incident Summary

Between 2:14 AM and 3:01 AM on October 24, 2026, six anomalous search strings were submitted to the patient appointment lookup field at `schedule.maplewoodhealth.org` over a 47-minute attack window[cite: 1]. The activity escalated from ordinary baseline searches and syntax probes to structured column-shape testing and a targeted `UNION SELECT` statement seeking sensitive Patient Health Information (PHI).

---

## SQL Injection Log Analysis

| Entry | Time | Decoded Input | Type | Severity |
|-------|------|---------------|------|----------|
| 1 | 02:14:07 | Johnson | Benign Input | Info |
| 2 | 02:14:52 | ' | Quote Probe | Medium |
| 3 | 02:18:31 | Smith' -- | Comment Syntax Test | High |
| 4 | 02:23:14 | ' OR '1'='1 | Tautology Pattern | High |
| 5 | 02:48:39 | ' UNION SELECT NULL,NULL,NULL -- | UNION Injection Attempt | Critical |
| 6 | 03:01:22 | ' UNION SELECT patient_name,date_of_birth,ssn FROM patients -- | Targeted PHI Extraction Attempt | Critical |

---

## Attack Progression Summary

**Entry 1:** Establishes a benign baseline request using standard text without SQL syntax to confirm legitimate search behavior.  
**Entry 2:** Designed as an error-based probe using a single quote character to test if user input is unescaped and breaks SQL query syntax.  
**Entry 3:** Tests SQL comment syntax (`--`) to terminate the backend query and ignore subsequent developer-written conditions.  
**Entry 4:** Implements an always-true boolean tautology (`' OR '1'='1`) to bypass filtering and force the `WHERE` clause to evaluate to true[cite: 1, 6].  
**Entry 5:** Probes column count and compatible data types using `NULL` literals to shape the query before executing data extraction[cite: 1, 6].  
**Entry 6:** Appends a targeted `UNION SELECT` payload targeting explicit patient table columns (`patient_name`, `date_of_birth`, `ssn`)[cite: 1, 6]. Whether database records were successfully populated and returned remains unconfirmed from access logs alone[cite: 1, 6].

---

## Remediation Summary

**Primary application control:** Parameterized queries (prepared statements) must be implemented to compile SQL structure prior to execution, binding user inputs as literal string parameters to prevent syntax interpretation[cite: 1, 6].  
**Input handling:** Strict allow-list input validation must enforce expected formats and characters; however, it serves only as defense-in-depth and cannot replace parameterized queries due to validation edge cases[cite: 1, 6].  
**Database permissions:** The principle of least privilege must restrict the application database account to minimum required objects, revoking unnecessary access to sensitive tables like `patients`[cite: 1].  
**Detection and monitoring:** Deploying a Web Application Firewall (WAF) alongside centralized database audit logging will block malicious payloads and provide visibility into execution results[cite: 1, 6].

---

## Escalation Summary

Log evidence confirms that a targeted SQL injection progression reached the application, escalating to an attempt to extract patient SSNs and dates of birth[cite: 1, 6]. However, because access logs do not capture response bodies or row counts, actual data exfiltration remains unconfirmed[cite: 1, 6]. The Database Administrator (DBA) team must immediately review database query execution traces and audit logs to determine if rows were returned before privacy and legal counsel evaluate breach notification obligations[cite: 1].

---

## Query Parameter Inspection Log

### Terminal Entry 1 · Observe a Legitimate Search Parameter in an HTTP Request
* **Command:** `curl -s "https://httpbin.org/get?name=Johnson"`
* **Output:**
```json
{
  "args": {
    "name": "Johnson"
  }, 
  "headers": {
    "Accept": "*/*", 
    "Host": "httpbin.org", 
    "User-Agent": "curl/7.68.0"
  }, 
  "url": "[https://httpbin.org/get?name=Johnson](https://httpbin.org/get?name=Johnson)"
}
