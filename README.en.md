# Anapat Junjumnong (Ohm)

Business Computer student at Mahasarakham University, Thailand\
Building IT systems, web applications and data dashboards

<img src="images/icon-email.svg" width="20" height="20" align="center" alt="Email"> [anapat.jjn@gmail.com](mailto:anapat.jjn@gmail.com) · [ภาษาไทย](README.md)

| Project | Type | Main technologies |
|---|---|---|
| [MBS Smart Repair](#mbs-smart-repair) | Repair requests through LINE | Node.js, MariaDB, LINE API |
| [MBS Admission](#mbs-admission) | Online student admission | PHP, MySQL |
| [AI Agent Security Gateway](#ai-agent-security-gateway) | Security for AI agents | Python, FastAPI, PostgreSQL |
| [SatiSOC](#satisoc) | Attack detection with AI-assisted investigation | Python, FastAPI, PostgreSQL |
| [OrgXen AI](#orgxen-ai) | Organizational digital twin | Python, React, PostgreSQL |
| [JATTOE](#jattoe) | PC builder website | React, TypeScript, PHP |
| [MSU Career Atlas](#msu-career-atlas) | Curriculum data dashboard | HTML, CSS, JavaScript |

---

## MBS Smart Repair

**Repair request system on LINE.** Users report and follow repairs in LINE, while staff manage all jobs on one website.

![Repair job management page](images/smart-repair.jpg)

- Report problems and follow their status in LINE
- Assign jobs to technicians on the website
- View repair reports and login history

**Technologies:** `Node.js` `Express` `MariaDB` `LINE Messaging API`

---

## MBS Admission

**Online student admission system** for applicants and the staff who handle applications.

![Online application page of MBS Admission](images/mbs-admission.jpg)

- Fill in an application online
- Check application status
- Manage applications on the staff pages

**Status:** In use\
**Technologies:** `PHP` `MySQL`

---

## AI Agent Security Gateway

**Checkpoint between an AI agent and the tools it uses.** Limits the damage when hidden instructions in a document trick the agent.

![Approval page when the agent asks to send customer details outside the company](images/agent-gateway.png)

- Designed a gateway that checks the identity, rights and policy of every request, then allows it, refuses it or asks a person to approve
- Built an approval page showing what the agent wants to send, to whom, and whether it has read confidential data or text from outsiders
- Separated the networks so the agent can reach its tools only through the gateway
- Hides secrets that match known patterns and keeps an audit log that shows if it was changed
- In 29 attack tests, 20 took effect without the gateway and none with it when the approver decided correctly

**Status:** Prototype, tested with sample data\
**Technologies:** `Python` `FastAPI` `PostgreSQL` `JavaScript` `Docker` `Ollama`

---

## SatiSOC

**Security operations center (SOC) in a lab.** Detects attacks in Linux logs, lets AI help investigate, and blocks the attacker only after a person approves.

![Incident page showing a port scan and password guessing](images/satisoc.png)

- Collects Linux logs and detects attacks with 8 rules that keep working when the AI is down
- Uses an AI model running locally to summarize events and propose a response, citing evidence from real logs
- Has user roles, an approval step and an audit log that shows if it was changed
- Found 399 of 400 attacks in self-generated test data, but still misses slow password guessing in the lab

**Role:** Set the scope and safety rules, tried the system and approved each phase, using Claude Code to help write the code\
**Status:** Degree project, a prototype that runs in a lab\
**Technologies:** `Python` `FastAPI` `PostgreSQL` `LangGraph` `Ollama` `Docker` `nftables`

---

## OrgXen AI

**Digital twin prototype of an organization.** Shows in advance which parts of the organization are affected when one task stops.

![3D organization chart after one task fails](images/orgxen-digital-twin.jpg)

- Displays the organization chart in 3D
- Simulates incidents, calculates impact and finds bottlenecks
- Uses an AI assistant running locally to propose recovery plans for a person to approve

**Status:** In development\
**Technologies:** `Python` `FastAPI` `React` `TypeScript` `Three.js` `PostgreSQL` `Docker`

---

## JATTOE

**PC builder and 3D desk setup planner.** Helps users check that parts work together and see the result before buying.

![PC builder page](images/jattoe-pc-builder.jpg)

- Checks CPU socket, RAM type, case size and power supply
- Places parts and desks in a 3D room
- Plans a budget

**Website:** [jattoe.com](https://jattoe.com)\
**Technologies:** `React` `TypeScript` `Three.js` `PHP` `GitHub Actions`

---

## MSU Career Atlas

**Dashboard comparing a curriculum with the job market.** Shows how well university courses match the skills employers ask for.

[![Overview page of Career Atlas](images/career-atlas.jpg)](https://anapatjjn.github.io/msu-career-atlas/)

- Compares 51 courses with 28 skills and 20 job roles
- Uses data from the curriculum, O*NET, JobsDB and JobThai

**Website:** [anapatjjn.github.io/msu-career-atlas](https://anapatjjn.github.io/msu-career-atlas/)\
**Source code:** [msu-career-atlas](https://github.com/anapatjjn/msu-career-atlas)\
**Technologies:** `HTML` `CSS` `JavaScript`

---

## Skills

| Area | Details |
|---|---|
| IT Support | Computer, laptop and printer troubleshooting, software installation, Office 365 |
| Network | TCP/IP basics, DHCP, router setup |
| System | Windows, PowerShell, Linux, SSH, Docker, Portainer |
| Front-end | HTML, CSS, JavaScript, TypeScript, React, Three.js |
| Back-end | Node.js (Express), PHP, Python (FastAPI), LINE Messaging API |
| Database | MySQL, MariaDB, PostgreSQL |
| Tools | Git, GitHub Actions |

<sub>Screenshots use sample data, except MSU Career Atlas, which uses real job market data. Projects without a source code link are in private repositories.</sub>
