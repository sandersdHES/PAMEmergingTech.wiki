# 2. Background and Motivation

## 2.1 Context

Privileged accounts—such as system administrators, database admins, and cloud root users—have elevated access rights that, if misused or compromised, can cause severe damage to an organization’s infrastructure, data, and reputation. In recent years, many high-profile breaches have been traced back to poor management of privileged credentials, including the use of static passwords, lack of session oversight, and insufficient access controls.

Traditional tools like Active Directory (AD) provide basic identity and access management but fall short when it comes to controlling, auditing, and protecting privileged access. For example, AD does not natively rotate administrator passwords, enforce Just-in-Time (JIT) access, or record privileged sessions.

This gap leaves organizations vulnerable to common attack techniques such as:

- **Credential dumping** (e.g., using tools like Mimikatz to extract passwords from memory)
- **Pass-the-Hash** attacks, where attackers use stolen NTLM hashes to authenticate without knowing passwords
- **Golden Ticket** attacks that forge Kerberos tickets to impersonate users
- **Shadow Admins**, or hidden accounts with excessive privileges that bypass standard oversight

## 2.2 A Brief History and Technical Evolution of Privileged Access Management (PAM)

Privileged Access Management (PAM) is a specialized area of cybersecurity that focuses on securing, controlling, and monitoring access to critical systems and sensitive data by users with elevated permissions—often referred to as “privileged accounts.” These accounts, such as system administrators, database admins, or cloud root users, have the power to bypass standard security controls. Because of their high level of access, they are frequent targets of both insider threats and external attacks.

To mitigate these risks, organizations rely on PAM tools that enforce strict controls over how privileged access is granted, used, and audited. The field of PAM has evolved significantly over the past two decades—driven by regulatory requirements, security breaches, and the rise of new technologies like cloud computing and DevOps. The following timeline outlines the major milestones in PAM's development and its growing role in modern cybersecurity.

### Early 2000s – Origins
- PAM emerges to fill gaps in Identity and Access Management (IAM).
- First tools focused on **password vaulting** for superuser accounts.
- **CyberArk** and similar vendors began offering secure password safes.
- Regulatory drivers: **SOX (2002)** and **PCI DSS (2004)**.
- Common features: password checkout, scheduled rotation, audit logs.

### Late 2000s – Session Management and Compliance
- PAM adds **proxy-based session management** and **MFA for admins**.
- **Insider threats** (e.g., Terry Childs, 2008) expose admin abuse risks.
- Regulations begin demanding **session recording** and individual accountability.
- **Application-to-application credential management** appears.

### 2010–2015 – Integration and Policy Enforcement
- PAM integrates with SIEMs, ticketing, and IAM tools.
- **Privileged Elevation & Delegation Management (PEDM)** expands.
- Features: fine-grained **policy-based access**, **contextual controls**, and **session termination**.
- Rise of **User Behavior Analytics (UBA/UEBA)** for admin behavior monitoring.

### 2015–2020 – Cloud and Zero Trust
- **Cloud-ready PAM** for AWS, Azure, Kubernetes, etc.
- **Just-In-Time (JIT)** and **ephemeral access** models gain popularity.
- Integration with **Zero Trust** architectures:
  - Enforce least privilege
  - Continuous verification
  - Eliminate standing admin accounts

### 2020s – AI, DevOps, and PAM Convergence
- **AI-driven threat detection** identifies anomalous admin behavior.
- PAM integrates into **DevOps pipelines** for secrets and script control.
- Focus on **non-human identities**, **API key management**, and **machine-to-machine access**.
- **Unified identity platforms** combine PAM and IAM.

### 2.2.5 Emerging Trends

| Trend                     | Description |
|--------------------------|-------------|
| Cloud-Native PAM         | Managing cloud consoles, containers, and dynamic workloads |
| Zero Standing Privilege  | JIT access with automatic expiration |
| DevOps Integration       | Secrets management for pipelines and automation |
| AI/ML in PAM             | Behavior-based anomaly detection |
| Unified Platforms        | Merging PAM, IAM, and secrets into one interface |

## 2.3 Why PAM Matters

As organizations become increasingly reliant on digital infrastructure, the importance of securing privileged access has never been greater. Privileged Access Management (PAM) plays a vital role in reducing the risk of catastrophic data breaches by ensuring that only the right individuals—or systems—have access to the most sensitive areas of an IT environment, and only when necessary.

Privileged accounts have expansive control: they can modify systems, access confidential data, disable security controls, and even create or delete user accounts. If compromised, these accounts become powerful tools for attackers to exploit. This makes them prime targets not just for external hackers, but also for malicious insiders or unintentional misuse.

PAM matters because it:

- **Reduces the Attack Surface**: By enforcing the principle of least privilege and removing always-on administrative rights, PAM minimizes the number of potential entry points for attackers.
- **Mitigates Insider Threats**: Through session recording, approvals, and behavioral analytics, PAM ensures accountability and visibility into privileged user activity.
- **Supports Regulatory Compliance**: Many industry regulations require strict control over privileged access, including audit trails and password policies.
- **Improves Operational Security**: PAM tools automate tasks like password rotation, session management, and just-in-time access provisioning, reducing human error and improving workflow security.
- **Enables Zero Trust Security**: PAM aligns with Zero Trust Architecture by treating every request for elevated access as untrusted until verified with contextual information and real-time risk assessment.

