# PENETRATION TESTING AND ETHICAL HACKING

## PROJECT MODULE 1

### FOOTPRINTING & RECONNAISSANCE ATTACKS WITH MULTIPLE KALI TOOLS

**INTRODUCTION**

Reconnaissance (also called as footprinting) is the first step in any real attack or security test. Before touching a target, an attacker quietly collects as much public information about it as possible. This includes who owns the domain, its real IP address, the hosting provider, the web technologies it runs, its DNS and mail records, and whether a firewall is protecting it. All of this comes from information the target has already made public, so the target never even knows it is being studied. This is why recon is powerful and very hard to detect.

### PROJECT TASKS

In this lab you will footprint the live website networkwalks.com using six built-in Kali Linux tools: whois, whatweb, nslookup, curl, wafw00f and dnsrecon. Each tool reveals a different piece of the target, and together they build a full profile of it. The information you gather here is the foundation for everything that follows. In the next projects/tasks you will use these same findings to plan your scanning and your attacks, because you cannot attack what you have not first understood. Record every output carefully, as you will need it for your final report.

**Task 1: Run whois to find the domain registration details**

Open a terminal in Kali Linux & run this command:

```bash
whois networkwalks.com
```
![whois](./img/FP/whois.JPG)

whois reveals the registrar, registration and expiry dates, and name servers. Here the name servers point to HostGator, so an attacker instantly learns the hosting provider. Registration dates and abuse contacts help with social engineering and planning.

**Task 2: Run whatweb to fingerprint the web technologies**

Open a terminal in Kali Linux & run this command:

```bash
whatweb networkwalks.com
```
![whatweb](./img/FP/whatweb.JPG)

whatweb exposes the exact software and versions (here Wordpress 7.0.4 and WP Download Manager 3.3.58). An attacker looks these versions up in vulnerability databases to find known exploits. It also leaks the server IP and an email address.

**Task 3: Run nslookup to resolve the domain to its IP address**

Open a terminal in Kali Linux & run this command:

```bash
nslookup networkwalks.com
```
![nslookup](./img/FP/nslookup.JPG)

nslookup turns a domain name into its real IP address (192.232.216.135). Knowing the IP lets an attacker scan the server directly, look up other sites on the same IP, and map the target's infrastructure.

**Task 4: Run curl -I to read the HTTP response headers** 

Open a terminal in Kali Linux & run this command:

```bash
curl -I https://networkwalks.com
```

![curl](./img/FP/curl.JPG)

HTTP headers leak the web server, caching stack and hidden endpoints (here the WordPress REST API at /wp-json/). Attackers read headers to fingerprint the stack and find entry points without even loading the full page.

**Task 5: Run wafw00f to detect a Web Application Firewall** 

Open a terminal in Kali Linux & run this command:

```bash
wafw00f networkwalks.com
```
![wafw00f](./img/FP/wafw00f.JPG)

wafw00f tells an attacker if a firewall is watching. Here the site sits behind ModSecurity (SpiderLabs). Knowing a WAF is present shapes the whole attack: naive attempts will be blocked or logged, so the attacker must adapt or try to bypass it.

**Task 6: Run dnsrecon to enumerate all DNS records**

Open a terminal in Kali Linux & run this command:

```bash
dnsrecon -d networkwalks.com
```

![dnsrecon](./img/FP/dnsrecon.JPG)

**WHY FOOTPRINTING MATTERS?**

Reconnaissance is the first stage of every real attack. Before touching a target, an attacker quietly builds a complete profile of it using only public information, exactly the tools in this task. whois and DNS tools (nslookup, dnsrecon) reveal who owns the domain, its real IP address, its hosting provider and its mail servers. whatweb and curl fingerprint the exact software and versions running, which an attacker matches against known vulnerabilities. wafw00f warns them whether a firewall is watching, so they know how careful to be.
None of these tools attack the target. They only read what is already public, which is exactly why footprinting is so powerful and so hard to detect. The more an organization leaks, the easier every later stage of the attack becomes. This is also why defenders run the same tools on themselves: to see what an attacker would see, and to reduce it.


## PROJECT MODULE 2

### FOOTPRINTING & RECONNAISSANCE ATTACKS WITH GOOGLE HACKING DATABASE

**INTRODUCTION**

GHDB (Google Hacking Database) is a large collection of ready-made search queries called Google dorks. These dorks use normal Google search operators in clever ways to pull out sensitive information that a website has accidentally left public, such as exposed camera feeds, open directories, login pages, config files and documents. GHDB was built for pentesters and security researchers so they can find and fix these leaks, and it is hosted on www.exploit-db.com.

