# Penetration Testing Project

## Project Details

```bash
Project Type: Penetration Testing & Vulnerability Assessment

Client Name: Mediroza General Hospital

Target: https://medirozahospital.com

Scope: Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report.

Rules: Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope.

Authorization: The client has provided written authorisation to conduct security testing on their web infrastructure.

Timeline: 5 days. Work independently. Do not discuss findings with other participants until the reveal session.
```

### Project Milestones — Overview

**M1**

Initial Access
Attack the website and retrieve 3 confidential patient PDF lab reports.

- Check the robots file to find hidden folders on the target.

```bash
curl https://medirozahospital.com/robots.txt
```

![curl](./img/curl.JPG)

- Find the login page: The robots file told us a /patient folder exists. Opening it in the browser reveals a login page, which is a common entry point to test.

```bash
https://medirozahospital.com/patient/login.php
```

![portal](./img/homepage.JPG)

- Username enumeration:
Username enumeration means the application reveals whether a username exists or not through its error messages. A secure login should always show the same message regardless of which field is wrong.

Try a fake username with any password: username: bob password: test123

![failed-test](./img/failed-details.JPG)

Now try admin: username: admin password: test123

![failed-test](./img/admin-trail.JPG)

**Note:** The above screenshot confirms 'admin' is a user but we have an incorrect password while the other user inputted is not found.

- Test for SQL injection: SQL injection is a vulnerability where the application places user input directly inside a database query. A single quote breaks the query syntax and causes the database to throw an error, which tells us the field is injectable.

Type a single quote in the username field: username: admin' password: test123

![sql](./img/sql.JPG)

The database error confirms the login is vulnerable to SQL injection.

- Bypass the login: The payload admin' -- works by breaking out of the query string with a quote, then using -- to comment out everything after it, including the password check. The database then matches admin with no password condition.

username: admin' -- password: anything

![by-pass](./img/bypass.JPG)

- Download the 3 reports.

