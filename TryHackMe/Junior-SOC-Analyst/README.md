This practical introduced me to the basic workflow of a Soc Analyst, particularly on how security analysts investigate alerts and conclude on which activity is considered malicious. 



what i learned

&#x20;How a security information and event management (SIEM) can help analyst in investigating security events.

&#x20;The basic process of alert triage.

&#x20;How to distinguish between legitimate and potential malicious activity

&#x20;How to escalate incident. 

&#x20;How to review alerts and identify suspicious activities using Splunk.



Practical investigation 

&#x20;My investigation process was:



1\. Reviewed the available security alerts.

2\. Selected an alert for investigation.

3\. identify the malicious IP address.

4\. Looked for indicators that could suggest malicious activity.

5\. Using IP hunter analyse the IP address

6\. Contain the incident by blocking the Ip in the firewall 

7\. Analysed the available event information and context.



This helped me understand that SOC analysts should investigate an alert using the available evidence rather than immediately assuming that every alert represents a successful attack.



SOC Skills Practised





\* Alert triage

\* Basic security-event analysis

\* Identifying indicators of compromise (IOCs)

\* Investigating suspicious activity

\* Understanding SOC workflows

\* Security monitoring

\* Analytical thinking

\* Documenting investigation findings



Key Takeaway



One of my main takeaways from this practical was that alert triage is an important first step in SOC operations.



A SOC analyst needs to quickly understand what triggered an alert, examine the available evidence, determine its severity, and decide what action should be taken.



This practical gave me my first hands-on experience with the type of investigation a junior SOC analyst may perform.



\## Tools / Technologies



\* TryHackMe

\* SOC alert dashboard

\* SIEM/security monitoring concepts (Splunk)

\* Security event analysis



Next Steps



I plan to continue developing my SOC skills through hands-on labs covering:



\* SIEM platforms

\* Splunk

\* Log analysis

\* Windows event logs

\* Linux logs

\* Network traffic analysis

\* Incident response

\* Detection and investigation of common attacks



Evidence



Screenshots of my completed practical and investigation is included.



# SOC Level 1 – Blue Team Introduction

**Platform:** TryHackMe  
**Path:** SOC Level 1  
**Room:** Blue Team Introduction  
**Status:** ✅ Completed

## What I Learned

### 1. SOC and Blue Team
- A Security Operations Centre (SOC) monitors and responds to security incidents.
- The Blue Team focuses on defending systems, networks and data.
- SOC analysts investigate suspicious activity and potential security incidents.

### 2. Security Hierarchy
- Cybersecurity contains different roles and levels of responsibility.
- SOC analysts can progress through different levels as they gain experience and technical skills.

### 3. Blue Team Roles
- Learned about the different roles involved in defensive security.
- SOC analysts are responsible for monitoring alerts, investigating events and escalating incidents when necessary.

### 4. SOC Career
- Learned about the typical progression of a SOC analyst.
- Developing technical knowledge, investigation skills and practical experience is important for progressing in a SOC career.

## Key Takeaways

- Understand the purpose of a SOC.
- Understand the difference between Blue Team and defensive security.
- Understand the general role of a SOC analyst.
- Understand that SOC roles can progress from entry-level positions to more advanced security roles.

## Task Completed 

i successfully chose the right people to deal with the cyber securitry incidents that was presented 

## Next Steps

- Learn more about security monitoring.
- Study SIEM fundamentals.
- Learn how to analyse security alerts.
- Practise investigating suspicious activity.


## Human as attack Vector

I recently completed the "Human as attack vector" module on TryHackMe as part of my journey toward becoming a Junior SOC Analyst. This module focused on understanding how cyber attacks target people rather than just systems, and the importance of defense in depth.

## Topic Breakdown

Description

**Task 1: Introduction** Overview of the module objectives and the importance of the human factor in cybersecurity. 
**Task 2: The Human Element**  Understanding why humans are the weakest link and how social engineering exploits psychology. 
**Task 3: Attacks on Humans**  Exploring common attack vectors such as phishing, vishing, and impersonation. 
**Task 4: Defending Humans**  Learning strategies to mitigate risks, including security awareness training and policy enforcement. 
**Task 5: Practice**  Practical application of concepts learned to identify and respond to threats. 
**Task 6: Conclusion**  Summary of key takeaways regarding human-centric security. 

### 💡 Key Takeaways
*   **The Weakest Link:** Technology is strong, but human psychology is often the easiest target for attackers.
*   **SOC Relevance:** As a SOC Analyst, understanding social engineering helps in triaging alerts related to compromised credentials and suspicious user behavior.
*   **Defense:** Security is not just about firewalls; it is about education and creating a security-conscious culture.


