---
created: 2026-12-05
tags:
  - note
  - journal
  - cyberStuff
title: c2 - research
date: 2026-12-08T09:20:40.396Z
lastmod: 2026-12-08T09:20:40.396Z
---
Sources :\
https://hunt.io/glossary/c2-frameworks-explained (quite repetitive but sets some fundamentals)

**C2 frameworks operate as a communication channel between an attacker and the compromised system**. These frameworks use a [client-server model where the attacker controls a central server](https://hunt.io/glossary/command-and-control-server-c2#How_Command_and_Control_Attacks_Work) to manage multiple infected systems.\
**The attacker can remotely send instructions to the infected system, such as extracting data or moving laterally within a network**. By using multiple C2 frameworks, attackers can improve their chances of avoiding detection, allowing them to evaluate the security defenses of a target more thoroughly.

phases :

1. **Initial Infection**: the attacker gains access to the target, often through malware or [phishing campaigns](https://hunt.io/blog/open-directory-exposes-phishing-campaign-targeting-google-and-naver-credentials).
2. **Connection Established**: the infected system reaches out to the C2 server for further instructions.
3. **Command Execution**: the attacker sends commands to the infected system to perform actions like gathering data or spreading to other systems.

**Typically a C2 framework consists of three parts**:\
4\. C2 server - command server\
5\. C2 client - interface used by the attacker\
6\. C2 agent - soft installed on the compromised server to facilitate communication

### c2 - server : hub(kinda the most important component)

Attackers can host their C2 servers in a few different ways:

* Dedicated infrastructure: This could be self-hosted servers or virtual private servers (VPS).
* Cloud services: Platforms like AWS or Azure are often used because they blend in with normal traffic.
* Compromised servers: Sometimes attackers hijack someone else’s infrastructure to avoid being traced.

**How does it work?**

* First contact: Once a system is infected, the agent “calls back” to the C2 server. This can happen through encrypted web traffic (like HTTPS), DNS tunneling, or other covert channels.
* Execution: The agent waits for instructions and then executes commands—whether it’s stealing files, running scripts, or moving through the network.
* Staying hidden: Agents are designed to be stealthy. They often mimic legitimate processes (like “svchost.exe”) or use fileless malware techniques to stay under the radar.

### poppular c2 frameworks

* **[Cobalt Strike](https://hunt.io/glossary/cobalt-strike)**: a commercial adversary simulation and red team operations platform widely used in the security industry. Known for its flexibility and powerful features, Cobalt Strike is a favorite among professionals for simulating advanced threats and managing compromised systems.
* **[PowerShell Empire](https://github.com/EmpireProject/Empire)**: an open-source post-exploitation framework that extensively uses the PowerShell scripting language. It is highly regarded for its ability to automate complex tasks and execute commands on compromised systems, making it a valuable tool for penetration testers and red teamers.
* **[Sliver](https://github.com/BishopFox/sliver)**: an open-source, cross-platform adversary emulation and red team framework designed for security testing. Sliver is gaining popularity due to its stealth and adaptability, allowing users to simulate sophisticated [C2 attacks](https://hunt.io/glossary/command-and-control-server-c2#Popular_Command_and_Control_Server_Attacks) and evade detection.
* **[Havoc](https://github.com/HavocFramework/Havoc)**: a free, open-source C2 framework that provides a client interface for interacting with the C2 server in real time through API calls. Havoc is known for its user-friendly interface and advanced automation capabilities, making it an excellent choice for managing compromised systems.
* **[Brute Ratel C4](https://github.com/paranoidninja/Brute-Ratel-C4-Community-Kit/tree/main?tab=readme-ov-file)**: a commercial red team and adversary simulation platform that can automate the execution of adversary tactics, techniques, and procedures (TTPs). Brute Ratel C4 is designed to mimic real-world attacks, providing a realistic and challenging environment for testing defenses.

> Most modern C2 frameworks use everyday protocols like HTTP/HTTPS, DNS, or even email (SMTP) to stay hidden.

Attackers also rely on **obfuscation techniques** to cover their tracks. They might use tricks like domain fronting (routing traffic through well-known services like content delivery networks), impersonating legitimate protocols, or deploying polymorphic malware that constantly changes its form.

 >signature-based detection tools often fall short

**Some popular open-source C2 frameworks used in multiple-framework-based attacks are**:

* **Covenant**: a collaborative C2 framework designed for red teaming assessments. Covenant is known for its ease of use and powerful features, making it a popular choice for security professionals.
* **Sillenttrinity**: an asynchronous and multi-server command and control framework. Sillenttrinity is designed to be stealthy and flexible, allowing users to manage compromised systems effectively.
* **Koadic**: a Windows post-exploitation framework. Koadic is highly regarded for its ability to execute complex tasks on compromised Windows systems, making it a valuable tool for post-exploitation activities.
* **Merlin**: a C2 framework that uses HTTP/1.1, HTTP/2, and HTTP/3 protocols to evade detection. Merlin's use of modern communication protocols makes it difficult for defenders to identify and block its traffic.

Defenses :

* Network Segmentation: isolate critical systems and limit the damage if an attacker gets in.
* Intrusion Detection Systems (IDS): these will monitor traffic and flag C2-like activity.
* Regular Threat Intelligence Feeds: keep your defenses up to date with the latest intel and block known C2 infrastructure.
* Ethical Considerations When Using: addressing legal and ethical considerations when using C2 frameworks is key. Know the laws and ethics around penetration testing and hacking so you can use them responsibly.

### **Stagers**

(kinda like a reverse shell) : tool made out of 2 components, made to fix the easy detection of big payloads inside the memory and to facilitate the transfer

* Stager1 (small soft): small file, a few KB (PowerShell, C# or C). The only purpose is to open the connection back to C2 server.
* it downloads the Stager2 (main payload, bigger file): stage1 reads the dimension of the payload and it downloads it directly into the ram.
* we execute the stager2: never saved into the hard, making it harder for antivirus detection