### PROJECT TASKS

In this module you will use GHDB dorks to footprint real targets through Google alone, without ever touching the target directly. You will search for live exposed devices and public files, open and verify each result, and record what you find along with the exact dork you used. Save every finding carefully, as you will need it for your final report.

**Task 1:** Find 10x live vulnerable security camera links that are exposed &  accessible from Internet. List them in below table along with their relevant dork that you have used. Do not depend only on GHDB Exploit-DB. Use other ways to find dorks if GHDB is unable to give you 10 links.

- Open www.exploit-db.com

![exploit](./img/GHDB/exploit.JPG)

- Click on GHDB from the left-side menu.

![menu](./img/GHDB/menu.JPG)

- Search for the term "cam".

![cam](./img/GHDB/cam.JPG)

- Copy the dorks one by one.

![dorks](./img/GHDB/dorks.JPG)

- Open google.com & search the dork in it.

![search](./img/GHDB/google-search.JPG)

- Open the links one by one & list down after checking one by one.

![webcamxp](./img/GHDB/webcamxp.JPG)

![webcamxp](./img/GHDB/cam-1.JPG)

**Task 2:** Find 10x listings which contain downloadable mathematics ebooks in PDF 
format. Do not depend only on GHDB Exploit-DB. Use other ways to find dorks if 
GHDB is unable to give you 10 links.

- Open google.com & search the dork in it.

![dork](./img/GHDB/pdf.JPG)

- Open the listings one by one & check which ones have required Mathematics PDF ebooks.

![dork](./img/GHDB/math.JPG)

### WHY GHDB MATTERS IN FOOTPRINTING?

Reconnaissance is the first stage of every real attack. Before touching a target, an attacker quietly builds a full picture of it using only public information, and Google is one of the richest sources of that information. Google constantly crawls and indexes almost everything a website exposes, so an attacker often does not need any special tool, just the right search. This is where GHDB becomes powerful. Its dorks turn ordinary Google into a precise recon tool that surfaces exposed cameras, open folders, backup files, login portals and leaked documents that owners never meant to publish. Because all of this comes straight from Google, the target is never contacted and never knows it is being studied, which makes GHDB one of the quietest and hardest to detect forms of footprinting.
The same dorks that an attacker uses to find weaknesses are also used by defenders to search their own domains, so they can discover what they are leaking and lock it down before someone else finds it. The lesson is simple: the less an organization exposes to Google, the smaller its attack surface becomes.

## PROJECT MODULE 3

### FOOTPRINTING WITH MALTEGO

### PROJECT TASKS

**Task1:** Download & install Maltego on a Windows Computer.

- Open the website https://maltego.com and download Maltego.

![homepage](./img/maltego/homepage.JPG)

![download](./img/maltego/dwn.JPG)

- Run Maltego setup & install it.

![extract](./img/maltego/open.JPG)

![terminal](./img/maltego/terminal.JPG)

![Create-file](./img/maltego/create-file.JPG)

![Install](./img/maltego/install.JPG)

- Install Java 21

```bash
sudo apt update
sudo apt install openjdk-21-jre -y
```

![Update](./img/maltego/update.JPG)

![Install-java](./img/maltego/install-java.JPG)

- Configure Maltego to use Java 21

![edit](./img/maltego/edit.JPG)

```bash
grep jdkhome ~/.maltego/v4.14.1/etc/maltego.conf
```
![Nano](./img/maltego/nano-.JPG)

- Start Maltego.

```bash
Maltego
```

- Run Maltego after installation & complete the configuration

![Maltego-installation](./img/maltego/maltego.JPG)

![Maltego-installation](./img/maltego/maltego-next.JPG)

![Configure](./img/maltego/configure-maltego.JPG)

![Browse-link](./img/maltego/browse-link.JPG)

![Load](./img/maltego/loading-link.JPG)

![login](./img/maltego/login.JPG)

![login](./img/maltego/login-details.JPG)

![login](./img/maltego/password.JPG)

![login](./img/maltego/auth.JPG)

- The system will bring you back to Maltego after login in the browser (if it does not redirect automatically then click on the back button in Maltego setup & login again)



**Task2:** Find all email addresses related to the target organization 
domain networkwalks.com (with due permission).


## PROJECT MODULE 4

### FOOTPRINTING & RECONNAISSANCE ATTACKS WITH theHARVESTER

### PROJECT REVIEW

theHarvester is a footprinting tool which is used for gathering information of emails, sub-domains, hosts, employee names, open ports and banners from different public sources like search engines, PGP key servers and SHODAN computer database. It has been developed in Python. theHarvester comes pre-installed in Kali Linux. Simply, just start it using commands shown in this lab.