### practical 
For this lab "Human as Attack Vector Web App", I worked as SOC analyst at TryHackMe. I triaged alerts and was able to protect workers at Employees at Risk tab, and made TryHackMe more secure by proposing effective Security Policies to protect workers.

*Status: Completed


## Alert Triage

I have successfully completed the SOC L1 Alert Triage room on TryHackMe. This module provided a systematic approach to handling security alerts, which is a core responsibility of a Tier 1 Analyst.



Completed: SOC L1 Alert Triage (TryHackMe)

Key Takeaways:

Alert Lifecycle: Differentiated between raw Events and correlated Alerts.

Triage Methodology: Learned how to analyze Alert Properties (Source, Destination, Time) to determine scope.

Prioritization: Implemented strategies to prioritize alerts based on severity and impact, ensuring critical threats are addressed first.

Workflow: Developed a repeatable process for investigating, classifying, and escalating alerts.

This training strengthens my ability to efficiently manage the queue and reduce false positives in a SOC environment.



### practical 
using tryhackme SIEM, I worked as SOC L1 analyst triaging alerts, differentiated between raw Events and correlated alerts, analyzed alert Properties and was gave verdict on the status on whether its a true positive or false positive.  


*Status: Completed


## System as attack Vectors

I recently explored the SOC role in protecting the digital world, focusing on systems as attack vectors. I learnt what the systems are, why and how threat groups target them, and what i can do as a SOC analyst to keep companies secure.
## Topic Breakdown

Description

**Task 1: Introduction** Overview of the topic objectives and systems as attack vector in cybersecurity. 
**Task 2: Attack on system**  Understanding why systems are attacked, and how most of them are facilitated by human engineering, vulnerabilities in the system and supply chain attack which is those pushed through app updates.  
**Task 3: Vulnerabilities**  Exploring software vulnerabilities and patches. 
**Task 4: Misconfiguration**  updating the software does not fix a misconfiguration but rather a better setup, starting from strong passwords, permission and web firewall rules. 
**Task 5: Practice**  Practical application of concepts learned to identify and respond to threats. 
**Task 6: Conclusion**  Summary of key takeaways regarding System as attack vectors. 

### 💡 Key Takeaways
** Every piece of software has flaws, but some take years to be discovered. In the worst-case scenario, attackers discover the vulnerability before anyone else. This is known as a zero-day, and only your SOC skills can determine whether it gets detected in time.
 ** software updates does not fix a misconfiguration but rather a strong password, permissions, and firewall blocking.  
** Patches is the fix for vulnerabilities


### practical 
For this lab "system as Attack Vectors Web App", I worked as SOC analyst at TryHackMe reviewing and analyzing potential Systems at Risk,prepared and implemented the corporate Remediation Plan and chose the best measures to protect systems at the Remediation Plan tabs. 
*Status: Completed





##Completed SOC L1 Alert Reporting

Key areas covered:
- Understanding the alert funnel and alert triage.
-  Reporting security alerts accurately and effectively.
- Escalating high-risk incidents appropriately.
- Communicating clearly within a SOC team.
-  Understanding the importance of incident response and timely escalation.

##Practical
This hands-on learning experience helped strengthen my understanding of SOC Level 1 analyst responsibilities and the importance of effective security alert handling, alert reporting, alert escalation, and communication.



                                 ##SOC Workbooks and Lookups

## Overview
Completed the TryHackMe SOC Workbooks and Lookups learning module as part of my cybersecurity and Security Operations Center (SOC) learning journey. This module focuses on using corporate resources and structured workbooks to simplify and improve Level 1 (L1) alert triage.

## Key Learning Areas
 **Understanding the role of SOC workbooks in security operations.
 **Assets & Identities:** Identifying assets, users, and identities relevant to security investigations.
 **Network Diagrams:** Understanding network layouts to support alert analysis and investigation.
 **Workbooks Theory:** Learning how workbooks and lookup resources help standardize investigation workflows.

## Key Takeaways
 Workbooks help SOC analysts follow consistent investigation procedures.
 Asset, identity, and network context can help determine whether an alert is suspicious.
 Structured workflows improve triage efficiency and support better escalation decisions.
 Accurate documentation is important for repeatable security investigations.

## Skills Developed
- SOC Level 1 fundamentals
- Security alert triage concepts
- Asset and identity context analysis
- Basic network investigation concepts
- Security documentation and workflow standardization

