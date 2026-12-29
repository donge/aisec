# 今日日报
# 🤖🔒 AI+安全日报 | 2026-12-30

> 今日共收录 **10** 条，AI+安全领域重要动态速览

---

### ⚠️ 1. CVE-2026-160397 [HIGH 7.5] 🔬

Expr before 1.18.2 contains an allocation of resources without limits vulnerability in the toJSON, string and flatten builtins that allows attackers to bypass the VM memory budget. Attackers can submit sub-kilobyte expressions that repeatedly nest the same array, forcing exponentially large serializ

> **来源**: [CVE-2026-160397 [HIGH 7.5] 🔬](https://nvd.nist.gov/vuln/detail/CVE-2026-160397)  CVSS 7.5 HIGH · #NVD · #漏洞

### ⚠️ 2. CVE-2026-160396 [HIGH 7] 🔬

Charmbracelet Crush before 1.2.0 contains an argument injection vulnerability in the bash tool auto-approval logic in internal/agent/tools/safe.go that checks git grep flags before shell glob expansion. Attackers controlling a repository can commit a file whose name expands to a -O<command> option, 

> **来源**: [CVE-2026-160396 [HIGH 7] 🔬](https://nvd.nist.gov/vuln/detail/CVE-2026-160396)  CVSS 7 HIGH · #NVD · #漏洞

### 📰 3. Citrix cloud breach exposes customer data, triggers widespread credential reset warning

Attackers have breached production environment of Citrix Endpoint Management cloud service and stolen customer data, including potentially sensitive authentication information. Citrix is now urging customers to rotate credentials to mitigate risks. The intrusion occurred on December 24 and exploited

> **来源**: [Citrix cloud breach exposes customer data, triggers widespread credential reset warning](https://www.csoonline.com/article/4265519/citrix-cloud-breach-exposes-customer-data-triggers-widespread-credential-reset-warning.html)  #CSO Online

### 📰 4. The Worst Hacks of 2026

Secret AI agent breaches! US water utilities under attack! The fridges! Here are the biggest digital threats of the year.

> **来源**: [The Worst Hacks of 2026](https://www.wired.com/story/the-worst-hacks-of-2026/)  #Wired Security

### ⚠️ 5. CVE-2026-160395 [HIGH 7.2]

Cronicle through 0.9.150 contains an improper link resolution vulnerability in job log handling in lib/engine.js and lib/job.js that allows users running Run as User plugins to escalate privileges via symlinks. Attackers can replace the world-writable JOB_LOG file with a symlink so the root daemon c

> **来源**: [CVE-2026-160395 [HIGH 7.2]](https://nvd.nist.gov/vuln/detail/CVE-2026-160395)  CVSS 7.2 HIGH · #NVD · #漏洞

### ⚠️ 6. CVE-2026-160393 [HIGH 7.3]

Sdcb Chats before 1.17.1.811 contains a stored cross-site scripting vulnerability in FileController.cs that allows authenticated basic-role users to serve malicious HTML via client-supplied Content-Type. Attackers can upload an HTML file served inline without nosniff or CSP, stealing localStorage se

> **来源**: [CVE-2026-160393 [HIGH 7.3]](https://nvd.nist.gov/vuln/detail/CVE-2026-160393)  CVSS 7.3 HIGH · #NVD · #漏洞

### 📰 7. Hackers made off with Google’s AI code, company says in SEC disclosure

Attackers in the holiday heist made off with copies of Gemini 4 Hydrogen and Gemini 4 Carbon, Google said. The post Hackers made off with Google’s AI code, company says in SEC disclosure appeared first on CyberScoop.

> **来源**: [Hackers made off with Google’s AI code, company says in SEC disclosure](https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/)  #CyberScoop

### 📰 8. In 2027, the hardest part of remediation will be the fix itself

AI is accelerating the discovery of software flaws, but fixing them inside interconnected dependencies and rapidly growing AI model supply chains will pose the real challenge for security teams in 2027. The post In 2027, the hardest part of remediation will be the fix itself appeared first on CyberS

> **来源**: [In 2027, the hardest part of remediation will be the fix itself](https://cyberscoop.com/2027-software-vulnerability-remediation-ai-supply-chain-sonatype-op-ed/)  #CyberScoop

### 📰 9. Following outcry, Anthropic removes encrypted ‘fingerprinting’ feature for user devices

As cyber and privacy experts questioned the breadth of information being collected on users, Anthropic apologized and said it’s deleting the data. The post Following outcry, Anthropic removes encrypted ‘fingerprinting’ feature for user devices appeared first on CyberScoop.

> **来源**: [Following outcry, Anthropic removes encrypted ‘fingerprinting’ feature for user devices](https://cyberscoop.com/anthropic-removes-system-fingerprinting-check-claude-apps-apology/)  #CyberScoop

### 📰 10. Hackers breached Citrix’s cloud service for managing work devices

The company says customers should assume their stored credentials, keys, and certificates are compromised, and replace them. The post Hackers breached Citrix’s cloud service for managing work devices appeared first on CyberScoop.

> **来源**: [Hackers breached Citrix’s cloud service for managing work devices](https://cyberscoop.com/citrix-endpoint-management-cloud-breach-cve-2026-90436-apache-axis/)  #CyberScoop

---

> 📮 本日报由 AI 自动生成，仅供参考。数据来源：RSS 聚合 + arXiv + NVD。
