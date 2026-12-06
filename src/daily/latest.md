# 今日日报
# 🤖🔒 AI+安全日报 | 2026-12-07

> 今日共收录 **10** 条，AI+安全领域重要动态速览

---

### ⚠️ 1. CVE-2026-144446 [HIGH 7.8] 🔬

bitproto before 1.3.3 contains a code injection vulnerability that allows attackers to inject code into generated sources by embedding double quotes in .bitproto string constants. Attackers can supply a crafted schema whose constant closes the literal in the generated _bp.py module, executing Python

> **来源**: [CVE-2026-144446 [HIGH 7.8] 🔬](https://nvd.nist.gov/vuln/detail/CVE-2026-144446)  CVSS 7.8 HIGH · #NVD · #漏洞

### ⚠️ 2. CVE-2026-144451 [HIGH 7.8]

VIP (vip-hci) through 2.1.2 contains an unsafe deserialization vulnerability in Saveable.load that allows attackers to execute code by supplying crafted .npz files loaded with allow_pickle enabled. Attackers can embed a pickle __reduce__ payload in the _vip_object member that runs before class-name 

> **来源**: [CVE-2026-144451 [HIGH 7.8]](https://nvd.nist.gov/vuln/detail/CVE-2026-144451)  CVSS 7.8 HIGH · #NVD · #漏洞

### ⚠️ 3. CVE-2026-144450 [HIGH 7.8]

galpy through 1.12.2 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying a crafted pickle file loaded via the savefilename argument. Attackers can provide a malicious shared plot cache that plotPotentials, plotRotcurve, or similar functions unpickle 

> **来源**: [CVE-2026-144450 [HIGH 7.8]](https://nvd.nist.gov/vuln/detail/CVE-2026-144450)  CVSS 7.8 HIGH · #NVD · #漏洞

### ⚠️ 4. CVE-2026-144449 [HIGH 7.8]

NNPDF EKO through 0.15.8 contains a path traversal vulnerability in EKO.read that allows attackers to write files outside the extraction directory via symbolic link tar members. Attackers can supply a crafted EKO tarball whose safe_extractall check ignores link targets, planting files like usercusto

> **来源**: [CVE-2026-144449 [HIGH 7.8]](https://nvd.nist.gov/vuln/detail/CVE-2026-144449)  CVSS 7.8 HIGH · #NVD · #漏洞

### 📰 5. OpenAI, Anthropic say their nonpublic cryptography research presents no ‘immediate threat to the public’

The joint statement strongly suggests that a cryptography apocalypse is not imminent, but the companies still recommended faster post-quantum migration. The post OpenAI, Anthropic say their nonpublic cryptography research presents no ‘immediate threat to the public’ appeared first on CyberScoop.

> **来源**: [OpenAI, Anthropic say their nonpublic cryptography research presents no ‘immediate threat to the public’](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/)  #CyberScoop

### 📰 6. AI-Powered Attacker Bombards Perplexity with 48,000 Requests in Just 13 Minutes

An attacker targeted Perplexity’s infrastructure using Cairn, an AI-driven offensive tool

> **来源**: [AI-Powered Attacker Bombards Perplexity with 48,000 Requests in Just 13 Minutes](https://www.infosecurity-magazine.com/news/attacker-bombards-perplexity-ai/)  #Infosecurity Magazine

### 📰 7. House Dems foreshadow an aggressive tone on AI, regulation

While Democrats signal a desire for new security guardrails on AI companies in response to agentic hacks, Republicans complain the feds aren’t enforcing laws already on the books. The post House Dems foreshadow an aggressive tone on AI, regulation appeared first on CyberScoop.

> **来源**: [House Dems foreshadow an aggressive tone on AI, regulation](https://cyberscoop.com/house-democrats-ai-regulation-agentic-hacks-hearing/)  #CyberScoop

### 📰 8. DevGating PyPI Malware Hides Until it Reaches Developers

PyPI malware campaign hides its payload until a developer's own dependencies unlock it

> **来源**: [DevGating PyPI Malware Hides Until it Reaches Developers](https://www.infosecurity-magazine.com/news/devgating-pypi-malware-devs/)  #Infosecurity Magazine

### 📰 9. CyberStrikeAI Used to Compromise ISP and Access Customer Data in Minutes

Microsoft assessed that the AOF CyberStrikeAI sped up the operation and allowed attackers to adapt quickly during an attack on an Internet Service Provider

> **来源**: [CyberStrikeAI Used to Compromise ISP and Access Customer Data in Minutes](https://www.infosecurity-magazine.com/news/cyberstrikeai-isp-customer-data/)  #Infosecurity Magazine

### 📰 10. How to charm your CFO on cybersecurity ROI

Proving the ROI of cybersecurity investments has long been a challenge for security leaders. Unfortunately, some industry observers say, that problem appears to be getting worse. According to KPMG, barely a third of enterprise CISOs “have confidence in demonstrating cybersecurity investment ROI to t

> **来源**: [How to charm your CFO on cybersecurity ROI](https://www.csoonline.com/article/4250537/how-to-charm-your-cfo-on-cybersecurity-roi.html)  #CSO Online

---

> 📮 本日报由 AI 自动生成，仅供参考。数据来源：RSS 聚合 + arXiv + NVD。