## Conclusion
This module strengthened my understanding of how SOC analysts use workbooks and lookup resources to investigate alerts systematically.

 **Workbooks Practical:** Applying workbook concepts in different scenarios to support structured L1 alert triage.

##Completed 



 ##SOC Metrics and Objectives.

Just wrapped up the core modules of the "SOC Metrics and Objectives" room. This module provided valuable insight into how SOC teams measure their effectiveness.

##Key takeaways from this room:

*Understanding the core metrics that drive SOC performance and business alignment.

*Analyzing triage metrics to measure analyst efficiency and alert handling.

*Exploring practical strategies for improving metrics and optimizing SOC workflows.


##Applying these concepts through hands-on practice scenarios.



##Introduction to EDR

This module introduced the fundamentals of Endpoint Detection and Response (EDR), explaining how security teams monitor endpoint activity, identify suspicious behaviour, investigate alerts, and respond to potential security incidents. 
## Key Learnings
- Learned the fundamentals of Endpoint Detection and Response (EDR).
- Understood how EDR monitors endpoint activity and detects suspicious behaviour.
- Explored endpoint telemetry and behavioural threat detection.
- Learned how SOC analysts investigate alerts and respond to potential threats.
- Understood the limitations of traditional antivirus compared to EDR.


##Key Takeaways

EDR provides continuous visibility into endpoint activity and helps security teams identify suspicious behaviour.

Traditional antivirus primarily focuses on preventing and detecting known malware, whereas EDR provides broader behavioural monitoring and investigation capabilities.

Endpoint telemetry is essential for understanding what happened on a system and reconstructing potentially malicious activity.

Security alerts require investigation and contextual analysis to distinguish genuine threats from false positives.

Detection and response capabilities support incident handling by helping analysts investigate, contain, and remediate threats.

EDR is an important tool for SOC analysts because it supports threat detection, incident investigation, and endpoint-level response.

## SOC Level 1 Practical and Relevance
Developed foundational knowledge of endpoint monitoring, alert triage, threat investigation, and incident response.

**Outcome:** Strengthened my understanding of EDR tools and their role in SOC operations.



## ✅ Completed Modules

### Introduction to SIEM

**What I learned:**
*   **Core Concepts:** Understanding what a SIEM is and why it is critical for a SOC.
*   **Log Management:** How logs are generated, collected, and ingested from various sources.
*   **The Alerting Process:** How raw log data is correlated to trigger security alerts.
*   **Practical Skills:** Hands-on lab work navigating a SIEM dashboard to investigate logs.

###Splunk: The Basics

As part of my **SOC Level 1 Cybersecurity Learning Path**, I completed hands-on learning on Splunk, a SIEM platform used by SOC analysts for security monitoring and log investigations.

**Key Topics Learned:**
- **Splunk Components:** Understanding the fundamentals of Splunk.
- **Navigation:** Exploring the Splunk interface and search environment.
- **Data Ingestion:** Understanding how logs are added to Splunk for analysis.
- **SOC Investigations:** Learning how SIEM tools support security monitoring and threat detection.

**Practical Skills:** 
hands-on learning on Splunk, searching, log upload and log investigations.



 ##Elastic Stack: The Basics


During this hands-on learning experience, I explored how the Elastic Stack supports log analysis, search, and data visualization, with a focus on using Kibana.

 **Key skills practiced:**
- Navigating Kibana Discover to inspect log data
- Writing KQL queries to filter and investigate events
- Analyzing VPN connection logs and source IP activity
- Exploring traffic patterns using time-based visualizations
- Creating visualizations and dashboards for data analysis

**My biggest takeaway:** Learning how to turn raw log records into meaningful information is an important foundation for security monitoring and SIEM investigations.




### Introduction to SOAR (Security Orchestration Automation and Response.)


Learned the fundamentals of **Security Orchestration, Automation, and Response (SOAR)** and how it improves security operations.

**Key Topics Covered:**
- Traditional SOC challenges and how SOAR addresses them.
- Building SOAR playbooks to automate security workflows.
- Threat intelligence workflows and IOC enrichment.
- Improving incident response through security automation.

**Skills Gained:** SOC fundamentals, security automation, SOAR playbooks, and threat intelligence.


### Pyramid of Pain 

### Objective
Understand how different indicators and adversary behaviours can be used to strengthen detection and incident response.

### Learning Outcome

*Hash Analysis: Identify known files and understand hash limitations
*Network Indicators: Investigate suspicious IP addresses and domains
*Artifact Analysis: Recognise host and network traces
*Tool Detection: Understand how malicious tools can be identified
*Behavioural Detection: Recognise attacker TTPs

