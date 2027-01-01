# 今日日报
# 🤖🔒 AI+安全日报 | 2027-01-02

> 今日共收录 **9** 条，AI+安全领域重要动态速览

---

### ⚠️ 1. CVE-2026-162151 [HIGH 7.1]

Streamystats 2.0.0 before 2.23.2 contains a missing authorization vulnerability that allows authenticated non-admin users to invoke server actions in lib/db/locations.ts without identity or role checks. Attackers can call functions like getUserLocationHistory() or resolveAnomaly() with another user'

> **来源**: [CVE-2026-162151 [HIGH 7.1]](https://nvd.nist.gov/vuln/detail/CVE-2026-162151)  CVSS 7.1 HIGH · #NVD · #漏洞

### ⚠️ 2. CVE-2026-162157 [HIGH 7.8]

BentoML 1.4.31 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 template that renders build-stage env names without newline normalization. Attackers can distribute a crafted Bento archive whose env name embeds a newline and RUN instruction, executing command

> **来源**: [CVE-2026-162157 [HIGH 7.8]](https://nvd.nist.gov/vuln/detail/CVE-2026-162157)  CVSS 7.8 HIGH · #NVD · #漏洞

### ⚠️ 3. CVE-2026-162155 [HIGH 7.8]

BentoML 1.4.31 and 1.4.36 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 template, which renders image.build_include entries without newline filtering. Attackers can distribute crafted Bento archives with newline-injected RUN instructions that execute duri

> **来源**: [CVE-2026-162155 [HIGH 7.8]](https://nvd.nist.gov/vuln/detail/CVE-2026-162155)  CVSS 7.8 HIGH · #NVD · #漏洞

### ⚠️ 4. CVE-2026-162152 [HIGH 7.4]

HasteHealth before 0.135.1 contains an improper restriction of excessive authentication attempts vulnerability in totp_verification_post() that lets attackers brute-force TOTP codes. Attackers who know a user's password can repeatedly submit six-digit codes in the same pending session to bypass two-

> **来源**: [CVE-2026-162152 [HIGH 7.4]](https://nvd.nist.gov/vuln/detail/CVE-2026-162152)  CVSS 7.4 HIGH · #NVD · #漏洞

### 📰 5. Redis Swaps Signing Key After Attack on Its Build Systems

Compromised GitHub tokens let an attacker run code on Redis build systems and copy customer backups

> **来源**: [Redis Swaps Signing Key After Attack on Its Build Systems](https://www.infosecurity-magazine.com/news/redis-signing-key-build-systems/)  #Infosecurity Magazine

### 📰 6. Oracle Patches Database Bug That Went Unnoticed Since 2002

An attacker with no database account could run commands on unpatched servers, Xint showed

> **来源**: [Oracle Patches Database Bug That Went Unnoticed Since 2002](https://www.infosecurity-magazine.com/news/oracle-database-bug-unnoticed/)  #Infosecurity Magazine

### 📰 7. Attacker Rigged Bex Log Redactor to Leak Cloud Secrets

A likely hijacked account let an attacker print a deployment platform's secrets into public logs

> **来源**: [Attacker Rigged Bex Log Redactor to Leak Cloud Secrets](https://www.infosecurity-magazine.com/news/bex-log-redactor-cloud-secrets-leak/)  #Infosecurity Magazine

### 📰 8. Crypto Attacks Triple to Hit $9bn in Losses

TRM Labs says hackers stole a record $9bn in cryptocurrency in 2026

> **来源**: [Crypto Attacks Triple to Hit $9bn in Losses](https://www.infosecurity-magazine.com/news/crypto-attacks-triple-to-hit-9bn/)  #Infosecurity Magazine

### 📰 9. Some encryption algorithms need to be mitigated ‘immediately,’ federal agencies warn

The call for action comes weeks after an earlier warning, with agencies this time listing specific algorithms that need faster migration. The post Some encryption algorithms need to be mitigated ‘immediately,’ federal agencies warn appeared first on CyberScoop.

> **来源**: [Some encryption algorithms need to be mitigated ‘immediately,’ federal agencies warn](https://cyberscoop.com/federal-agencies-warn-mitigate-encryption-algorithms-post-quantum-immediately/)  #CyberScoop

---

> 📮 本日报由 AI 自动生成，仅供参考。数据来源：RSS 聚合 + arXiv + NVD。