![by-pass](./img//download.jpg)

**M2**

Data Extraction
Crack the encryption on all 3 retrieved files.

- Get the hash of each PDF: Open the Networkwalks Hash Calculator and upload each PDF one by one.

```bash
https://networkwalks.com/hash-calculator/
```

![Hash-calculator](./img/hash-calc.JPG)

Copy the hash it gives you. It starts with $pdf$.

- Crack reports 1 and 2: Open the Networkwalks Password Cracker, paste the hash and press Start Cracking with the built-in list.

```bash
https://networkwalks.com/password-cracker/
```

![password-cracker](./img/password-cracker.JPG)

![copy](./img/copy-password.JPG)

![paste](./img/pat-1.JPG)

![crack-2](./img/crack-2.JPG)

- Crack report 3: Run report 3 with the built-in list first.

![crack-3](./img/crack-3.JPG)

- Switch the wordlist to the JTR list your instructor gave you and run again.

![jtr-crack-3](./img/jtr-crack-3.JPG)

![select-file](./img/select-file.JPG)

![jtr](./img/jtr.JPG)

**Note:** When one wordlist fails, think about why and try a bigger one. Real attackers keep several wordlists for exactly this reason.

- Keep an unlocked copy of report 3: qpdf is a command line tool that can decrypt a password protected PDF and save a clean copy. You need an unlocked copy so tha t metadata analysis tools can read all the file properties in the next milestone.

```bash
qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
```

![qpdf](./img/qpdf.JPG)

![doc](./img/doc.JPG)

**M3**

Attack (cracking)
Find staff salaries and shareholder details of the hospital.

- Deep Reconnaissance: Read the metadata

Metadata is hidden information stored inside a file, such as who created it, when, and with what software. exiftool is a command line tool that reads and displays all metadata fields from any file type including PDFs.

Run exiftool on the unlocked report 3. A locked PDF only shows Encryption, so you must unlock it first.

```bash
exiftool report3_open.pdf
```

![exiftool](./img/exiftool.JPG)

```bash
KEY FIELDS IN THE OUTPUT
Author     :   j.malik
Comments   :   DB backup moved to /old before site migration, do not delete
Someone from IT left a note inside the PDF pointing to a forgotten backup folder on the server.
```

- Confirm from robots.txt: Both the metadata clue and the robots file point to /old. Either path leads to the same place.

- Open the old folder: Directory listing is a misconfiguration where a web server shows the contents of a folder like a file browser when no index page exists. This exposes files that should not be publicly visible.

```bash
https://medirozahospital.com/old/
```
![index](./img/index.JPG)

Directory listing is enabled. The backup file is visible.

mediroza_db_backup_2019.sql

Download it.

```bash
wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql
```

![downloads](./img/downl.JPG)

![sql-file](./img/me-sql.JPG)

- Read the data with ChatGPT:

A .sql file is a database backup in raw text format. It contains SQL commands used to recreate tables and insert data. The format is readable but dense. AI tools like ChatGPT can convert it into a clean human readable table instantly.

1. Open the file in a text editor. Copy the INSERT INTO `staff` rows and send to ChatGPT with this prompt.

```bash
Present this SQL data as a readable table showing name, job title, department and monthly salary.
```

```bash
## Medi-Roza Hospital – Staff Directory

| No. | Name | Job Title | Department | Monthly Salary (ZAR) |
|---:|---|---|---|---:|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | R138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | R152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | R160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | R132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | R128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | R74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | R96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | R32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | R58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | R46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | R34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | R33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | R35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | R42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | R61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | R26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | R44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | R43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | R41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | R35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | R130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | R118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | R48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | R135,000 |
| 25 | David Smith | Facilities Manager | Operations | R52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | R29,000 |
| 27 | James Wilson | Security Supervisor | Operations | R27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | R19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | R38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | R21,000 |

### Staff Summary

- **Total Employees:** 30
- **Total Monthly Payroll:** R1,967,000
- **Currency:** South African Rand (ZAR)
```

![staff](./img/staff.JPG)

2. Then copy the INSERT INTO `shareholders` rows and send with this prompt.

```bash
Present this SQL data as a readable table showing shareholder name, share percentage and share class.
```

![shareholder](./img/shareholder.JPG)

```bash
## Medi-Roza Hospital – Shareholder Register

| No. | Shareholder Name | Share Percentage | Share Class |
|---:|---|---:|---|
| 1 | Dr. Rajesh Naidoo | 18.00% | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15.00% | Ordinary |
| 3 | Dr. Johan van der Merwe | 12.00% | Ordinary |
| 4 | Reddy Family Trust | 11.00% | Ordinary |
| 5 | Thabo Molefe | 10.00% | Ordinary |
| 6 | Sarah Botha | 9.00% | Ordinary |
| 7 | Dr. Ahmed Kara | 8.00% | Preferential |
| 8 | Naledi Zulu | 7.00% | Ordinary |
| 9 | Michael Roberts | 6.00% | Ordinary |
| 10 | Dr. Vikram Chetty | 4.00% | Preferential |
| | **Total** | **100.00%** | |
```

- Connect the clue back to the staff table: A good pentest report does not just show findings in isolation. It traces the full chain so the client understands how one weakness led to another.

Find Jameel Malik in the staff table. His email is j.malik, the same name that appeared as the Author field in the PDF metadata. He is the IT Systems Administrator who moved the backup and left the note inside the file. The trail is complete.

![exiftool](./img/exiftool.JPG)

**M4**

Pentest Report
Write a professional penetration testing report for the client.

**Penetration Testing Report**

1. Findings Summary

```bash
## Vulnerability Assessment Summary

| No. | Vulnerability | Location | Risk |
|---:|---|---|---|
| 1 | Username enumeration on login page | `patient/login.php` | Medium |
| 2 | SQL injection login bypass | `patient/login.php` | Critical |
| 3 | Encrypted PDFs accessible after login bypass | `patient/reports/` | High |
| 4 | Weak PDF passwords crackable with a wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing enabled | `old/` | Critical |
| 7 | Confidential staff salaries and shareholder data in plain text | `old/mediroza_db_backup_2019.sql` | Critical |
```


**Recommendations and Remediation**

-  Username enumeration: Show the same error message for a wrong username and a wrong password. Never reveal which one failed.
-  SQL injection: Use parameterised queries or prepared statements. Never build SQL queries using raw user input.
-  PDF access control: Store PDFs outside the web root or behind proper access controls. Use strong unique passwords per file.
-  PDF metadata: Strip all metadata from patient files before distributing. Use 'exiftool -all= filename.pdf' to clean files.
-  Directory listing and backup exposure: Disable directory listing on all folders. Remove or relocate old backup files. Never store database backups in a public web folder.

