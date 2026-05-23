# AAPP-MART

## About

**AAPP‑MART** (AI‑Autonomous Attack Path Prediction & Multi‑Agent Red Team Simulation Engine) is an open‑source Python security engine designed for offensive security research, adversarial modeling, and automated risk assessment. It combines AI‑powered attack‑path prediction with autonomous multi‑agent red‑team simulation to model how real attackers navigate an environment and to reveal actionable, data‑driven security insights.

Unlike traditional static vulnerability scanners or manual penetration testing, AAPP‑MART uses predictive analytics, graph‑based threat modeling, and autonomous adversarial behavior to deliver continuous and realistic security evaluation. Its architecture helps defenders anticipate attack strategies, validate defensive controls, and understand real‑world risk through repeatable, scalable, and intelligence‑driven simulations.

The system generates structured attack-path reports, MITRE ATT&CK-mapped insights, and risk scoring outputs to support SOC operations, detection engineering, and continuous security improvement.

## How it Works

1. **AAPP** (AI-Autonomous Attack Path Prediction)  
   Evaluates assets, configurations, permissions, and vulnerabilities to predict probable attacker paths.

2. **MART** (Multi-Agent Red Team Simulation Engine)  
   Autonomous agents simulate realistic adversary actions:  
   Reconnaissance, Exploitation, Lateral Movement, Privilege Escalation, Persistence, Reporting 

3. **Orchestration Engine**  
   Coordinates AAPP & MART, maintains a global knowledge graph, executes simulations, and produces structured risk reports.

**Example Attack Flow:** 
```bash
[User Credential] → [Phishing/Exploit] → [Initial Access] → [Lateral Movement] → [Privilege Escalation] → [Critical Asset Compromise]
```

## Architecture

The system is architected around three primary subsystems:

- **AI-Attack Path Prediction Engine (AAPP)**
- **Multi-Agent Red Team Simulation Engine (MART)**
- **Core Orchestration Layer**

These subsystems operate in a tightly integrated manner through a shared attack graph (knowledge graph), enabling coordinated attack modeling, adversarial simulation, and unified risk analysis across the platform.

## Installation

### Supported Operating Systems

- Windows 10 / 11  
- Linux (Ubuntu 22.04+, Debian 11+)  
- macOS (Intel and Apple Silicon)

### Requirements

- Python **3.11+**

## Quick Start

```bash
# Clone repository
git clone https://github.com/secwexen/aapp-mart.git
cd aapp-mart

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Install dev dependencies
pip install -r dev-requirements.txt
```

For full details, refer to the [Quick Start](https://github.com/secwexen/aapp-mart/blob/main/docs/guides/quickstart.md) file.

## Contributing

See [CONTRIBUTING.md](https://github.com/secwexen/aapp-mart/blob/main/CONTRIBUTING.md) for detailed contribution guidelines.

## License

Copyright © 2026 secwexen.

This project is licensed under the Apache-2.0 License.  
See the [LICENSE](https://github.com/secwexen/aapp-mart/blob/main/LICENSE) file for full details.  