In short, PAM is not just a technical tool—it is a strategic security pillar that protects an organization’s most valuable assets. Without it, even the best perimeter defenses can be undone by a single compromised privileged credential.

The following real-world incidents further highlight the dangers of non-managed privileged access and demonstrate why PAM is no longer optional—it is essential.

## 2.4 Some privileged access incidents

To understand why privileged access remains a key problematic in today's IT ecosystem, let's go through recent incidents highlighting the potential threats and consequences of compromised privileged access.

### 2.4.1 **Uber Admin Credential Compromise in 2022**

In 2022, a hacker successfully breached Uber's systems by stealing employee credentials using password-stealing malware combined with social engineering techniques. To bypass Multi-Factor Authentication (MFA), the attacker employed a method known as **MFA fatigue**. This tactic exploits the routine of employees frequently logging in and re-authenticating during their workday. The attacker bombarded the targeted employee with repeated MFA push notifications—often outside of working hours—hoping the victim would eventually approve a login request out of frustration or confusion.

Once access was granted, the attacker gained entry to Uber’s internal network. While scanning the intranet, they discovered PowerShell scripts containing **hardcoded administrator credentials** for a Privileged Access Management (PAM) solution. These credentials provided access to Uber's cloud infrastructure.

Fortunately for Uber, the attacker appeared to not be motivated by financial gain—no ransom was reported, and the breach seemed intended to demonstrate the system’s vulnerabilities rather than actually exploit them.

Below is a scheme from the attack, provided by DNV Cyber :

![image.png](images/image.png)

This incident showcases the danger of hardcoded credentials, over-privileged user access and the fact that even MFA can be bypassed with targeted social engineering.

### 2.4.2 Tesla Data Leak in 2023

Two former Tesla employees leaked over **100 GB of sensitive information** affecting more than **75,000 individuals**. The compromised data included personally identifiable information such as names, Social Security numbers, bank details, and even **in-car recordings of customers**.

According to Tesla’s breach notification, *"a foreign media outlet informed Tesla that it had obtained confidential company information."* The two employees are believed to have misappropriated this data by unlawfully sharing it with the media. While the exact methods remain unclear, the breach **could likely have been prevented through stricter access controls** on databases and the user accounts tied to them.

In an unrelated but equally concerning event, Tesla was reportedly targeted again in **2025**. A website named **"DogeQuest"** surfaced, displaying a large volume of personal data linked to Tesla users via an **interactive map** of the U.S. Tesla vehicle fleet. Although the source of this second breach is still unknown, it underscores a critical reality: **cyberattacks can come from anywhere and often without warning**.

These incidents collectively highlight the importance of **robust data governance**, **access management**, and **ongoing monitoring** to protect against both insider threats and external attacks.

### 2.4.3 **Dropbox Sign Service Account Breach in 2024**

In April 2024, Dropbox disclosed a security breach affecting Dropbox Sign (formerly HelloSign), its e-signature service. According to a blog post by the company : “Upon further investigation, we discovered that a threat actor had accessed data including Dropbox Sign customer information such as emails, usernames, phone numbers and hashed passwords, in addition to general account settings and certain authentication information such as API keys, OAuth tokens, and multi-factor authentication”

The breach was traced back to unauthorized access to the back end of the Dropbox Sign production environment. Although Dropbox Sign operates on a separate infrastructure from Dropbox’s core services, it handles legally binding documents, making the incident quite serious.

The attacker gained entry through an automated system configuration tool, which acted as a gateway into the production environment. This ultimately allowed access to:

- Personally identifiable information (PII)
- Hashed passwords
- API keys and OAuth tokens
- MFA-related data

The inclusion of sensitive authentication data like API keys and OAuth tokens significantly increased the risk of further cross-platform exploitation—especially for partner systems that rely on integrations with Dropbox Sign.

This incident underscores the importance of proactive security governance, especially for services that handle legal and identity-sensitive data. It also serves as a reminder that automation and convenience must always be balanced with strong access controls and vigilant monitoring.

### Sources

- https://www.dnv.com/cyber/insights/articles/frontline-insights-lessons-from-the-uber-2022-data-breach/
- https://techcrunch.com/2022/09/19/how-to-fix-another-uber-breach/
- https://thecyberexpress.com/former-tesla-employees-tesla-data-leak/
- https://tribune.com.pk/story/2535182/what-is-dogequest
- https://www.kiteworks.com/cybersecurity-risk-management/dropbox-sign-breach/
- https://sign.dropbox.com/blog/a-recent-security-incident-involving-dropbox-sign
- https://www.filecloud.com/blog/2024/07/when-giants-fall-the-lessons-from-the-dropbox-data-breach/
- https://www.cyberark.com/what-is/privileged-access-management/
- https://www.gartner.com/en/articles/why-and-how-to-prioritize-privileged-access-management/
- https://www.netwrix.com/download/documents/sb/Infographic_The_Problem_with_PAM.pdf#:~:text=GEN%201%20,root%20on%20Unix%20and%20Linux
- https://guptadeepak.com/understanding-privileged-access-management-pam-a-comprehensive-guide/
- https://delinea.com/blog/privileged-account-management-and-identity-access-management-same-family-different-strengths