### Security Insight
The Pyramid of Pain encourages defenders to move beyond static indicators and develop detections based on attacker behaviour, making it harder for adversaries to evade security controls.

### Skills Gained
Threat Intelligence · IoC Analysis · Threat Hunting Fundamentals · SOC Investigation Concepts · MITRE ATT&CK



###Cyber Kill Chain - Completed


##Overview
completed the *Cyber Kill Chain* room on TryHackMe. This room introduced the Lockheed Martin Cyber Kill Chain framework, which is used to identify and prevent network intrusions by understanding the steps an adversary takes to achieve their goals.

##The Phases of the Cyber Kill Chain
Here is a summary of the phases I learned and how they apply to an attack lifecycle:

1. *Reconnaissance:* Researching, identifying, and selecting targets (e.g., OSINT, scanning).
2. *Weaponization:* Coupling an exploit with a backdoor into a deliverable payload.
3. *Delivery:* Transmitting the weapon to the target (e.g., phishing email, USB).
4. *Exploitation:* Triggering the malicious code to execute on the victim's system.
5. *Installation:* Installing malware or a backdoor to maintain persistence.
6. *Command & Control (C2):* Establishing a communication channel with the compromised system.
7. *Actions on Objectives:* Achieving the ultimate goal (e.g., data exfiltration, ransomware).

## Key Takeaways
*Defense in Depth:* Breaking the chain at any point stops the attack. This framework helps defenders understand where to place security controls (e.g., firewalls for C2, email filters for Delivery).
*Adversary Mindset:* Understanding these steps helps in threat hunting and proactive defense.
*Limitations:* While excellent for traditional perimeter attacks, it has limitations regarding insider threats and advanced persistent threats (APTs) that bypass certain phases (like C2).




## Unified Kill Chain


This room helped me understand how cyberattacks happen, from the initial foothold an attacker gains to how they move through a network and eventually achieve their objectives.

### What I Learned
- The different stages of a cyberattack and how they connect. (18 unified kill chain)
- What a Kill Chain is and why it matters in cybersecurity.
- The importance of threat modelling in identifying potential security risks.
- **Goal In:** How attackers gain an initial foothold.
- **Goal Through:** How attackers propagate across a network.
- **Goal Out:** How attackers carry out their intended objectives.

### My Takeaway
One thing I took away from this room is that understanding how attackers think and operate is just as important as knowing how to defend a system.

Every room I complete gives me a better understanding of the cybersecurity landscape and helps me build my skills step by step.




### MITRE Room (TryHackMe) — What I Learnt

Just wrapped up the **MITRE** room, and the biggest shift for me was seeing how all these frameworks fit together in real life instead of sitting in silos. Most of the time I spent digging into actual pages—checking procedure notes, analytic detail views, and graphs—because summary tables rarely tell the full story.

#### Stuff That Actually Stuck
- **TTPs outlast IOCs:** IPs, domains, and hashes rotate constantly. Behavioral TTPs (tactics, techniques, and procedures) force attackers to retool, which is why they're a much better anchor for detections and hunting.
- **Scope matters when mapping:** Working through **Mustang Panda (`G0129`)**, **APT33 (`G0064`)**, and **[Pupy (`S0192`)](https://attack.mitre.org/software/S0192/)** reminded me not to guess IDs on autopilot—for example, profiling lures (`T1598.003`) aren't the same as initial-access phishing (`T1566`), and cloud account abuse (`T1078.004`) needs its own lens.
- **From alerts to fixes:** Linking behaviors to controls like **User Account Management (`M1018`)** and cloud detection strategy **`DET0546`** makes threat intel feel actionable instead of academic.
- **Analytics + defenses:** In **[MITRE CAR](https://car.mitre.org/analytics/CAR-2019-07-001/)** (`CAR-2019-07-001`, Access Permission Modification), pivoting to the detail view showed the **Defense Evasion** (`TA0005`) mapping, `D3-SFA`, and real telemetry angles (Windows `4670`/Sysmon, Linux `chmod`, Splunk, Logpoint).
- **Beyond classic IT:** Browsing **[D3FEND](https://d3fend.mitre.org/dao/artifact/d3f:NetworkTraffic/)** (`d3f:NetworkTraffic` and `Detect`/`Isolate` neighbors), **[AADAPT](https://aadapt.mitre.org/)** (blockchain/digital asset techniques like `ADT3013` and `ADT3025`), and **[ATLAS](https://atlas.mitre.org/techniques/AML.T0068)** (LLM prompt obfuscation) showed how the same mental model stretches into newer attack surfaces.