What we will do in this module?
In this module, we will learn how to gather the list of email IDs related to a target organization using theHarvester tool.

### PROJECT TASKS

1. Task 1: Find email IDs & sub-domains related to a target organization microsoft.com using the theHarvester tool in Kali Linux with Baidu. Set the limit of number of results to 1000.

- Open theHarvester tool in Kali Linux from the menu:

![theHarvester](./img/theharvester/theHarvester.JPG)

- Read the usage instructions & guidelines:

![guideline](./img/theharvester/guideline.JPG)

**Note:** Guideline shows that currently these sources are supported:
baidu, bevigil, bitbucket, brave, bufferoverun, builtwith, censys, certspotter, chaos, commoncrawl, criminalip, crtsh, dehashed, dnsdumpster, duckduckgo, fofa, fullhunt, github-code, git, haveibeenpwned, hudsonrock, hunter, hunterhow, intelx, leakix, leaklookup, netlas, onyphe, otx, pentesttools, projectdiscovery, rapiddns, robtex, rocketreach, securityscorecard, security, subdomaincenter, subdomainfinderc99, thc, threatcrowd, tomba, urlscan, venacus, virustotal, waybackarchive, whoisxml, windvane, yahoo, zoomeye

- In the terminal windows, type below command to start theHarvester & search for the required detail using Baidu:

```bash
theHarvester -d microsoft.com -l 1000 -b baidu
```
![file](./img/theharvester/file.JPG)

Here -d is the target domain, -l limits the number of results, and -b sets the data source. theHarvester then extracts the details and shows them on screen. Scroll down to see the emails and hosts.

- Save the output in a text file.

2. Task 2: Find email IDs & sub-domains related to a target organization microsoft.com using the theHarvester tool in Kali Linux with all sources. Set the limit of number of results to 50.

- Open a new terminal window in Kali Linux:

![kali-linux](./img/theharvester/kali.JPG)

- In the terminal windows, type below command to start theHarvester & search for the required detail using all:

```bash
theHarvester -d microsoft.com -l 50 -b all
```

![all](./img/theharvester/test.JPG)

- Save the output in a text file.

WHY FOOTPRINTING WITH THEHARVESTER MATTERS?

theHarvester collects emails, sub-domains and hosts from dozens of public sources without ever touching the target directly. Each harvested email is a possible target for phishing and password attacks. Each sub-domain is another door into the organization that a defender may have forgotten about. Because the tool only reads public data, the target never knows it is being studied, which is exactly why this kind of passive recon is so powerful and so hard to detect. Defenders run the same tool on themselves to see what an attacker would see, and then reduce what they leak.


## PROJECT MODULE 5

### NETWORK SCANNING WITH ZENMAP

### PROJECT REVIEW

Zenmap is the official GUI version of Nmap which can be used on Windows PC. It is a security scanner software tool which is used by Cybersecurity professionals & Hackers. It is a multi-platform (Linux, Windows, Mac OS X, BSD, etc.) free and open source application which aims to make Nmap easy for beginners to use while providing advanced features for experienced Nmap users. Frequently used scans can be saved as profiles to make them easy to run repeatedly.

### PROJECT TAASKS

1. Task1: Download & install Zenmap from official website on your Windows PC 

- Download & install Zenmap from official website on your Windows PC: 

```bash
https://nmap.org/download.html
```

![download](./img/zemap/download-nmap.JPG)

- Run the setup file after download & follow as in below:

![install](./img/zemap/nmap-install.JPG)

![install](./img/zemap/next.JPG)

![install](./img/zemap/install.JPG)

![install](./img/zemap/complete.JPG)

![install](./img/zemap/create-shortcut.JPG)

![install](./img/zemap/finish.JPG)

2. Task2: Find your local IP address & your LAN subnet

- Find your local IP address & your LAN subnet: Open CMD & run ipconfig command to find your PC’s local IP address & your local LAN subnet:

![ipconfig](./img/zemap/ipconfig.JPG)


Task3     Find the list of live hosts/PC’s in your IP subnet

- Find the list of live hosts/PC’s in your IP subnet:
Open Zenmap, input the local LAN subnet & select Ping Scan to find the list of live hosts in your subnet: 

![scan](./img/zemap/scan.JPG)

4. Task4: How many hosts are live in your subnet?


5. Task5: What are the IP addresses of the live hosts?


6. Task6: What are the MAC addresses of the live hosts?


7. Task7: Display & save the output topology in PDF Format on your desktop